# Aula 2.1 — Controle de Versões — Parte 1

## Parte 1 — Exercícios teóricos e pesquisas

### A. Gerando versões — slides 19 e 20

#### 1. Qual seria sua estratégia para identificar as versões? Justifique.

Adotaria o versionamento semântico, **SemVer**, no formato `MAJOR.MINOR.PATCH`, definindo a API pública e registrando os lançamentos com tags no Git. O número maior aumenta quando há mudanças incompatíveis; o menor, quando são acrescentadas funcionalidades compatíveis; e o último, quando há correções compatíveis. Essa estratégia ajuda a identificar o impacto de uma atualização e a relacionar cada versão ao código correspondente. Ao aumentar MAJOR, MINOR e PATCH voltam a zero; ao aumentar MINOR, PATCH volta a zero. Uma versão já publicada não deve ser alterada: uma correção recebe outro número.

Fonte: [especificação SemVer 2.0.0](https://semver.org/lang/pt-BR/).

#### 2. Como nomearia a primeira versão para o público?

Considerando que seja o primeiro lançamento estável, com API pública definida, usaria **`1.0.0`**. Se fosse uma prévia para testes, poderia usar `1.0.0-beta.1`; a resposta adota o lançamento estável como premissa.

#### 3. Após o lançamento, uma nova funcionalidade foi implementada. Como nomearia essa versão?

Usaria **`1.1.0`**, supondo que a nova funcionalidade preserve a compatibilidade com a API de `1.0.0`. Se ela quebrasse essa compatibilidade, seria necessário incrementar MAJOR.

#### 4. Considerando a sequência anterior em SemVer, como ficaria o histórico?

| Versão | Alteração |
| --- | --- |
| `1.0.0` | Primeiro lançamento estável para o público. |
| `1.1.0` | Adição de funcionalidade compatível. |

#### 5. Após três correções, duas funcionalidades compatíveis e mais duas correções publicadas em série, qual seria a versão mais recente?

Partindo de `1.1.0` e considerando **uma publicação para cada correção ou funcionalidade**, o histórico seria:

| Etapa | Versão |
| --- | --- |
| Versão anterior | `1.1.0` |
| Primeira correção | `1.1.1` |
| Segunda correção | `1.1.2` |
| Terceira correção | `1.1.3` |
| Primeira funcionalidade compatível | `1.2.0` |
| Segunda funcionalidade compatível | `1.3.0` |
| Primeira correção posterior | `1.3.1` |
| Segunda correção posterior | **`1.3.2`** |

Portanto, a versão mais recente seria **`1.3.2`**. O PATCH é reiniciado a cada incremento de MINOR.

#### 6. Uma nova versão mudou a API de forma crítica. Depois vieram uma versão com funcionalidade e duas com correções. Como fica o histórico?

Interpretando as mudanças críticas como **incompatíveis com a API anterior**, e a funcionalidade posterior como compatível:

| Etapa | Versão |
| --- | --- |
| Última versão da questão 5 | `1.3.2` |
| Mudanças incompatíveis na API | `2.0.0` |
| Nova funcionalidade compatível | `2.1.0` |
| Primeira correção | `2.1.1` |
| Segunda correção | **`2.1.2`** |

Histórico completo dos lançamentos considerados:

`1.0.0 → 1.1.0 → 1.1.1 → 1.1.2 → 1.1.3 → 1.2.0 → 1.3.0 → 1.3.1 → 1.3.2 → 2.0.0 → 2.1.0 → 2.1.1 → 2.1.2`.

#### 7. Pesquise exemplos reais para os termos apresentados.

Os exemplos abaixo são versões históricas verificáveis, sem a intenção de indicar as versões mais recentes dos projetos.

| Termo | Exemplo real e fonte | Característica |
| --- | --- | --- |
| Alpha | [Python 3.13.0a1](https://www.python.org/downloads/release/python-3130a1/) | Prévia inicial para testar funcionalidades ainda em desenvolvimento. |
| Beta | [Python 3.13.0b1](https://www.python.org/downloads/release/python-3130b1/) | Prévia destinada a ampliar os testes pela comunidade e preparar a compatibilidade de outros projetos. |
| Release Candidate (RC) | [Python 3.13.0rc1](https://www.python.org/downloads/release/python-3130rc1/) | Candidato ao lançamento final, com foco em correções e estabilização. |
| Release | [Python 3.13.0](https://www.python.org/downloads/release/python-3130/) | Lançamento estável da série 3.13. |
| Post-release fixes | [Python 3.13.1](https://www.python.org/downloads/release/python-3131/) | Primeiro lançamento de manutenção da série, com correções após 3.13.0. |
| LTS — Long Term Support | [Ubuntu 24.04 LTS — Noble Numbat](https://canonical.com/blog/canonical-releases-ubuntu-24-04-noble-numbat) | Versão com suporte de longo prazo. LTS descreve a política de suporte, não uma posição numérica do SemVer. |

### B. Repositórios e primeiros passos — questão 1, slide 63

#### 1. Pesquise pelo menos três projetos de seu interesse no GitHub.

| Projeto | Repositório | Interesse no projeto |
| --- | --- | --- |
| FastAPI | [fastapi/fastapi](https://github.com/fastapi/fastapi) | Desenvolvimento de APIs em Python, validação de dados e estudo de aplicações backend. |
| Spring Boot | [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) | Desenvolvimento backend em Java e organização de aplicações com o ecossistema Spring. |
| Flask | [pallets/flask](https://github.com/pallets/flask) | Estudo de um framework web Python, seus testes, documentação e histórico de versões. |

### C. Tags — questões 1 e 2, slide 103

#### 1. Como os três projetos utilizam tags e qual é o esquema de versionamento?

| Projeto | Tags verificadas | Uso e esquema observado |
| --- | --- | --- |
| Flask | `1.1.0`, `1.1.1`, `1.1.2`, `1.1.3`, `1.1.4` | Marcam versões publicadas, em formato numérico de três componentes, sem prefixo `v` nesses exemplos. A aparência semelhante a SemVer não garante sua adoção estrita. |
| FastAPI | `0.115.0` | Marca um commit de lançamento. A documentação declara o uso das convenções SemVer na série `0.x.y`, em que incrementos MINOR podem trazer mudanças incompatíveis e PATCH se destina a correções compatíveis. |
| Spring Boot | `v3.3.0` | Marca um commit de lançamento e usa o prefixo `v` na tag. A política utiliza `major.minor.patch`, com qualificadores quando necessários, mas a equipe explica que não adota SemVer estrito. |

Na cópia do Flask, `1.1.0`, `1.1.1` e `1.1.2` são tags **leves**, enquanto `1.1.3` e `1.1.4` são **anotadas**.

#### 2. Pesquise outros projetos: nomes das tags, commits, informações e intervalos.

Foram examinadas tags do **CPython** e do **Node.js**, além dos três projetos anteriores. As datas abaixo são as datas de criação dos objetos de tag, em UTC, e os identificadores correspondem aos commits apontados, não aos hashes dos objetos de tag.

| Projeto | Tag | Data da tag | Commit marcado | Assunto do commit |
| --- | --- | --- | --- | --- |
| CPython | `v3.13.0` | 07/10/2024 | [`60403a5409ff`](https://github.com/python/cpython/commit/60403a5409ff2c3f3b07dd2ca91a7a3e096839c7) | `Python 3.13.0` |
| CPython | `v3.13.1` | 03/12/2024 | [`067145177975`](https://github.com/python/cpython/commit/067145177975eadd61a0c907d0d177f7b6a5a3de) | `Python 3.13.1` |
| Node.js | `v20.0.0` | 18/04/2023 | [`e7618fb5a5fc`](https://github.com/nodejs/node/commit/e7618fb5a5fc25d76b6474e2a6607f04fd6f10e0) | `2023-04-18, Version 20.0.0 (Current)` |
| Node.js | `v20.1.0` | 03/05/2023 | [`68ef4a687d5a`](https://github.com/nodejs/node/commit/68ef4a687d5a1802b9f585d7f464c44ce6caa766) | `2023-05-03, Version 20.1.0 (Current)` |

## Parte 2 — Exercícios práticos

Os blocos seguem uma única execução, em ordem. `flask` é o repositório clonado e `hellogit` é o repositório criado para a atividade; ambos ficam em `aula-2.1`. Os símbolos `$` e `>` são prompts, não fazem parte dos comandos. Um comando sem texto de retorno terminou sem imprimir mensagens.

### D. Repositórios e primeiros passos — questões 2 a 5, slide 63

#### 2. Escolha uma pasta e clone um dos projetos, observando o que foi gerado.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop
$ mkdir aula-2.1

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop
$ cd aula-2.1

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1
$ git clone https://github.com/pallets/flask.git
Cloning into 'flask'...

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1
$ cd flask

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ ls -1
CHANGES.rst
LICENSE.txt
README.md
docs
examples
pyproject.toml
src
tests
uv.lock

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ git rev-parse --is-inside-work-tree
true

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ git remote -v
origin	https://github.com/pallets/flask.git (fetch)
origin	https://github.com/pallets/flask.git (push)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

#### 3. Crie a pasta hellogit, inicialize um repositório e verifique o que foi criado.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ cd ..

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1
$ mkdir hellogit

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1
$ cd hellogit

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit
$ git init -b main
Initialized empty Git repository in /c/Users/Guilherme/OneDrive/Desktop/aula-2.1/hellogit/.git/

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git config user.name "Guilherme Rodrigues Martins"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git config user.email "guilherme@example.com"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git config core.autocrlf false

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git config core.abbrev 7

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ ls -a
.
..
.git

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

#### 4. Crie um arquivo Hello.java em branco e registre-o no repositório.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ touch Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	Hello.java

nothing added to commit but untracked files present (use "git add" to track)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git add Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git commit -m "Cria arquivo Hello.java vazio"
[main (root-commit) 376f83c] Cria arquivo Hello.java vazio
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git log --oneline
376f83c Cria arquivo Hello.java vazio
```

#### 5. Complete o código para gerar Hello World e registre as alterações.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ cat > Hello.java <<'EOF'
> public class Hello {
>     public static void main(String[] args) {
>         System.out.println("Hello World");
>     }
> }
> EOF

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git diff
diff --git a/Hello.java b/Hello.java
index e69de29..fb3be33 100644
--- a/Hello.java
+++ b/Hello.java
@@ -0,0 +1,5 @@
+public class Hello {
+    public static void main(String[] args) {
+        System.out.println("Hello World");
+    }
+}

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ java Hello.java
Hello World

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git add Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git commit -m "Implementa Hello World em Java"
[main a9b591e] Implementa Hello World em Java
 1 file changed, 5 insertions(+)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main
nothing to commit, working tree clean
```

### E. Estados e diferenças — slide 78


#### 1. Altere o programa para gerar dez saídas Hello Git!.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ cat > Hello.java <<'EOF'
> public class Hello {
>     public static void main(String[] args) {
>         for (int i = 0; i < 10; i++) {
>             System.out.println("Hello Git!");
>         }
>     }
> }
> EOF

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ java Hello.java
Hello Git!
Hello Git!
Hello Git!
Hello Git!
Hello Git!
Hello Git!
Hello Git!
Hello Git!
Hello Git!
Hello Git!
```

#### 2. Observe o status e as diferenças e registre a versão atualizada.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   Hello.java

no changes added to commit (use "git add" and/or "git commit -a")

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git diff
diff --git a/Hello.java b/Hello.java
index fb3be33..656eb77 100644
--- a/Hello.java
+++ b/Hello.java
@@ -1,5 +1,7 @@
 public class Hello {
     public static void main(String[] args) {
-        System.out.println("Hello World");
+        for (int i = 0; i < 10; i++) {
+            System.out.println("Hello Git!");
+        }
     }
 }

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git add Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git diff --cached
diff --git a/Hello.java b/Hello.java
index fb3be33..656eb77 100644
--- a/Hello.java
+++ b/Hello.java
@@ -1,5 +1,7 @@
 public class Hello {
     public static void main(String[] args) {
-        System.out.println("Hello World");
+        for (int i = 0; i < 10; i++) {
+            System.out.println("Hello Git!");
+        }
     }
 }

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git commit -m "Exibe Hello Git dez vezes"
[main 430b659] Exibe Hello Git dez vezes
 1 file changed, 3 insertions(+), 1 deletion(-)
```

**Interpretação:** antes de `git add`, `git diff` mostra a diferença entre a área de trabalho e o stage. Após `git add`, `git diff --cached` mostra o que está preparado em relação ao último commit. `git commit` registra esse conteúdo no histórico.

#### 3. Observe a diferença entre versões e repita com novas modificações.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git diff HEAD~1 HEAD -- Hello.java
diff --git a/Hello.java b/Hello.java
index fb3be33..656eb77 100644
--- a/Hello.java
+++ b/Hello.java
@@ -1,5 +1,7 @@
 public class Hello {
     public static void main(String[] args) {
-        System.out.println("Hello World");
+        for (int i = 0; i < 10; i++) {
+            System.out.println("Hello Git!");
+        }
     }
 }

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ cat > Hello.java <<'EOF'
> public class Hello {
>     public static void main(String[] args) {
>         for (int i = 1; i <= 10; i++) {
>             System.out.println(i + ": Hello Git!");
>         }
>     }
> }
> EOF

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status --short
 M Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git diff
diff --git a/Hello.java b/Hello.java
index 656eb77..fd4188d 100644
--- a/Hello.java
+++ b/Hello.java
@@ -1,7 +1,7 @@
 public class Hello {
     public static void main(String[] args) {
-        for (int i = 0; i < 10; i++) {
-            System.out.println("Hello Git!");
+        for (int i = 1; i <= 10; i++) {
+            System.out.println(i + ": Hello Git!");
         }
     }
 }

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ java Hello.java
1: Hello Git!
2: Hello Git!
3: Hello Git!
4: Hello Git!
5: Hello Git!
6: Hello Git!
7: Hello Git!
8: Hello Git!
9: Hello Git!
10: Hello Git!

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git add Hello.java

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git commit -m "Numera as dez mensagens Hello Git"
[main a03a54a] Numera as dez mensagens Hello Git
 1 file changed, 2 insertions(+), 2 deletions(-)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git diff HEAD~1 HEAD -- Hello.java
diff --git a/Hello.java b/Hello.java
index 656eb77..fd4188d 100644
--- a/Hello.java
+++ b/Hello.java
@@ -1,7 +1,7 @@
 public class Hello {
     public static void main(String[] args) {
-        for (int i = 0; i < 10; i++) {
-            System.out.println("Hello Git!");
+        for (int i = 1; i <= 10; i++) {
+            System.out.println(i + ": Hello Git!");
         }
     }
 }
```

#### 4. Crie hello.txt com orientações sobre Git e adicione ao repositório.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ cat > hello.txt <<'EOF'
> Orientacoes sobre Git
> Use git status para consultar o estado dos arquivos.
> Use git add para preparar as alteracoes.
> Use git commit para registrar uma versao.
> Use git log para consultar o historico.
> EOF

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status --short
?? hello.txt

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git add hello.txt

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git commit -m "Adiciona orientacoes sobre Git"
[main a4952b2] Adiciona orientacoes sobre Git
 1 file changed, 5 insertions(+)
 create mode 100644 hello.txt
```

#### 5. Renomeie o arquivo para hello.md.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git mv hello.txt hello.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	renamed:    hello.txt -> hello.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git diff --cached --summary
 rename hello.txt => hello.md (100%)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git commit -m "Renomeia orientacoes para Markdown"
[main e7a7177] Renomeia orientacoes para Markdown
 1 file changed, 0 insertions(+), 0 deletions(-)
 rename hello.txt => hello.md (100%)
```

#### 6. Remova o arquivo do repositório.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git rm hello.md
rm 'hello.md'

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	deleted:    hello.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git commit -m "Remove arquivo de orientacoes"
[main 242c8cd] Remove arquivo de orientacoes
 1 file changed, 5 deletions(-)
 delete mode 100644 hello.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main
nothing to commit, working tree clean

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git log --oneline
242c8cd Remove arquivo de orientacoes
e7a7177 Renomeia orientacoes para Markdown
a4952b2 Adiciona orientacoes sobre Git
a03a54a Numera as dez mensagens Hello Git
430b659 Exibe Hello Git dez vezes
a9b591e Implementa Hello World em Java
376f83c Cria arquivo Hello.java vazio
```


### F. Tags — questões 4 a 6, slide 104

#### 4. Filtre tags e liste os commits associados à série 1.1.*.


```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ cd ../flask

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ git tag --list '1.1.*' --sort=version:refname
1.1.0
1.1.1
1.1.2
1.1.3
1.1.4
1.1.x

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ git tag --list '1.1.[0-9]*' --sort=version:refname
1.1.0
1.1.1
1.1.2
1.1.3
1.1.4

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ for tag in $(git tag --list '1.1.[0-9]*' --sort=version:refname); do
>     printf '%s -> ' "$tag"
>     git log -1 --format='%h | %ad | %s' --date=short "$tag^{commit}"
> done
1.1.0 -> 1b4ace9b | 2019-07-04 | release version 1.1.0
1.1.1 -> ffc68840 | 2019-07-08 | release version 1.1.1
1.1.2 -> 93dd1709 | 2020-04-03 | release version 1.1.2
1.1.3 -> c04b0de5 | 2021-05-13 | Merge pull request #4048 from pallets/release-1.1.3
1.1.4 -> 1ca199f9 | 2021-05-13 | Merge pull request #4051 from pallets/release-1.1.4

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ git log --oneline --no-decorate 1.1.3..1.1.4
1ca199f9 Merge pull request #4051 from pallets/release-1.1.4
64a5d7a0 release version 1.1.4
5f8d3ea2 Merge pull request #4049 from brettlangdon/fix.os.fspath
3ace642e Use compat fspath instead of os.fspath When 7ba35c4 was cherry-picked it introduced the usage of os.fspath which is not supported on Python <3.6

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ git for-each-ref --sort=version:refname --format='%(refname:short) | %(objecttype) | %(creatordate:short) | %(subject)' 'refs/tags/1.1.*'
1.1.0 | commit | 2019-07-04 | release version 1.1.0
1.1.1 | commit | 2019-07-08 | release version 1.1.1
1.1.2 | commit | 2020-04-03 | release version 1.1.2
1.1.3 | tag | 2021-05-13 | compatibility release to prevent unexpected dependency updates
1.1.4 | tag | 2021-05-13 | compatibility release
1.1.x | tag | 2024-10-24 | last 1.1.x maintenance
```


Na última consulta, o tipo `commit` indica uma tag leve; o tipo `tag` indica um objeto de tag anotada. Para tags leves, `creatordate` representa a data do commit, pois não existe data própria da tag; para anotadas, representa a data do objeto de tag. A tag `1.1.x`, criada posteriormente, aponta para o mesmo commit de `1.1.4`.

#### 5. Crie tags no commit mais recente e em commits anteriores.


```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/flask (main)
$ cd ../hellogit

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git log --oneline
242c8cd Remove arquivo de orientacoes
e7a7177 Renomeia orientacoes para Markdown
a4952b2 Adiciona orientacoes sobre Git
a03a54a Numera as dez mensagens Hello Git
430b659 Exibe Hello Git dez vezes
a9b591e Implementa Hello World em Java
376f83c Cria arquivo Hello.java vazio

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git tag v0.1.0 HEAD~6

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git tag -a v1.0.0 HEAD~5 -m "Primeira versao: Hello World"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git tag -a v1.1.0 HEAD~4 -m "Nova funcionalidade: dez mensagens Hello Git"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git tag -a v1.2.0 HEAD~3 -m "Nova funcionalidade: numeracao das mensagens"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git tag atividade-concluida

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git log --oneline --decorate
242c8cd (HEAD -> main, tag: atividade-concluida) Remove arquivo de orientacoes
e7a7177 Renomeia orientacoes para Markdown
a4952b2 Adiciona orientacoes sobre Git
a03a54a (tag: v1.2.0) Numera as dez mensagens Hello Git
430b659 (tag: v1.1.0) Exibe Hello Git dez vezes
a9b591e (tag: v1.0.0) Implementa Hello World em Java
376f83c (tag: v0.1.0) Cria arquivo Hello.java vazio
```

**Resultado:** `v0.1.0` marca o arquivo vazio; `v1.0.0`, o Hello World; `v1.1.0`, as dez mensagens; `v1.2.0`, as mensagens numeradas; e `atividade-concluida`, o commit mais recente. Criar uma tag não modifica arquivos nem cria um novo commit.

#### 6. Teste tags anotadas e leves e observe as diferenças.


```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git tag -a atividade-anotada -m "Conclusao das atividades de arquivos e historico"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git cat-file -t atividade-concluida
commit

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git cat-file -t atividade-anotada
tag

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git show --no-patch atividade-concluida
commit 242c8cd52a0abb4b5649ed18ce8510882247bda3
Author: Guilherme Rodrigues Martins <guilherme@example.com>
Date:   Sat Nov 14 18:09:41 2026 -0300

    Remove arquivo de orientacoes

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git show --no-patch atividade-anotada
tag atividade-anotada
Tagger: Guilherme Rodrigues Martins <guilherme@example.com>
Date:   Sat Nov 14 18:09:41 2026 -0300

Conclusao das atividades de arquivos e historico

commit 242c8cd52a0abb4b5649ed18ce8510882247bda3
Author: Guilherme Rodrigues Martins <guilherme@example.com>
Date:   Sat Nov 14 18:09:41 2026 -0300

    Remove arquivo de orientacoes

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git rev-parse atividade-concluida 'atividade-anotada^{}'
242c8cd52a0abb4b5649ed18ce8510882247bda3
242c8cd52a0abb4b5649ed18ce8510882247bda3

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git tag --list --sort=refname
atividade-anotada
atividade-concluida
v0.1.0
v1.0.0
v1.1.0
v1.2.0

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-2.1/hellogit (main)
$ git status
On branch main
nothing to commit, working tree clean
```

