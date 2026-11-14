# Aula 4.1 — Controle de Versões — Parte 3


## Exercícios práticos

Repositório criado foi deletado logo depois da conclusão da atividade.

## Parte 1 — Criar e configurar o remoto — slide 13


### 2. Clone o repositório localmente.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop
$ mkdir aula-4.1

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop
$ cd aula-4.1

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1
$ git clone https://github.com/GuilhermeMartinsRO/meu_remoto
Cloning into 'meu_remoto'...
warning: You appear to have cloned an empty repository.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1
$ cd meu_remoto

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git config core.autocrlf false

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git config core.abbrev 7
```

### 3. Liste o estado do repositório criado.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git remote -v
origin	https://github.com/GuilhermeMartinsRO/meu_remoto (fetch)
origin	https://github.com/GuilhermeMartinsRO/meu_remoto (push)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git branch -avv

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git ls-remote origin
```

### 5. Verifique pela linha de comando as alterações feitas no repositório.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git ls-remote origin refs/heads/main
9838e3d51d69e5502593f80f337c2298900116ff	refs/heads/main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git fetch --quiet origin

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git branch -avv
  remotes/origin/HEAD -> origin/main
  remotes/origin/main 9838e3d Create readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git log --oneline --decorate origin/main
9838e3d (origin/main, origin/HEAD) Create readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git show origin/main:readme.md
Como utilizar este repositório:

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git ls-files
```

**Resultado:** o commit recebido aparece em `origin/main`, e `git show origin/main:readme.md` exibe seu conteúdo. A referência simbólica `origin/HEAD` aponta para `origin/main`.


### 6. Altere o nome da referência ao repositório para r1.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git remote rename origin r1

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git remote -v
r1	https://github.com/GuilhermeMartinsRO/meu_remoto (fetch)
r1	https://github.com/GuilhermeMartinsRO/meu_remoto (push)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git branch -r
  r1/HEAD -> r1/main
  r1/main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git config --get branch.main.remote
r1
```

**Resultado:** o remoto configurado passou de `origin` para `r1`. Suas referências de acompanhamento passaram a usar `r1/`, e a configuração da branch local passou a apontar para o remoto `r1`. O comando não renomeou o repositório no servidor, a pasta local nem a branch `main`; mudou o nome usado localmente para identificar esse remoto.

## Parte 2 — Atualização e comparação — slide 21

### 1. Observe o estado das referências nos repositórios local e remoto.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git branch -avv
  remotes/r1/HEAD -> r1/main
  remotes/r1/main 9838e3d Create readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git show-ref
9838e3d51d69e5502593f80f337c2298900116ff refs/remotes/r1/HEAD
9838e3d51d69e5502593f80f337c2298900116ff refs/remotes/r1/main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git ls-remote r1 refs/heads/main
9838e3d51d69e5502593f80f337c2298900116ff	refs/heads/main
```

### 2. Atualize o repositório local com as mudanças do remoto.

Foi executado `git pull --ff-only r1 main`. Nesse caso, o comando recebe a versão remota e faz a branch local passar a apontar para o primeiro commit, preenchendo a área de trabalho. `--ff-only` evita a criação de um merge caso a atualização não possa ser feita por avanço direto.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git pull --ff-only r1 main
From https://github.com/GuilhermeMartinsRO/meu_remoto
 * branch            main       -> FETCH_HEAD

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status
On branch main
Your branch is up to date with 'r1/main'.

nothing to commit, working tree clean

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git branch -avv
* main            9838e3d [r1/main] Create readme.md
  remotes/r1/HEAD -> r1/main
  remotes/r1/main 9838e3d Create readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ cat readme.md
Como utilizar este repositório:

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git rev-parse main r1/main
9838e3d51d69e5502593f80f337c2298900116ff
9838e3d51d69e5502593f80f337c2298900116ff
```

**Resultado:** `readme.md` passou a existir na área de trabalho. A branch `main` ficou atualizada em relação a `r1/main`, e `git rev-parse` retornou o mesmo hash para as duas referências. Não foi necessário criar um commit de merge.

### 3. Edite readme.md, acrescentando ao final 1. Leia o Livro Pro Git para revisar os comandos.


```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ printf '%s\n' '1. Leia o Livro Pro Git para revisar os comandos' >> readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ cat readme.md
Como utilizar este repositório:
1. Leia o Livro Pro Git para revisar os comandos

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status
On branch main
Your branch is up to date with 'r1/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   readme.md

no changes added to commit (use "git add" and/or "git commit -a")

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git diff -- readme.md
diff --git a/readme.md b/readme.md
index 942db58..7a9d2ca 100644
--- a/readme.md
+++ b/readme.md
@@ -1 +1,2 @@
 Como utilizar este repositório:
+1. Leia o Livro Pro Git para revisar os comandos
```

**Resultado:** o README passou a conter duas linhas. `git status` identifica uma modificação ainda não preparada para commit, e `git diff` mostra a orientação acrescentada. Nesse momento, o conteúdo editado ainda está apenas na área de trabalho; o histórico local e o remoto continuam no primeiro commit.

### 4. Faça o commit localmente.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git add readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git diff --cached -- readme.md
diff --git a/readme.md b/readme.md
index 942db58..7a9d2ca 100644
--- a/readme.md
+++ b/readme.md
@@ -1 +1,2 @@
 Como utilizar este repositório:
+1. Leia o Livro Pro Git para revisar os comandos

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git commit -m "Adiciona orientacao para revisar o Livro Pro Git"
[main 216b9da] Adiciona orientacao para revisar o Livro Pro Git
 1 file changed, 1 insertion(+)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status
On branch main
Your branch is ahead of 'r1/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```


### 5. Observe novamente as diferenças entre os repositórios local e remoto.


```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git fetch r1

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status -sb
## main...r1/main [ahead 1]

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git branch -avv
* main            216b9da [r1/main: ahead 1] Adiciona orientacao para revisar o Livro Pro Git
  remotes/r1/HEAD -> r1/main
  remotes/r1/main 9838e3d Create readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git ls-remote r1 refs/heads/main
9838e3d51d69e5502593f80f337c2298900116ff	refs/heads/main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git rev-parse main r1/main
216b9daa858a559d8d7fe6f4526630f3797391fe
9838e3d51d69e5502593f80f337c2298900116ff

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git show r1/main:readme.md
Como utilizar este repositório:

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ cat readme.md
Como utilizar este repositório:
1. Leia o Livro Pro Git para revisar os comandos
```

### 6. Visualize as divergências entre os ramos usando os comandos das aulas anteriores.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git log --oneline --graph --all --decorate
* 216b9da (HEAD -> main) Adiciona orientacao para revisar o Livro Pro Git
* 9838e3d (r1/main, r1/HEAD) Create readme.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git log --oneline r1/main..main
216b9da Adiciona orientacao para revisar o Livro Pro Git

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git log --oneline main..r1/main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git diff r1/main main -- readme.md
diff --git a/readme.md b/readme.md
index 942db58..7a9d2ca 100644
--- a/readme.md
+++ b/readme.md
@@ -1 +1,2 @@
 Como utilizar este repositório:
+1. Leia o Livro Pro Git para revisar os comandos

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git rev-list --left-right --count r1/main...main
0	1

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/aula-4.1/meu_remoto (main)
$ git status
On branch main
Your branch is ahead of 'r1/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

| Comando | O que foi observado |
| --- | --- |
| `git log --oneline --graph --all --decorate` | Dois commits em sequência: `main` no mais recente e `r1/main` no anterior. |
| `git log --oneline r1/main..main` | Um commit alcançável por `main` que ainda não está no histórico de `r1/main`. |
| `git log --oneline main..r1/main` | Nenhum commit exclusivo do lado remoto. |
| `git diff r1/main main -- readme.md` | A orientação sobre o Livro Pro Git existe somente na versão local. |
| `git rev-list --left-right --count r1/main...main` | `0 1`: zero commits exclusivos de `r1/main` e um exclusivo de `main`. |
