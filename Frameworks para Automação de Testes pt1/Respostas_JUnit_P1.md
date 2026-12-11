## 1. Hello, World Tests! — slide 31

A classe `HelloJUnit` possui o método solicitado:

```java
public String sayHello() {
    return "Hello, World of Tests!";
}
```

O teste compara exatamente o retorno, incluindo espaços e pontuação:

```java
@Test
void helloWorld() {
    assertEquals("Hello, World of Tests!", new HelloJUnit().sayHello());
}
```

Esse exercício está no projeto da calculadora, na classe `HelloJUnitTest`.

## 2. Estendendo a calculadora — slides 33 e 71–72

O projeto `Calculadora_JUnit_P1` preserva a classe `Calculator` e o método `add` apresentados no material. Foram acrescentadas subtração, multiplicação, divisão, raiz quadrada e potenciação.

| Método | Exemplo | Resultado |
|---|---|---:|
| `add(a, b)` | `add(10, 50)` | 60 |
| `subtract(a, b)` | `subtract(10, 3)` | 7 |
| `multiply(a, b)` | `multiply(3, 4)` | 12 |
| `divide(a, b)` | `divide(5, 2)` | 2,5 |
| `sqrt(a)` | `sqrt(2.25)` | 1,5 |
| `pow(a, b)` | `pow(2, -2)` | 0,25 |

### Cenários e decisões

As operações recebem `double`, permitindo entradas inteiras e decimais. As comparações de resultados decimais usam tolerância quando necessário, por exemplo para `0.1 + 0.2`.

| Cenário | Comportamento implementado e testado |
|---|---|
| Números positivos, negativos e zero | Cálculo normal, respeitando o domínio da operação. |
| Divisão por `0.0` ou `-0.0` | `ArithmeticException`. A verificação é explícita porque a divisão de `double` em Java não lança essa exceção automaticamente. |
| Raiz de número negativo | `ArithmeticException`, pois a calculadora trabalha com números reais. |
| Base negativa com expoente fracionário que produz NaN | `ArithmeticException`. |
| Zero elevado a expoente negativo | `ArithmeticException`. |
| Zero elevado a zero | Retorna 1, seguindo a convenção de `Math.pow` utilizada no projeto. |
| Entrada NaN ou infinita | `IllegalArgumentException`. |
| Resultado infinito ou NaN | `ArithmeticException`. |
| Underflow para zero | Aceita o arredondamento de `double`; o caso `Double.MIN_VALUE * 0.5` é testado. |

Foram testados `Double.MAX_VALUE`, `-Double.MAX_VALUE`, `Double.MIN_NORMAL` e `Double.MIN_VALUE`. Atenção: `Double.MIN_VALUE` é o menor valor **positivo** representável diferente de zero; o extremo negativo finito é `-Double.MAX_VALUE`.

Os testes também verificam overflow em soma, subtração, multiplicação, divisão e potência. A calculadora é uma implementação simples com `double`, sem precisão decimal arbitrária.

### Alternativas de teste utilizadas

| Recurso | Aplicação |
|---|---|
| `@Test` | Operações básicas, HelloJUnit, limites e exceções. |
| `@ParameterizedTest` | Vários valores para somas, raízes, potências e entradas inválidas. |
| `@RepeatedTest` | Repete o cálculo de `3^4` para confirmar o mesmo resultado. |
| `@TestFactory` | Cria testes dinâmicos para raízes de 1, 4 e 16. |
| `@TestTemplate` | Executa a soma com zero em dois contextos fornecidos por uma extensão. |
| `@BeforeEach` | Cria uma calculadora para cada teste convencional. |
| `@Nested` | Agrupa cenários inválidos. |
| `assertAll` | Agrupa verificações relacionadas, reportando possíveis falhas em conjunto. |
| `assertThrows` | Confirma as exceções exigidas. |

`CalculatorTemplateTest` contém o exemplo de template e o provedor de contextos. Para esse caso simples, um teste parametrizado também resolveria; o template foi incluído para demonstrar a alternativa apresentada nos slides. Um `@TestFactory` retorna testes dinâmicos e não é um método de teste `void` convencional.

**Resultado: 34 execuções aprovadas.**

## 3. Manipulação de strings — slides 73–74

O projeto `Strings_JUnit_P1` contém `ManipuladorStrings` e `ManipuladorStringsTest`.

| Operação | Método | Exemplo |
|---|---|---|
| Inverter | `inverter(texto)` | `abc` → `cba` |
| Contar um caractere | `contarOcorrencias(texto, caractere)` | `banana`, `'a'` → 3 |
| Verificar palíndromo | `ehPalindromo(texto)` | `arara` → `true` |
| Converter para maiúsculas | `maiusculas(texto)` | `ação` → `AÇÃO` |
| Converter para minúsculas | `minusculas(texto)` | `AÇÃO` → `ação` |

### Regras adotadas

- Todas as operações rejeitam `null` com `IllegalArgumentException`.
- String vazia é aceita: a inversão e as conversões retornam vazio; a contagem retorna zero; a verificação de palíndromo retorna `true`.
- A comparação de palíndromos é literal: considera maiúsculas, espaços, acentos e pontuação. Assim, `arara` é palíndromo, mas `Arara` não é.
- A contagem também é sensível a maiúsculas e acentos: `'a'`, `'A'` e `'á'` são caracteres distintos.
- A contagem recebe um ponto de código Unicode como `int`: é possível passar tanto `'a'` quanto `0x1F600`, que representa 😀.
- As conversões usam `Locale.ROOT`, evitando dependência do idioma configurado na máquina.

A inversão usa `StringBuilder.reverse`, preservando pares substitutos de caracteres como o emoji testado. Não foi implementada segmentação de grafemas: combinações visuais de vários pontos de código, como certas sequências de emoji ou letras com acento separado, estão fora do contrato deste exemplo.

### Casos cobertos

Foram testadas strings vazias e nulas, um único caractere, números, acentos, pontuação, emoji, tabulação, quebra de linha e textos longos. Os testes dinâmicos confirmam que inverter duas vezes retorna o texto original nos exemplos selecionados.

O cenário longo possui 100.000 caracteres e verifica inversão, contagem, palíndromo e conversões. `assertTimeout` usa um limite de cinco segundos para detectar demora excessiva nessa execução; isso não equivale a um estudo de desempenho.

```java
@Test
void contagemDeA() {
    ManipuladorStrings m = new ManipuladorStrings();
    assertEquals(3, m.contarOcorrencias("banana", 'a'));
}
```

**Resultado: 31 execuções aprovadas.**

## 4. Lista de tarefas — slides 75–76

O projeto `Tarefas_JUnit_P1` contém `Tarefa`, `GerenciadorTarefas` e os testes. Uma tarefa possui ID, descrição, data de criação e status de conclusão. `Tarefa` é imutável; concluir cria uma versão com o mesmo ID e data, alterando apenas o status.

| Funcionalidade | Método |
|---|---|
| Adicionar | `adicionar(Tarefa)` |
| Remover | `remover(id)` |
| Concluir uma tarefa | `concluir(id)` |
| Concluir todas | `concluirTodas()` |
| Listar | `listar()` |
| Filtrar por status | `filtrarPorStatus(concluida)` |
| Filtrar pela descrição | `filtrarPorDescricao(trecho)` |
| Ordenar por criação | `ordenarPorData()` |
| Salvar e carregar | `salvar(Path)` e `carregar(Path)` |

### Duplicidade e validação

A identidade é o ID. Adicionar novamente o mesmo ID retorna `false` e preserva a tarefa original, mesmo que o segundo objeto tenha outra descrição. Descrições iguais com IDs diferentes são permitidas. Remover uma tarefa retorna `true` na primeira vez e `false` se o ID já não existir.

IDs devem ser positivos; descrição não pode ser nula, vazia ou composta somente de espaços; data é obrigatória. Adicionar uma tarefa nula lança `IllegalArgumentException`.

Concluir uma tarefa já concluída mantém seu status e não cria uma duplicata. A chamada retorna `true` quando o ID existe e `false` quando não existe. Concluir todas em uma lista vazia é permitido.

### Filtros e ordenação

Há testes para tarefas pendentes e concluídas, além de busca por trecho da descrição sem diferenciar maiúsculas e minúsculas. A busca não remove acentos. Trecho vazio encontra todas; trecho nulo é rejeitado.

A ordenação vai da data mais antiga para a mais recente. Datas iguais são desempatadas pelo ID crescente. A lista original não é reordenada. As listas devolvidas são somente para consulta, e as tarefas imutáveis impedem alterações externas no estado do gerenciador.

### Persistência em arquivo

Foi implementado um formato de texto simples, UTF-8, com cabeçalho `TAREFAS_V1`. Cada linha possui ID, status, data no formato de `Instant` e descrição em Base64, separados por tabulação. Base64 serve apenas para preservar o texto e os delimitadores; não é criptografia.

A gravação substitui o conteúdo do arquivo escolhido. A leitura substitui a lista atual somente depois de validar todos os registros. Se o arquivo for inválido, a lista anterior permanece intacta. Registros com IDs repetidos são rejeitados com `IOException`.

Os testes usam `@TempDir`, escrevendo arquivos temporários independentes. Foram verificados:

- Salvar e carregar preservando IDs, descrições, datas e status.
- Descrições com acentos, vírgulas, ponto e vírgula, tabulação, quebra de linha e emoji.
- Carregar duas vezes sem duplicar tarefas.
- Salvar uma lista vazia sobre um arquivo anterior.
- Arquivo inexistente, cabeçalho inválido, linha malformada e status inválido.
- IDs duplicados dentro do arquivo.
- Falha de gravação ao passar um diretório como destino.

O carregamento malformado gera `IOException`, e o erro não é escondido do chamador.

**Resultado: 23 execuções aprovadas.**

## 5. Resultados e instruções de execução

| Projeto | Execuções aprovadas | Falhas |
|---|---:|---:|
| Calculadora e HelloJUnit | 34 | 0 |
| Manipulação de strings | 31 | 0 |
| Gerenciador de tarefas | 23 | 0 |
| **Total** | **88** | **0** |
