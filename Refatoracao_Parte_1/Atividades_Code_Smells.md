
## Atividade 1

### 1. Code Smells identificados em projetos anteriores

Analisei trechos de alguns dos meus projetos anteriores, incluindo os aplicativos Android de lista de compras e cadastro de cartões, além de rotinas de gerenciamento de participantes. Identifiquei sinais de problemas comuns que podem passar despercebidos quando a prioridade é fazer a funcionalidade funcionar.

| Code Smell | Situação observada nos trechos analisados | Consequência para a manutenção |
| --- | --- | --- |
| **Método Longo — Long Method** | A função de lançamento de presença concentra a iteração pelos participantes, a criação do feedback, a montagem das operações de atualização e a conclusão da turma. No aplicativo de compras, a composição da lista também reúne a estrutura da tela e a construção dos elementos de cada item. | O leitor precisa acompanhar vários detalhes para entender a finalidade da função. Mudanças em uma etapa ficam misturadas com as demais. |
| **Código Duplicado — Duplicated Code** | Na rotina de presença, a construção das operações repete a estrutura de objetos, variando o campo atualizado. Trata-se de uma repetição estrutural que pode ser reduzida se tornar a leitura mais clara. | A repetição aumenta o volume de código e favorece inconsistências ao copiar e adaptar operações. |
| **Lista de Parâmetros Longa — Long Parameter List** | O componente `CampoCadastro`, do aplicativo de cartões, recebe valor, callback de alteração, rótulo, placeholder, erro, habilitação, prefixo, ajuda e configurações de teclado. | A interface do componente exige conhecer muitas opções. Algumas delas podem formar grupos coerentes de configuração. |

### 2. Como melhorar esses projetos e remover os Code Smells

Aplicaria refatorações pequenas, preservando o comportamento observável, como apresentado nos slides.

| Problema | Refatoração aplicável | Aplicação aos projetos |
| --- | --- | --- |
| Métodos extensos ou com várias etapas | **Extract Method** | Separar a criação do feedback, a montagem das atualizações e a conclusão da turma em funções com nomes descritivos. Na lista de compras, extrair a representação visual de cada item para um componente próprio. |
| Repetição na montagem de operações | **Extract Method** e reutilização de código | Criar uma função curta que produza uma operação de substituição, mantendo explícitos os campos e valores de cada atualização. |
| Muitos parâmetros relacionados | **Introduce Parameter Object** | Avaliar o agrupamento de rótulo, placeholder e texto de ajuda em uma configuração de apresentação, mantendo estado e callbacks com responsabilidades claras. |
| Campo que deixou de ser utilizado | Remoção de código morto | Confirmar que o campo `selecionado` não possui consumidores e remover suas referências. Caso seja uma coluna persistida, planejar a migração do banco para preservar os dados existentes. |

### 3. Pesquisa no histórico de projetos populares

Selecionei **Django** e **scikit-learn**, dois projetos de código aberto com histórico Git público.

#### 3.1. Django — código duplicado nos backends de cache

**Projeto:** framework para desenvolvimento web em Python.  
**Code Smell:** Código Duplicado, pertencente ao grupo dos dispensáveis.

Nos backends de cache, vários métodos repetiam a sequência de construir uma chave e validá-la:

```python
key = self.make_key(key, version=version)
self.validate_key(key)
```

O problema foi registrado no ticket **#33060**. Em `django/core/cache/backends/locmem.py`, a repetição aparece nas versões anteriores de métodos como `add`, `get`, `set` e `delete`.

Embora o trecho seja pequeno, sua repetição espalhava uma mesma obrigação: validar a chave produzida. Isso tornava mais fácil esquecer a validação em alguma implementação.

**Referências verificáveis:**

- [Ticket #33060 — descrição do problema e discussão da solução](https://code.djangoproject.com/ticket/33060).
- [Commit 42dfa97e — implementação da refatoração](https://github.com/django/django/commit/42dfa97e191d8f7ffdc0b5d9502949ef3b8ef356).
- [Arquivo locmem.py antes da alteração](https://github.com/django/django/blob/4b82578a6045746e7c470b7881dfcf182fd57048/django/core/cache/backends/locmem.py).

#### 3.2. scikit-learn — chamadas duplicadas no cálculo do K-means

**Projeto:** biblioteca de aprendizado de máquina.  
**Code Smells:** Código Duplicado e condicionais repetidas para selecionar uma operação conforme o tipo numérico.

No arquivo histórico `sklearn/cluster/_k_means.pyx`, o código precisava escolher entre funções de produto escalar para precisão simples e dupla. Em diferentes pontos, os ramos repetiam os argumentos e variavam essencialmente a função chamada.

Recorte abreviado de um dos blocos anteriores, com os argumentos omitidos por concisão:

```cython
if floating is float:
    dist += sdot(...)
else:
    dist += ddot(...)
```

Esse padrão aparecia em `_assign_labels_array`; a seleção entre as mesmas operações também era repetida no cálculo das normas dos centros em `_assign_labels_csr`.

O problema não era a existência de um `if` isolado, mas a repetição da escolha e de chamadas praticamente iguais. A classificação como smell é uma interpretação do código; a própria descrição do pull request informa o objetivo de reduzir duplicação e simplificar o fluxo de controle.

**Referências verificáveis:**

- [Pull request #7053](https://github.com/scikit-learn/scikit-learn/pull/7053).
- [Diff com os trechos removidos e adicionados](https://github.com/scikit-learn/scikit-learn/pull/7053/files).
- [Commit de merge 2ace75b8](https://github.com/scikit-learn/scikit-learn/commit/2ace75b860057f8790773ded4afa332a78bba4e1).

### 4. Como os problemas encontrados foram resolvidos

#### 4.1. Solução aplicada no Django

Foi acrescentado à classe base do cache um método que reúne a criação e a validação da chave:

```python
def make_and_validate_key(self, key, version=None):
    key = self.make_key(key, version=version)
    self.validate_key(key)
    return key
```

O corpo acima corresponde à implementação adicionada, omitindo apenas a docstring. Os backends passaram a chamar esse método em lugar das duas operações separadas.

A mudança corresponde a **Extract Method**, com o comportamento compartilhado disponibilizado na classe base. Isso reduz a duplicação e concentra a sequência obrigatória em um único lugar, preservando a possibilidade de especializar a criação e a validação das chaves.

**Situação no histórico:** a alteração foi incorporada no commit citado, de 26 de agosto de 2021, e o ticket foi encerrado como resolvido.

#### 4.2. Solução aplicada no scikit-learn

Foi introduzido um tipo de ponteiro de função, denominado `DOT`. Na preparação do cálculo, o código seleciona a função adequada à precisão numérica e a atribui à variável `dot`. Os locais que antes repetiam os ramos passam a utilizar essa referência.

Recorte abreviado da chamada após a refatoração:

```cython
dist += dot(...)
```

A mudança consolida as chamadas repetidas e separa a seleção da operação de sua utilização. Também mantém a distinção entre as precisões numéricas.

A solução se relaciona à **consolidação de fragmentos condicionais duplicados** e à ideia de selecionar um comportamento para reutilizá-lo.

**Situação no histórico:** o pull request #7053 foi incorporado em 26 de julho de 2016.

### 5. Ferramentas para detectar Code Smells

As ferramentas de análise estática inspecionam o código sem executar suas funcionalidades. Elas identificam padrões ou métricas que podem indicar problemas de manutenção, mas os alertas precisam ser interpretados no contexto do projeto.

| Ferramenta | Linguagem ou escopo considerado | Code Smells ou indícios detectáveis | Regras ou recursos concretos | Uso e limitações |
| --- | --- | --- | --- | --- |
| **PMD + CPD** | PMD com regras para Java; CPD também atende outras linguagens | Classes excessivamente complexas, listas longas de parâmetros, métodos complexos e código duplicado | `GodClass`, `ExcessiveParameterList`, `CyclomaticComplexity`; CPD para detecção de cópias | Pode integrar a análise ao Maven e ao processo de construção. A detecção de duplicação é feita pelo CPD, recurso próprio do conjunto PMD. |
| **Pylint** | Python | Código duplicado entre arquivos, excesso de parâmetros, muitas ramificações, muitos comandos e classes com muitos atributos | `duplicate-code`, `too-many-arguments`, `too-many-branches`, `too-many-statements`, `too-many-instance-attributes` | Útil em projetos Python. Os limites são configuráveis; quantidade elevada é um indício, não uma confirmação automática de mau projeto. |
| **ESLint** | JavaScript | Funções extensas, listas longas de parâmetros, complexidade elevada e aninhamento excessivo | `max-lines-per-function`, `max-params`, `complexity`, `max-depth` | Adequado para rotinas JavaScript e integração ao desenvolvimento. As regras precisam estar habilitadas; essas regras, isoladamente, não detectam duplicação entre arquivos. |

Essas ferramentas apoiam a revisão, mas não substituem o entendimento das responsabilidades do sistema. 

Nos projetos analisados, usaria as ferramentas compatíveis com cada linguagem e priorizaria os alertas em trechos frequentemente modificados. A decisão de refatorar consideraria a clareza obtida, o custo da mudança e a preservação do comportamento.

