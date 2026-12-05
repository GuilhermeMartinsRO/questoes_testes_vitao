# Atividades — Refatoração, Parte 2

Foram preparados seis exemplos pequenos em Java, um para cada categoria apresentada nos slides. Cada exemplo contém uma versão `antes`, uma versão `depois` e testes JUnit.

## 1. Comparação de três IDEs por categoria

Foram consideradas as ferramentas de refatoração para **Java**.

### 1.1. Compondo métodos

| Refatoração | IntelliJ IDEA | Eclipse | Apache NetBeans |
| --- | --- | --- | --- |
| Extract Method | Direto: Extract Method | Direto: Extract Method | Direto: Introduce Method |
| Extract Variable | Direto: Introduce Variable | Direto: Extract Local Variable | Direto: Introduce Variable |
| Inline Method / Variable | Direto: Inline | Direto: Inline | Direto: Inline |

### 1.2. Movendo recursos entre objetos

| Refatoração | IntelliJ IDEA | Eclipse | Apache NetBeans |
| --- | --- | --- | --- |
| Move Method | Direto: Move, inclusive para método de instância com destino adequado | Direto: Move, inclusive método de instância para um componente | Move Members documentado; o cenário específico de método de instância do exemplo não foi confirmado |
| Extract Class | Direto: extração de campos e métodos para outro objeto | Direto para agrupar campos em um objeto; movimentar métodos pode exigir outra operação | Comando completo equivalente não confirmado |

### 1.3. Organizando dados

| Refatoração | IntelliJ IDEA | Eclipse | Apache NetBeans |
| --- | --- | --- | --- |
| Replace Magic Number with Symbolic Constant | Direto: Extract Constant | Direto: Extract Constant | Direto: Introduce Constant |
| Encapsulate Field | Direto: Encapsulate Fields | Direto: Encapsulate Field | Direto: Encapsulate Fields |

### 1.4. Simplificando expressões condicionais

| Refatoração | IntelliJ IDEA | Eclipse | Apache NetBeans |
| --- | --- | --- | --- |
| Decompose Conditional | Composto: extrair a condição e os dois ramos | Composto: extrair a condição e os dois ramos | Composto: Introduce Method na condição e nos ramos |
| Consolidate Duplicate Conditional Fragments | Pode ser construída com edição e extrações; comando específico não confirmado | Pode ser construída com edição e extrações; comando específico não confirmado | Pode ser construída com edição e extrações; comando específico não confirmado |

### 1.5. Simplificando chamadas de métodos

| Refatoração | IntelliJ IDEA | Eclipse | Apache NetBeans |
| --- | --- | --- | --- |
| Rename Method | Direto: Rename | Direto: Rename | Direto: Rename |
| Adicionar, remover ou reorganizar parâmetros | Direto: Change Signature | Direto: Change Method Signature | Direto: Change Method Parameters |
| Introduce Parameter Object | Direto: Extract Parameter Object | Direto: Introduce Parameter Object | Comando específico não confirmado |

### 1.6. Lidando com generalização

| Refatoração | IntelliJ IDEA | Eclipse | Apache NetBeans |
| --- | --- | --- | --- |
| Pull Up Method / Field | Direto: Pull Members Up | Direto: Pull Up | Direto: Pull Up |
| Push Down Method / Field | Direto: Push Members Down | Direto: Push Down | Direto: Push Down |
| Extract Interface / Superclass | Direto | Direto | Direto |

## 2. Exemplos implementados

| Pasta em `projetos/` | Categoria | Problema ilustrado | Refatoração e resultado |
| --- | --- | --- | --- |
| `01-extract-method` | Compondo métodos | Método que mistura soma de produtos e aplicação de desconto | Extract Method: a soma passa para `calcularSubtotal()` |
| `02-move-method` | Movendo recursos entre objetos | Feature Envy: a calculadora utiliza exclusivamente os dados de `Pedido` | Move Method: o cálculo passa para `Pedido.calcularTotal()` |
| `03-extract-constant` | Organizando dados | Número mágico `500` no cálculo do frete | O valor passa a ser `TAXA_POR_QUILO_CENTAVOS` |
| `04-decompose-conditional` | Simplificando expressões condicionais | Regra de meia-entrada e cálculos embutidos no mesmo método | Decompose Conditional: extração de `temDireitoAMeia()`, `precoMeia()` e `precoInteira()` |
| `05-rename-method` | Simplificando chamadas de métodos | Nome pouco expressivo: `c()` | Rename Method: o nome passa a ser `calcularArea()` |
| `06-pull-up-method` | Lidando com generalização | Método `apresentar()` duplicado em `Aluno` e `Professor` | Pull Up Method: a implementação fica apenas em `Pessoa` |

## 3. Cenários de teste e resultados

| Exemplo | Cenários verificados | Testes antes | Testes depois |
| --- | --- | ---: | ---: |
| Pedido — extração | Pedido vazio; produto gratuito; total de 9.999 centavos; limite de 10.000; total de 25.000 | 5 | 5 |
| Pedido — movimentação | Quantidades 0, 1 e 3, com preço unitário de 2.500 centavos | 3 | 3 |
| Frete | Pesos 0, 1 e 4; resultados 0, 500 e 2.000 centavos | 3 | 3 |
| Ingresso | Idades 11, 12, 59 e 60; estudante adulto; pessoa com dois critérios de desconto | 6 | 6 |
| Retângulo | Largura zero; quadrado 3 × 3; retângulo 4 × 5 | 3 | 3 |
| Pessoas | Apresentação de aluno e professor; nome vazio; independência dos nomes de dois objetos | 4 | 4 |
| **Total** | **Mesmos cenários funcionais nas duas versões** | **24** | **24** |

Na primeira execução, as versões `antes` passaram nos 24 testes pelo JUnit Console. Em seguida, foram preparadas as versões `depois`.

## 4. Refatorações manuais realizadas

### 4.1. Extract Method

Identifiquei o bloco responsável pela soma dos produtos e o transferi para `calcularSubtotal(int[] precosCentavos)`. A variável acumuladora passou a ser local desse método, que devolve o subtotal. O cálculo de desconto continuou no método original.

### 4.2. Move Method

Observei que `CalculadoraPedido.calcularTotal()` só consultava dados de `Pedido`. Transferi a multiplicação para `Pedido.calcularTotal()`, junto dos atributos utilizados. Mantive o método da calculadora como uma delegação para não exigir alterações nos clientes e nos testes existentes.

### 4.3. Replace Magic Number with Symbolic Constant

Identifiquei que `500` representa a cobrança de cinco reais por quilo e criei a constante privada `TAXA_POR_QUILO_CENTAVOS`. Substituí o literal pela constante, mantendo o valor e a multiplicação.

### 4.4. Decompose Conditional

Extraí a condição para `temDireitoAMeia(int idade, boolean estudante)` e os valores retornados para `precoMeia()` e `precoInteira()`. O método público passou a expressar a decisão em termos do domínio.

### 4.5. Rename Method

Renomeei `Retangulo.c()` para `Retangulo.calcularArea()` e atualizei as três chamadas nos testes. Mantive os parâmetros e a multiplicação.

### 4.6. Pull Up Method

Comparei as implementações de `apresentar()` em `Aluno` e `Professor`, confirmei que eram iguais e utilizavam o atributo `nome`, já definido em `Pessoa`. Transferi a implementação para a superclasse e removi as duas cópias das subclasses.

## 5. Aplicação com a primeira IDE: IntelliJ IDEA

| Exemplo | Operação a aplicar no IntelliJ | Configuração ou conferência |
| --- | --- | --- |
| 01 | Selecionar a declaração de `subtotal` e o laço; usar **Refactor → Extract → Method** | Nome `calcularSubtotal`; retorno `int`; receber o array de preços |
| 02 | Selecionar `calcularTotal` em `CalculadoraPedido`; usar **Refactor → Move** | Escolher o objeto `pedido` como destino; conferir o cálculo na classe `Pedido` |
| 03 | Selecionar `500`; usar **Refactor → Extract → Constant** | Nome `TAXA_POR_QUILO_CENTAVOS`; constante privada |
| 04 | Aplicar **Extract Method** na expressão booleana e, separadamente, nos dois ramos | Nomes `temDireitoAMeia`, `precoMeia` e `precoInteira` |
| 05 | Selecionar o método `c`; usar **Refactor → Rename** | Novo nome `calcularArea`; atualizar os usos nos testes |
| 06 | Selecionar `apresentar` em `Aluno`; usar **Refactor → Pull Members Up** | Destino `Pessoa`; mover a implementação, sem torná-la abstrata |

**Comentário sobre o processo documentado:** a IDE automatiza tarefas mecânicas, como atualizar usos e construir a assinatura do método extraído. Ainda é preciso escolher nomes, conferir acessibilidade e verificar se a transformação corresponde à intenção. Um comando de movimentação pode gerar uma estrutura equivalente com detalhes diferentes da versão manual.

## 6. Repetição na segunda IDE: Eclipse, e comparação

| Exemplo | Operação correspondente no Eclipse | Resultado a conferir |
| --- | --- | --- |
| 01 | **Refactor → Extract Method** no bloco de soma | Método `calcularSubtotal` com o retorno necessário |
| 02 | **Refactor → Move** no método da calculadora | Cálculo movido para `Pedido`; preservar ou restaurar a delegação na origem |
| 03 | **Refactor → Extract Constant** no literal | Constante privada com o nome indicado |
| 04 | Três aplicações de **Refactor → Extract Method** | Condição e dois ramos em métodos separados |
| 05 | **Refactor → Rename** no método `c` | Declaração e chamadas atualizadas |
| 06 | **Refactor → Pull Up** em `apresentar` | Implementação em `Pessoa`, sem cópias nas subclasses |

### Comparativo documental entre IntelliJ e Eclipse

| Critério | IntelliJ IDEA | Eclipse |
| --- | --- | --- |
| Acesso às operações | Menu Refactor e ações de busca; algumas operações podem ocorrer diretamente no editor | Menu Refactor, menus de contexto e assistentes |
| Extract Method no mapa de atalhos padrão Windows/Linux | `Ctrl + Alt + M` | `Alt + Shift + M` |
| Rename no mapa de atalhos padrão Windows/Linux | `Shift + F6` | `Alt + Shift + R` |
| Revisão das mudanças | Oferece prévia conforme a operação e sua configuração | Assistentes permitem examinar alterações e condições de aplicação |
| Simplicidade nos exemplos | Possui as operações necessárias, com três extrações para o caso condicional | Possui as operações necessárias, com a mesma decomposição do caso condicional |
| Responsabilidade do desenvolvedor | Escolher nomes e destino, revisar usos e executar testes | Escolher nomes e destino, revisar usos e executar testes |

### Quantidade de operações previstas

Os números abaixo contam invocações de refatoração planejadas, não cliques ou tempos medidos. Seleção, configuração, revisão e execução dos testes são etapas adicionais.

| Exemplo | IntelliJ | Eclipse | Ajuste adicional possível |
| --- | ---: | ---: | --- |
| Extract Method | 1 | 1 | Conferir parâmetro e retorno |
| Move Method | 1 | 1 | Preservar/restaurar delegação |
| Extract Constant | 1 | 1 | Conferir visibilidade |
| Decompose Conditional | 3 | 3 | Uma extração para cada parte |
| Rename Method | 1 | 1 | Conferir atualização dos testes |
| Pull Up Method | 1 | 1 | Remover eventual cópia restante |