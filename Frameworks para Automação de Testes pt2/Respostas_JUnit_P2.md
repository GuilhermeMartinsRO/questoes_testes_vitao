## 1. Validação de Usuario e injeção de dependências

### Regras implementadas

| Campo | Regra adotada | Exemplos aceitos | Exemplos rejeitados |
|---|---|---|---|
| Nome | Letras, incluindo acentos; um espaço entre palavras. | `Ana`, `João Silva`, `Érica Souza` | `Ana1`, `Ana!`, ` Ana`, `Ana  Maria` |
| E-mail | Padrão `usuario@dominio`; parte local com letras ASCII, números, ponto e sublinhado; domínio com letras ASCII e números. | `ana@ufu`, `ana.silva@dominio1`, `ana_1@UFU` | `aná@ufu`, `ana+1@ufu`, `ana@@ufu`, `ana@uf-u` |
| Senha | Não pode ser nula, vazia ou composta apenas de espaços em branco. O conteúdo é preservado, inclusive maiúsculas e espaços internos. | `Senha123`, `outra senha`, `ação` | `null`, `""`, `" "` |
| Algoritmo | Nome não nulo nem vazio; precisa ser reconhecido pelo MessageDigest. | `SHA-256`, `MD5`, `SHA-1` | `SHA-999`, `INEXISTENTE` |

**Decisão sobre o enunciado:** no slide 18, a frase do domínio termina em “caracteres alfanuméricos ou;”. Como não informa o caractere adicional, foi adotada apenas a parte explícita: letras e números. Assim, `ana@ufu.br` é rejeitado nesta atividade. Essa é uma regra didática do enunciado, não uma validação geral de endereços reais. Os nomes aceitam letras acentuadas; o nome deve vir sem espaços extras no início ou no fim.

Os setters validam antes de alterar os campos. Uma alteração inválida preserva o valor anterior. Há getters para nome, e-mail, hash e algoritmo; não há um setter público de hash que permita ignorar a criação por `setSenha`.

```java
Usuario usuario = new Usuario();
usuario.setNome("Ana Silva");
usuario.setEmail("ana@ufu");
usuario.setSenha("Senha123");
boolean autenticado = usuario.autenticar("Senha123"); // true
```

O hash utiliza `MessageDigest`, entrada em UTF-8 e representação Base64. A senha original não é armazenada. O algoritmo padrão ao definir a senha é SHA-256. Os algoritmos e o hash simples reproduzem o objetivo didático dos slides; este exemplo não constitui uma solução de armazenamento de senhas para produção.

### Controle de tentativas

Foi adotada uma janela deslizante de 30 segundos para falhas de senha. O estado pertence a cada instância de `Usuario`.

| Situação | Comportamento |
|---|---|
| Primeira, segunda e terceira falhas recentes | Retorna `false`. |
| Quarta falha em menos de 30 segundos | Lança `ExceededAttemptsException` e bloqueia por 60 segundos a partir dessa falha. |
| Tentativa durante o bloqueio, inclusive com senha correta | Lança `ExceededAttemptsException`. |
| Tentativa durante o bloqueio | Não aumenta o prazo já estabelecido. |
| Exatamente 60 segundos após o início do bloqueio | Libera a autenticação e limpa as falhas anteriores. |
| Falha com idade de exatamente 30 segundos | Sai da janela, pois o enunciado diz “menos de 30 segundos”. |
| Senha correta antes do bloqueio | Retorna `true` e limpa o histórico de falhas. |
| Entrada nula/vazia ou algoritmo desconhecido, fora do bloqueio | Lança a exceção correspondente; não conta como senha incorreta. |

O limite foi interpretado como **quatro autenticações malsucedidas**. Uma senha correta depois de três falhas, antes de existir bloqueio, ainda autentica. A regra de sucesso e reinício da contagem não estava detalhada no slide e foi explicitada para tornar o comportamento verificável.

As falhas são armazenadas em uma fila de horários. A cada tentativa, são removidas as que têm 30 segundos ou mais; uma nova falha é acrescentada; a quarta dispara o bloqueio. O desbloqueio é verificado no começo da próxima chamada, sem processo em segundo plano.

### Testar o tempo sem esperar

`Usuario` possui um construtor que recebe `java.time.Clock`. O construtor sem argumentos usa o relógio real. Os testes usam `RelogioControlavel`, cujo horário avança imediatamente pelo método `avancarMillis`.

```java
RelogioControlavel relogio = new RelogioControlavel();
Usuario usuario = new Usuario(relogio);
usuario.setSenha("correta");
// ... provocar quatro falhas e verificar a exceção ...
relogio.avancarMillis(60000);
assertTrue(usuario.autenticar("correta"));
```

Esse relógio é uma dependência da aplicação fornecida pelo teste. Já `TestInfo`, `TestReporter` e `RepetitionInfo` são parâmetros fornecidos pelo próprio JUnit aos métodos de teste. São duas formas distintas de fornecimento de dependências usadas neste projeto.

### TestInfo, TestReporter e RepetitionInfo

`UsuarioValidacaoTest` recebe `TestInfo` e `TestReporter` em `@BeforeEach` e publica o nome de cada cenário. `AutenticacaoTempoTest` usa `@RepeatedTest(4)` e recebe os três objetos: `RepetitionInfo` fornece o número da repetição, `TestInfo` identifica o cenário e `TestReporter` registra a quantidade de falhas.

Cada repetição começa com um usuário novo. Na repetição 1, provoca uma falha; na 2, duas; na 3, três; na 4, quatro e verifica a exceção. O teste prepara as tentativas necessárias dentro da própria repetição, sem depender da ordem nem de estado compartilhado entre execuções.

Foram testados os limites de 29.999 ms, 30.000 ms, 59.999 ms e 60.000 ms, uma janela deslizante com falhas espaçadas, isolamento entre usuários e reinício da contagem após sucesso.

## 2. Testes parametrizados

A anotação correta no JUnit é `@ParameterizedTest`. O projeto usa a grafia da API, corrigindo a variação “ParametrizedTest” presente nos slides.

### 2.1. Senhas fornecidas por ValueSource

Há um teste com senhas válidas e outro com tentativas incorretas. Cada invocação cria um usuário novo para não acumular falhas entre os dados de teste.

```java
@ParameterizedTest
@ValueSource(strings = {"Senha123", "outra senha", "ação"})
void senhasValidasComValueSource(String senha) {
    Usuario usuario = new Usuario();
    usuario.setSenha(senha);
    assertTrue(usuario.autenticar(senha));
}
```

### 2.2. Sobrecarga com algoritmo e exceções

As assinaturas principais são:

```java
void setSenha(String senha)
void setSenha(String senha, String algoritmo) throws NoSuchAlgorithmException
boolean autenticar(String senha)
boolean autenticar(String senha, String algoritmo) throws NoSuchAlgorithmException
```

Foi necessário permitir escolher o algoritmo também no cadastro: o hash armazenado precisa corresponder ao algoritmo usado na comparação. `autenticar(senha)` usa o algoritmo do cadastro. A versão com dois parâmetros calcula a tentativa com o algoritmo informado e compara os bytes com o hash armazenado. Um algoritmo diferente do cadastro não produz o mesmo hash nos casos testados e a autenticação é rejeitada.

```java
usuario.setSenha("Senha123", "MD5");
assertTrue(usuario.autenticar("Senha123", "MD5"));
assertThrows(NoSuchAlgorithmException.class,
    () -> usuario.autenticar("Senha123", "SHA-999"));
```

Foram testados três nomes desconhecidos, tanto no cadastro quanto na autenticação. Se o cadastro com algoritmo inválido falha, a senha antiga continua válida. Nomes de algoritmo nulos ou vazios recebem `IllegalArgumentException`.

### 2.3. Algoritmos por ValueSource e EnumSource

```java
@ParameterizedTest
@ValueSource(strings = {"SHA-256", "MD5", "SHA-1"})
void algoritmosComValueSource(String algoritmo) throws Exception {
    verificarAlgoritmo(algoritmo);
}

@ParameterizedTest
@EnumSource(Algoritmo.class)
void algoritmosComEnumSource(Algoritmo algoritmo) throws Exception {
    verificarAlgoritmo(algoritmo.nome());
}
```

A enumeração define `SHA_256`, `MD5` e `SHA_1`, cada constante associada ao nome esperado por `MessageDigest`. O método compartilhado verifica senha correta, senha incorreta e a autenticação sem argumento explícito de algoritmo. Ele está no arquivo de teste, evitando repetição das mesmas verificações.

Também foram incluídos valores conhecidos dos hashes de `abc`, calculados por cada algoritmo, para verificar a representação Base64 e evitar que o teste dependa apenas de cadastrar e comparar pelo mesmo código.

### 2.4. CsvSource e CsvFileSource

Cada linha contém algoritmo, senha cadastrada, tentativa e resultado esperado. As duas versões usam os mesmos seis cenários: sucesso e falha para cada um dos três algoritmos.

```java
@ParameterizedTest
@CsvSource({
    "SHA-256,Senha123,Senha123,true",
    "SHA-256,Senha123,errada,false"
})
void autenticacaoComCsvSource(String algoritmo, String senha,
        String tentativa, boolean esperado) throws Exception {
    verificarCaso(algoritmo, senha, tentativa, esperado);
}
```

O trecho acima mostra duas linhas; o código entregue contém as seis.

```java
@ParameterizedTest
@CsvFileSource(resources = "/autenticacao.csv",
    numLinesToSkip = 1, encoding = "UTF-8")
void autenticacaoComCsvFileSource(String algoritmo, String senha,
        String tentativa, boolean esperado) throws Exception {
    verificarCaso(algoritmo, senha, tentativa, esperado);
}
```

O CSV está em `src/test/resources/autenticacao.csv`. A primeira linha contém o cabeçalho e é ignorada. O JUnit converte a última coluna para `boolean`.

### 2.5. Vantagens e desvantagens

| Fonte | Vantagens | Desvantagens | Uso neste projeto |
|---|---|---|---|
| `@ValueSource` | Curta e direta para um valor por invocação. | Não representa diretamente linhas com vários argumentos. | Variação de senha ou nome do algoritmo. |
| `@EnumSource` | Usa constantes tipadas e centraliza as opções. | Requer criar a enumeração; não representa diretamente um nome inválido arbitrário. | Algoritmos válidos. |
| `@CsvSource` | Reúne entrada e resultado esperado no próprio teste. | Tabelas grandes e regras de aspas dificultam manutenção. | Combinações pequenas de autenticação. |
| `@CsvFileSource` | Separa dados do código e facilita ampliar a tabela. | Exige manter recurso, caminho e formato; dados ficam menos visíveis no método. | As mesmas combinações em arquivo. |

As fontes mudam a maneira de fornecer dados, não as regras da autenticação. Neste exercício, `ValueSource` é suficiente para listas simples, `EnumSource` comunica melhor o conjunto de algoritmos e CSV é mais adequado quando há várias colunas e resultado esperado.

## 3. Revisão dos testes com Hamcrest

Foram consultados os tutoriais Hamcrest.org e Vogella indicados nos slides. A sintaxe `assertThat(valor, matcher)` permite expressar condições com matchers de igualdade, texto, coleções, mapas e propriedades. O projeto usa as APIs oficiais do Hamcrest 2.2 e mantém JUnit para execução e captura de exceções.

### Testes selecionados para reescrita

| Cenário | Verificação com JUnit | Alternativa com Hamcrest | Avaliação |
|---|---|---|---|
| Hash com várias condições | Várias chamadas a `assertNotNull`, `assertFalse`, `assertNotEquals`, `assertEquals`. | `allOf`, `not`, `emptyOrNullString`, `equalTo`. | Agrupa as condições relacionadas ao mesmo resultado. |
| Nome e e-mail do cadastro | Uma igualdade por getter. | `hasProperty` dentro de `allOf`. | Descreve o estado do objeto, mas nomes de propriedades são strings. |
| Sequência de resultados | Comparar lista ou acessar posições. | `contains(false, true)`. | Explicita valores, ordem e tamanho. |
| Hashes e tamanhos por algoritmo | Verificar cada elemento e entrada do mapa. | `everyItem`, `hasSize`, `hasEntry`. | Deixa claras as condições da coleção e do mapa. |
| Mensagem de bloqueio | Capturar a exceção e testar texto com várias condições. | `assertThrows` com `allOf(containsString(...))`. | Mantém a captura explícita e melhora a leitura do conteúdo esperado. |

### Exemplo antes e depois

Versão JUnit para um hash:

```java
assertNotNull(hash);
assertFalse(hash.isEmpty());
assertNotEquals("abc", hash);
assertEquals(hashEsperado, hash);
```

Versão alternativa:

```java
assertThat(hash, allOf(
    not(emptyOrNullString()),
    not(equalTo("abc")),
    equalTo(hashEsperado)
));
```

O valor exato do hash já implica algumas condições; foram mantidas para demonstrar a composição de matchers. Nos testes entregues, a comparação de mapas e coleções é o caso de ganho mais claro:

```java
assertThat(tamanhos, allOf(
    hasEntry("SHA-256", 32),
    hasEntry("MD5", 16),
    hasEntry("SHA-1", 20)
));
```

Para exceções, a captura continua com JUnit:

```java
ExceededAttemptsException erro = assertThrows(
    ExceededAttemptsException.class,
    () -> usuario.autenticar("errada")
);
assertThat(erro.getMessage(), allOf(
    containsString("tentativas"),
    containsString("um minuto")
));
```

As três falhas anteriores são preparadas antes desse trecho no teste completo. As cinco alternativas estão em `UsuarioHamcrestTest.java`, junto dos testes originais. Igualdades simples e verificações booleanas permaneceram com JUnit quando a troca não oferecia uma melhoria clara.

## 4. Resultados e execução

**Resultado real: 87 execuções de teste aprovadas, nenhuma falha ou teste ignorado.** A contagem inclui cada linha parametrizada e cada repetição, não corresponde a 87 métodos diferentes.

| Classe | Execuções |
|---|---:|
| `UsuarioValidacaoTest` | 36 |
| `AutenticacaoTempoTest` | 12 |
| `AutenticacaoParametrizadaTest` | 34 |
| `UsuarioHamcrestTest` | 5 |
| **Total** | **87** |