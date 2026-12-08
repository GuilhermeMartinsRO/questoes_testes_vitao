## 1. Dummy Object, Fake Object e Test Spy

| Tipo | Definição | Exemplo prático | Como participa da verificação |
|---|---|---|---|
| Dummy Object | Objeto passado para preencher uma dependência que não será utilizada naquele cenário. | Notificador exigido no construtor, mas não usado na consulta de um cliente. | Não fornece uma resposta necessária ao teste nem registra interações. |
| Fake Object | Implementação funcional simplificada de uma dependência. | Repositório que salva e busca clientes em um `Map`, sem banco externo. | Permite exercitar o serviço e verificar resultados usando seu comportamento simplificado. |
| Test Spy | Dublê que registra chamadas e seus argumentos para inspeção posterior. | Notificador que registra as mensagens enviadas em uma lista. | O teste consulta os registros e verifica quantidade e conteúdo. |

Essas definições seguem a classificação de Martin Fowler e Gerard Meszaros [1]. O papel depende do uso no teste: criar um objeto com `mock()` não significa que ele necessariamente será usado como Mock Object. Quando apenas fornece respostas programadas, faz o papel de stub; quando suas interações são verificadas, participa da verificação de comportamento.

### Exemplos implementados

Os exemplos completos estão em `DublesManuaisTest.java`. A classe `Cadastro` recebe um repositório e um notificador. Consultar um nome usa apenas o repositório; cadastrar salva o cliente e envia uma mensagem.

**Dummy:** o teste fornece um notificador para preencher o construtor. Seu método lança `AssertionError` caso seja chamado indevidamente; no cenário correto de consulta ele nunca é executado.

```java
Cadastro cadastro = new Cadastro(fake, new NotificadorDummy());
assertEquals("Ana", cadastro.consultarNome("1"));
```

**Fake:** o repositório em memória implementa as operações de salvar e buscar. Sua resposta depende do que foi salvo, e não de uma resposta fixa programada para cada chamada.

```java
class RepositorioEmMemoria implements Repositorio {
    private final Map<String, Cliente> dados = new HashMap<>();
    public void salvar(Cliente cliente) { dados.put(cliente.id(), cliente); }
    public Cliente buscar(String id) { return dados.get(id); }
}
```

**Spy:** o notificador registra mensagens sem enviar e-mail de verdade. Após o cadastro, o teste verifica os registros.

```java
class NotificadorSpy implements Notificador {
    final List<String> mensagens = new ArrayList<>();
    public void enviar(String mensagem) { mensagens.add(mensagem); }
}
// Após cadastro.cadastrar(new Cliente("1", "Ana")):
assertEquals(List.of("Cadastrado: Ana"), spy.mensagens);
```

O Test Spy conceitual pode ser escrito manualmente, como acima. O `spy()` do Mockito é uma ferramenta específica que também executa métodos reais por padrão e permite substituir parte deles. São conceitos relacionados, mas um Test Spy não precisa envolver um objeto real.

**Resultado:** os três testes manuais passaram.

## 2. EasyMock: tutorial inicial e três amostras

O fluxo é registrar expectativas, ativar os mocks com `replay`, executar o código e verificar expectativas com `verify`. `EasyMockSupport` permite gerenciar vários mocks em conjunto com `replayAll()` e `verifyAll()` [2–3].

### Amostra A — ExampleTest

São oito testes. A amostra verifica notificações de criação e alteração, votos a favor e contra remoção, remoção de documento inexistente e respostas calculadas/delegadas. `expectLastCall().times(3)` exige três notificações de alteração; `andReturn` controla os votos; `andAnswer` calcula uma resposta; `andDelegateTo` delega a uma implementação. A classe usa `@Mock`, `@TestSubject` e `EasyMockRule`.

Saída capturada da execução individual:

```text
[         8 tests found           ]
[         0 tests skipped         ]
[         8 tests started         ]
[         0 tests aborted         ]
[         8 tests successful      ]
[         0 tests failed          ]
```

### Amostra B — SupportTest

Dois testes mostram criação programática do mock, associação ao objeto testado e gerenciamento por `EasyMockSupport`. O segundo usa `IMocksControl`, programa um voto favorável e verifica a remoção. O `@BeforeEach` cria um cenário novo para cada teste.

Saída capturada da execução individual:

```text
[         2 tests found           ]
[         0 tests skipped         ]
[         2 tests started         ]
[         0 tests aborted         ]
[         2 tests successful      ]
[         0 tests failed          ]
```

### Amostra C — AnnotatedMockWithRuleTest

Um teste destaca a integração com JUnit 4 por `@Rule`. `@Mock` identifica a dependência e `@TestSubject` identifica o objeto que a recebe. O teste exige uma notificação de adição com o título correto. Essa amostra reduz a configuração manual.

Saída capturada da execução individual:

```text
[         1 tests found           ]
[         0 tests skipped         ]
[         1 tests started         ]
[         0 tests aborted         ]
[         1 tests successful      ]
[         0 tests failed          ]
```

## 3. Mockito: exemplos testados e recursos destacados

### A. Respostas programadas e verificação

```java
when(listener.voteForRemoval("Aula")).thenReturn((byte) 1);
documentos.addDocument("Aula", "TDD");
assertTrue(documentos.removeDocument("Aula"));
verify(listener).documentAdded("Aula");
verify(listener).voteForRemoval("Aula");
verify(listener).documentRemoved("Aula");
```

O teste controla a resposta da dependência e verifica as três chamadas. É útil porque permite testar o serviço sem executar a implementação real do colaborador.

### B. Exceções: stub sabotador

```java
when(listener.voteForRemoval("Aula"))
    .thenThrow(new IllegalStateException("Serviço indisponível"));
assertThrows(IllegalStateException.class,
    () -> documentos.removeDocument("Aula"));
verify(listener, never()).documentRemoved(anyString());
```

Depois de cadastrar o documento, o teste força a falha na votação. Confirma a propagação da exceção e que a notificação de remoção não acontece. `never()` torna explícita uma interação proibida nesse cenário. O teste não afirma que o serviço recupera da falha: o comportamento observado é a propagação.

### C. Spy e substituição seletiva

```java
List<String> lista = spy(new ArrayList<String>());
lista.add("Ana");
assertEquals("Ana", lista.get(0));
doReturn("Resposta programada").when(lista).get(10);
assertEquals("Resposta programada", lista.get(10));
assertEquals(1, lista.size());
verify(lista).add("Ana");
```

A inclusão e a consulta da posição zero usam comportamento real. Apenas a posição 10 recebe um retorno programado. `doReturn` evita executar `get(10)` durante a configuração, o que normalmente lançaria erro de índice. Esse exemplo é didático: uma coleção real costuma bastar para testar código de aplicação.

### D. ArgumentCaptor

O teste cria um documento, captura o título enviado a `documentAdded` e verifica seu conteúdo. `ArgumentCaptor` é especialmente útil quando o próprio serviço constrói um objeto e o teste precisa inspecionar seus campos.

### E. InOrder

O teste adiciona um documento e depois o atualiza. `InOrder` verifica que `documentAdded` ocorre antes de `documentChanged`. Deve ser usado quando a ordem fizer parte do comportamento exigido.

## 4. Comparativo: EasyMock, jMock e Mockito

| Aspecto | EasyMock | jMock | Mockito |
|---|---|---|---|
| Estilo | Registrar expectativas, `replay`, executar e `verify`. | Declarar `Expectations`, executar e conferir o contexto. | Configurar respostas, executar e verificar interações selecionadas. |
| Retorno programado | `expect(...).andReturn(...)` | `will(returnValue(...))` | `when(...).thenReturn(...)` |
| Exceção programada | `andThrow(...)` | `will(throwException(...))` | `thenThrow(...)`; `doThrow(...)` para métodos `void`. |
| Quantidade | `times(...)`, `once()` | `oneOf(...)`, `exactly(...)` | `verify(..., times(...))`, `never()` |
| Ordem | Mocks estritos ou controle de ordem. | Sequências declaradas nas expectativas. | `InOrder` quando necessário. |
| Chamada não esperada | Mock padrão rejeita; nice mock permite retornos padrão. | Rejeita chamadas não previstas ou não permitidas. | Em geral permite e devolve valores padrão; verificações selecionam o que conferir. |
| Esforço | Evita classes manuais; exige a mudança para replay. | Evita classes manuais; expectativas ficam em um bloco declarativo. | Evita classes manuais; não há etapa de replay. |

### Como cada framework ajuda com os tipos de dublê

| Dublê | EasyMock | jMock | Mockito |
|---|---|---|---|
| Dummy | Um mock pode preencher o parâmetro, desde que não seja usado no cenário. | Um objeto criado pelo contexto pode preencher a dependência não utilizada. | `mock(Tipo.class)` pode preencher a dependência não utilizada. |
| Stub | Respostas com `andReturn`, `andThrow` e variantes de stub. | `allowing` e ações como `returnValue`. | `thenReturn`, `thenThrow`, `thenAnswer`. |
| Mock Object | Expectativas e verificação de chamadas. | Expectativas e verificação do contexto. | Registro das chamadas e verificação com `verify`. |
| Test Spy | Captura de argumentos; mocks parciais/delegação ajudam em cenários específicos. | Pode registrar argumentos por ações personalizadas; o foco é verificação por expectativas. | `verify` e `ArgumentCaptor` inspecionam interações; `spy` preserva comportamento real por padrão. |
| Fake Object | A lógica funcional simplificada normalmente é implementada manualmente. | Também requer implementação da lógica do fake. | Também requer implementação da lógica do fake; `mock()` não cria um banco em memória funcional. |

Na prática, as três bibliotecas reduzem a repetição da criação de dublês. Para os exemplos desta atividade, Mockito tornou a verificação posterior mais direta; EasyMock e jMock deixaram as expectativas prévias mais explícitas. A escolha depende do estilo de teste e das necessidades do projeto. Um Fake continua sendo uma implementação simplificada escrita para aquele domínio.

## Execução e entrega

| Grupo | Testes aprovados |
|---|---:|
| Dummy, Fake e Spy manuais | 3 |
| EasyMock: ExampleTest | 8 |
| EasyMock: SupportTest | 2 |
| EasyMock: AnnotatedMockWithRuleTest | 1 |
| Mockito | 5 |
| jMock | 1 |
| **Total** | **20 de 20** |