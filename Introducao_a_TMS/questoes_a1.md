### SLIDE 1

# Quais são os principais vilões nessas histórias?

Erros de programação, falhas de projeto e testes insuficientes. No Ariane 5, houve uma conversão numérica inadequada; no Windows 98, um travamento ao conectar um scanner; no Therac-25, falhas de software e de proteção do equipamento.

# O que poderia ser feito para evitar tais problemas?
       
Revisar o projeto e o código, testar situações reais e extremas, validar componentes reutilizados.

# Como você avalia a qualidade desses softwares?

Os episódios mostram falhas importantes de confiabilidade. No Ariane 5 e no Therac-25, também houve falhas graves na prevenção de danos. No Windows 98, a demonstração revelou falta de estabilidade naquela situação, mas não permite julgar todas as funções do sistema.

# Qual é a relação entre os casos anteriores?

Todos mostram que um defeito pode causar grandes consequências quando os testes, o projeto e as proteções não conseguem detectá-lo ou limitar seus efeitos.

# Quais foram os impactos?

- **Ariane 5:** perda do foguete e dos satélites, prejuízo financeiro e atraso no programa espacial.
- **Windows 98:** interrupção da apresentação e repercussão negativa para a Microsoft.
- **Therac-25:** aplicação de doses excessivas de radiação, ferimentos graves e mortes.


## 2. Outros casos de grande repercussão — Dois casos pesquisados

# Pesquise sobre outros casos de grande repercussão.

**Caso 1 — AWS S3**: um comando de manutenção recebeu um parâmetro incorreto e retirou mais servidores de operação do que deveria. Isso paralisou partes do S3 na região da Virgínia do Norte e afetou serviços dependentes. 

**Caso 2 — CrowdStrike**: uma atualização de configuração do Falcon provocou falhas em computadores Windows. O software tentou ler uma posição de memória indevida, causando travamentos e telas azuis. 

# Quais são os principais vilões nessas histórias?

- **AWS S3:** entrada incorreta em um comando e falta de uma proteção que impedisse retirar servidores demais.
- **CrowdStrike:** defeito no tratamento dos dados da atualização e validação insuficiente antes da distribuição.


# O que poderia ser feito para evitar tais problemas?

- **AWS S3:** limitar o efeito dos comandos e testar a recuperação dos serviços.
- **CrowdStrike:** ampliar os testes, verificar os limites de memória e liberar atualizações aos poucos, acompanhando os resultados.

Essas medidas são propostas de prevenção baseadas nas falhas descritas nos relatos oficiais.

# Como você avalia a qualidade desses softwares?

- **AWS S3:** o episódio revelou fragilidades de disponibilidade e recuperação.
- **CrowdStrike:** o episódio revelou fragilidades de confiabilidade e controle de atualizações.

Essa avaliação se refere aos problemas demonstrados pelos incidentes.

# Qual é a relação entre os casos anteriores?

Nos dois casos, uma mudança operacional afetou muitos sistemas dependentes. Assim como nos casos da aula, faltaram barreiras suficientes para impedir que um erro se tornasse um problema maior.

# Quais foram os impactos?

- **AWS S3:** indisponibilidade por algumas horas e interrupção de aplicações e serviços dependentes da região afetada. 
- **CrowdStrike:** aproximadamente 8,5 milhões de dispositivos Windows afetados, segundo estimativa da Microsoft, com interrupções em organizações que prestam serviços críticos. 

## 3. Características e aspectos

# Quais são as características comuns a esses softwares?

Todos realizam tarefas para pessoas ou organizações e dependem da integração entre componentes. Os bons exemplos atendem às necessidades com estabilidade e facilidade de uso; os ruins apresentam falhas que dificultam ou impedem as tarefas.

# Quais aspectos definem as questões de qualidade?

Funcionamento correto, confiabilidade, facilidade de uso, desempenho, proteção dos dados, prevenção de danos, compatibilidade e facilidade de manutenção.

# O que poderia ser feito para melhorar?

Entender as necessidades dos usuários, melhorar a interface, revisar o código, ampliar os testes e acompanhar o funcionamento após a entrega. 

# Onde os pontos falhos poderiam ser corrigidos?

Nos requisitos, no projeto, no código, na interface, nos testes e nos procedimentos de implantação e manutenção.

## 4. Conceito de Qualidade de Software

# Compare as visões de Pressman e Hirama sobre Qualidade de Software. O que há de comum? O que há de diferente?

**Em comum:** os dois relacionam qualidade às necessidades dos envolvidos.

**Diferença:** Pressman destaca a gestão da qualidade, a criação de um produto útil e o valor gerado. Hirama destaca as expectativas de cada grupo: usuários querem facilidade de uso; desenvolvedores, métodos e padrões; gerentes e clientes também consideram custos, prazos e resultados.

# Tente definir com suas palavras o conceito de Qualidade de Software com base no que foi visto.

Qualidade de software é o quanto um sistema atende às necessidades das pessoas, funciona corretamente, é confiável e fácil de usar e pode ser mantido e melhorado.

# Na prática, como os aspectos vistos podem contribuir para avaliar a qualidade de um software existente?

Eles permitem criar critérios de avaliação: verificar funções, registrar falhas, testar a segurança e ouvir os usuários.

# Na prática, como os aspectos vistos podem contribuir para construir um novo software com qualidade?

Eles ajudam a definir requisitos claros, planejar o projeto e os testes, escolher boas práticas e estabelecer critérios de aceitação. 

## 5. Normas de qualidade

# Como as normas definem os aspectos de qualidade enumerados anteriormente?

As normas organizam a qualidade em características que podem ser especificadas, medidas e avaliadas. Por exemplo, confiabilidade envolve continuar funcionando e conseguir se recuperar de falhas.

# Monte uma tabela com a correspondência entre os termos em português e inglês, com suas respectivas definições.

**Características do produto citadas nas diferentes versões:**

|         Português        |         Inglês         |                               Definição simples                                |
|--------------------------|------------------------|--------------------------------------------------------------------------------|
| Funcionalidade           | Functionality          | Oferecer as funções necessárias.                                               |
| Adequação funcional      | Functional suitability | Oferecer funções corretas e suficientes para atender às necessidades.          |
| Confiabilidade           | Reliability            | Funcionar conforme esperado nas condições e no período definidos.              |
| Usabilidade              | Usability              | Permitir que usuários atinjam objetivos com eficácia, eficiência e satisfação. |
| Eficiência               | Efficiency             | Entregar o desempenho necessário sem desperdício de recursos.                  |
| Eficiência de desempenho | Performance efficiency | Cumprir os tempos e a capacidade exigidos usando bem os recursos.              |
| Manutenibilidade         | Maintainability        | Facilitar a análise, a correção, os testes e a alteração do software.          |
| Portabilidade            | Portability            | Facilitar a transferência do software entre ambientes.                         |
| Compatibilidade          | Compatibility          | Compartilhar ambientes e trocar informações com outros produtos.               |
| Segurança da informação  | Security               | Proteger informações e restringir ações a quem tem autorização.                |
| Capacidade de interação  | Interaction capability | Permitir que o usuário interaja com o sistema para realizar suas tarefas.      |
| Flexibilidade            | Flexibility            | Permitir adaptação a mudanças de requisitos, uso ou ambiente.                  |
| Segurança contra danos   | Safety                 | Evitar colocar pessoas, patrimônio ou ambiente em situações perigosas.         |

# Considerando as diferentes versões de normas, houve mudanças nessas definições? São significativas?

Sim. A ISO/IEC 9126 apresentava seis características principais. A ISO/IEC 25010:2011 passou a oito, com segurança e compatibilidade como características próprias.

Em 2023, o modelo de produto passou a nove características: usabilidade deu lugar à capacidade de interação, portabilidade deu lugar à flexibilidade e foi incluída a segurança contra danos (*safety*). Portanto, *security* e *safety* são aspectos diferentes. 

# Considerando as normas mais recentes, comente por que há diferentes categorias de normas dentro da Família SQuaRE.

Porque trabalhar com qualidade exige atividades diferentes.

## 6. Modelos de maturidade de processos

# O que representam os níveis 1 ao 5 no CMMI? O que isso implica para as empresas?

| Nível |           Nome               |                           Significado para a empresa                                      |
|-------|------------------------------|-------------------------------------------------------------------------------------------|
| 1     | Inicial                      | Trabalho pouco previsível, com atuação reativa aos problemas.                             |
| 2     | Gerenciado                   | Projetos planejados, acompanhados e controlados.                                          |
| 3     | Definido                     | Processos padronizados na organização e adaptados aos projetos.                           |
| 4     | Gerenciado quantitativamente | Processos controlados com dados e análises quantitativas para aumentar a previsibilidade. |
| 5     | Em otimização                | Melhoria contínua e inovação baseadas nos resultados dos processos.                       |

Isso melhora o controle e a previsibilidade, mas não garante software sem defeitos.

# Responda à questão anterior, considerando o modelo MPS-BR.

No modelo para software, MPS-SW, a evolução ocorre de **G até A**:

| Nível |            Nome              |                      Significado simples                          |
|-------|------------------------------|-------------------------------------------------------------------|
| G     | Parcialmente gerenciado      | Começa o gerenciamento dos processos básicos.                     |
| F     | Gerenciado                   | Amplia o controle dos processos e dos produtos de trabalho.       |
| E     | Parcialmente definido        | Começa a padronização organizacional dos processos.               |
| D     | Largamente definido          | Amplia a aplicação de processos definidos.                        |
| C     | Definido                     | Consolida o conjunto de processos definidos exigidos pelo modelo. |
| B     | Gerenciado quantitativamente | Usa controle quantitativo para obter processos previsíveis.       |
| A     | Em otimização                | Melhora continuamente os processos com base em seus resultados.   |

A empresa evolui de forma gradual, acumulando exigências. O programa considera especialmente a realidade das micro, pequenas e médias empresas. Os requisitos específicos devem seguir a versão do guia adotada na avaliação. 

# Como uma empresa pode se capacitar para usar um modelo de maturidade? Quais são os benefícios disso?

A empresa pode treinar a equipe, diagnosticar seus processos, definir um plano de melhoria, aplicar as práticas em projetos e acompanhar os resultados.

Os benefícios incluem menos retrabalho, processos mais organizados, maior previsibilidade de prazos e custos e mais confiança dos clientes.

# Pesquise por empresas que sejam certificadas em algum modelo de maturidade.

|      Empresa       |       Modelo      | Nível |
|--------------------|-------------------|-------|
| Stefanini          | MPS-SW — Software | C     |
| Megawork           | MPS-SV — Serviços | C     |
