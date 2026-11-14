# Aula 3.1 — Controle de Versões — Parte 2

## Exercícios práticos

### 1. Crie um novo repositório de testes e simule um conflito entre o ramo principal e um ramo de desenvolvimento.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop
$ mkdir conflitos-git

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop
$ cd conflitos-git

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git
$ git init -b main
Initialized empty Git repository in /c/Users/Guilherme/OneDrive/Desktop/conflitos-git/.git/

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git config user.name "Guilherme Rodrigues Martins"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git config user.email "guilherme@example.com"

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git config core.autocrlf false

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git config core.abbrev 7

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git config merge.conflictStyle merge

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git branch -v
```

**Resultado:** o repositório foi inicializado em `main`, ainda sem commits. Nesse momento, `git branch -v` não lista branches porque a referência de `main` ainda não aponta para um commit; `git status` já informa o nome da branch inicial.

### 2. Crie um README.md no ramo principal com uma primeira versão de orientações iniciais e registre-o.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ cat > README.md <<'EOF'
> # Projeto de Testes
> 
> ## Orientacoes iniciais
> Leia este README antes de iniciar.
> Novas orientacoes: pendentes.
> EOF

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

nothing added to commit but untracked files present (use "git add" to track)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git branch -v

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git add README.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git status --short
A  README.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git commit -m "Adiciona README com orientacoes iniciais"
[main (root-commit) 132455e] Adiciona README com orientacoes iniciais
 1 file changed, 5 insertions(+)
 create mode 100644 README.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git status
On branch main
nothing to commit, working tree clean

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git branch -v
* main 132455e Adiciona README com orientacoes iniciais
```

### 3. Gere o ramo dev e complemente as orientações iniciais no README.md.

Foi criada a branch `dev` a partir do primeiro commit. Nela, a linha reservada foi substituída por duas orientações: criar uma branch para cada tarefa e executar os testes antes do commit.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git switch -c dev
Switched to a new branch 'dev'

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ cat > README.md <<'EOF'
> # Projeto de Testes
> 
> ## Orientacoes iniciais
> Leia este README antes de iniciar.
> Novas orientacoes: crie uma branch para cada tarefa e execute os testes antes do commit.
> EOF

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git status
On branch dev
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git branch -v
* dev  132455e Adiciona README com orientacoes iniciais
  main 132455e Adiciona README com orientacoes iniciais

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git diff -- README.md
diff --git a/README.md b/README.md
index ca9fd54..79a5b4a 100644
--- a/README.md
+++ b/README.md
@@ -2,4 +2,4 @@

 ## Orientacoes iniciais
 Leia este README antes de iniciar.
-Novas orientacoes: pendentes.
+Novas orientacoes: crie uma branch para cada tarefa e execute os testes antes do commit.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git add README.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git commit -m "Complementa orientacoes no ramo dev"
[dev b62e541] Complementa orientacoes no ramo dev
 1 file changed, 1 insertion(+), 1 deletion(-)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git status
On branch dev
nothing to commit, working tree clean

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git branch -v
* dev  b62e541 Complementa orientacoes no ramo dev
  main 132455e Adiciona README com orientacoes iniciais
```

### 4. Retorne ao ramo principal e altere o README.md para indicar onde inserir as orientações.


```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (dev)
$ git switch main
Switched to branch 'main'

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ cat README.md
# Projeto de Testes

## Orientacoes iniciais
Leia este README antes de iniciar.
Novas orientacoes: pendentes.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ cat > README.md <<'EOF'
> # Projeto de Testes
> 
> ## Orientacoes iniciais
> Leia este README antes de iniciar.
> Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.
> 
> ## Fluxo de trabalho
> Aguardando orientacoes da equipe.
> EOF

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git branch -v
  dev  b62e541 Complementa orientacoes no ramo dev
* main 132455e Adiciona README com orientacoes iniciais

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git diff -- README.md
diff --git a/README.md b/README.md
index ca9fd54..b79e757 100644
--- a/README.md
+++ b/README.md
@@ -2,4 +2,7 @@

 ## Orientacoes iniciais
 Leia este README antes de iniciar.
-Novas orientacoes: pendentes.
+Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.
+
+## Fluxo de trabalho
+Aguardando orientacoes da equipe.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git add README.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git commit -m "Define local das novas orientacoes no README"
[main 8680cad] Define local das novas orientacoes no README
 1 file changed, 4 insertions(+), 1 deletion(-)

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git status
On branch main
nothing to commit, working tree clean

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git branch -v
  dev  b62e541 Complementa orientacoes no ramo dev
* main 8680cad Define local das novas orientacoes no README

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git log --oneline --all --decorate
b62e541 (dev) Complementa orientacoes no ramo dev
8680cad (HEAD -> main) Define local das novas orientacoes no README
132455e Adiciona README com orientacoes iniciais
```

### 5. Tente fazer o merge de dev no ramo principal.

O comando foi executado estando em `main`. Dessa forma, `git merge dev` tenta incorporar o histórico de `dev` em `main`.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git merge dev
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git status
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git branch -v
  dev  b62e541 Complementa orientacoes no ramo dev
* main 8680cad Define local das novas orientacoes no README

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git status --short
UU README.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ cat README.md
# Projeto de Testes

## Orientacoes iniciais
Leia este README antes de iniciar.
<<<<<<< HEAD
Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.

## Fluxo de trabalho
Aguardando orientacoes da equipe.
=======
Novas orientacoes: crie uma branch para cada tarefa e execute os testes antes do commit.
>>>>>>> dev

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git diff -- README.md
diff --cc README.md
index b79e757,79a5b4a..0000000
--- a/README.md
+++ b/README.md
@@@ -2,7 -2,4 +2,11 @@@

  ## Orientacoes iniciais
  Leia este README antes de iniciar.
++<<<<<<< HEAD
 +Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.
 +
 +## Fluxo de trabalho
 +Aguardando orientacoes da equipe.
++=======
+ Novas orientacoes: crie uma branch para cada tarefa e execute os testes antes do commit.
++>>>>>>> dev
```

### 6. Em cada passo, observe o repositório, seus ramos e o estado dos arquivos.

| Momento | Ramo atual | Estado do README e do repositório |
| --- | --- | --- |
| Inicialização | `main` | Repositório sem commits. |
| Criação do README | `main` | Arquivo não rastreado; após `git add`, preparado no stage. |
| Primeiro commit | `main` | README versionado e área de trabalho limpa. |
| Complementação em dev | `dev` | README modificado; depois do commit, limpo. Apenas `dev` avança. |
| Definição da seção em main | `main` | README modificado; depois do commit, limpo. Apenas `main` avança. |
| Tentativa de merge | `main`, em merge | README com conflito de conteúdo, estado `UU` e marcadores no arquivo. |
| Resolução com a ferramenta, na questão 7 | `main`, em merge | Conflito resolvido e resultado preparado; falta concluir o merge com commit. |
| Commit final, na questão 7 | `main` | Merge concluído, dois pais no commit e área de trabalho limpa. |

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git show :1:README.md
# Projeto de Testes

## Orientacoes iniciais
Leia este README antes de iniciar.
Novas orientacoes: pendentes.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git show :2:README.md
# Projeto de Testes

## Orientacoes iniciais
Leia este README antes de iniciar.
Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.

## Fluxo de trabalho
Aguardando orientacoes da equipe.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git show :3:README.md
# Projeto de Testes

## Orientacoes iniciais
Leia este README antes de iniciar.
Novas orientacoes: crie uma branch para cada tarefa e execute os testes antes do commit.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git ls-files -u
100644 ca9fd540023b652eca548e010cf40eddb76f597d 1	README.md
100644 b79e757cf93593be5ea53f165cd3783fdb3f0a14 2	README.md
100644 79a5b4a51ee7fdafd388e9a20c991743298b18e2 3	README.md
```

### 7. Resolva o conflito utilizando uma ferramenta auxiliar.

#### Configuração da ferramenta

Foi usado o **GNU sdiff**, integrado ao **git mergetool**, com o editor **Ex** para editar o trecho combinado. 

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git config merge.tool sdiff

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git config mergetool.sdiff.cmd 'sdiff --width=100 --output="$MERGED" "$LOCAL" "$REMOTE"'

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git config mergetool.sdiff.trustExitCode false

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git config mergetool.keepBackup false

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git config --get mergetool.sdiff.cmd
sdiff --width=100 --output="$MERGED" "$LOCAL" "$REMOTE"
```

#### Resolução interativa

O comando abaixo abriu o `sdiff`. No prompt `%`, foi digitado **`e`** para editar uma nova versão do trecho divergente. `EDITOR=ex` selecionou o editor Ex para essa operação. No editor, foram executadas estas ações:

1. Digitar `a` e pressionar Enter para inserir o conteúdo.
2. Manter a indicação de localização criada em `main` e a seção `Fluxo de trabalho`.
3. Inserir nessa seção as duas orientações provenientes de `dev`, removendo o texto provisório `Aguardando orientacoes da equipe.`.
4. Digitar `.` em uma linha isolada para encerrar a inserção.
5. Digitar `wq` para salvar o trecho e sair do editor.

A transcrição da interação aparece abaixo. As colunas do `sdiff` usam largura limitada, por isso algumas linhas são abreviadas na visualização; o conteúdo completo é conferido com `cat README.md` logo depois. O arquivo `/tmp/sdiff...` é um arquivo temporário real do editor.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ EDITOR=ex git mergetool --tool=sdiff README.md
Merging:
README.md

Normal merge conflict for 'README.md':
  {local}: modified file
  {remote}: modified file
# Projeto de Testes				# Projeto de Testes

## Orientacoes iniciais				## Orientacoes iniciais
Leia este README antes de iniciar.		Leia este README antes de iniciar.
Novas orientacoes: devem ser inseridas abaixo |	Novas orientacoes: crie uma branch para cada
					      <
## Fluxo de trabalho			      <
Aguardando orientacoes da equipe.	      <
%e
"/tmp/sdiffAHoJxb"
"/tmp/sdiffAHoJxb" 0L, 0B
Entering Ex mode.  Type "visual" to go to Normal mode.

:a

Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.


## Fluxo de trabalho

1. Crie uma branch para cada tarefa.

2. Execute os testes antes do commit.

.

:wq

"/tmp/sdiffAHoJxb"
"/tmp/sdiffAHoJxb" 5L, 172B written
```

#### Conferência e conclusão do merge

Após salvar a resolução, o `git mergetool` preparou o arquivo no stage. Foram conferidos o conteúdo final, a ausência de entradas de conflito e o diff preparado antes de criar o commit de merge.

```text
Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ cat README.md
# Projeto de Testes

## Orientacoes iniciais
Leia este README antes de iniciar.
Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.

## Fluxo de trabalho
1. Crie uma branch para cada tarefa.
2. Execute os testes antes do commit.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git status
On branch main
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   README.md

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git branch -v
  dev  b62e541 Complementa orientacoes no ramo dev
* main 8680cad Define local das novas orientacoes no README

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git diff --cached -- README.md
diff --git a/README.md b/README.md
index b79e757..9f5c970 100644
--- a/README.md
+++ b/README.md
@@ -5,4 +5,5 @@ Leia este README antes de iniciar.
 Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.

 ## Fluxo de trabalho
-Aguardando orientacoes da equipe.
+1. Crie uma branch para cada tarefa.
+2. Execute os testes antes do commit.

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git ls-files -u

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git diff --check

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git diff --cached --check

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main|MERGING)
$ git commit -m "Resolve conflito e integra orientacoes de dev em main"
[main 0ca5468] Resolve conflito e integra orientacoes de dev em main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git status
On branch main
nothing to commit, working tree clean

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git branch -v
  dev  b62e541 Complementa orientacoes no ramo dev
* main 0ca5468 Resolve conflito e integra orientacoes de dev em main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git log --oneline --graph --all --decorate
*   0ca5468 (HEAD -> main) Resolve conflito e integra orientacoes de dev em main
|\
| * b62e541 (dev) Complementa orientacoes no ramo dev
* | 8680cad Define local das novas orientacoes no README
|/
* 132455e Adiciona README com orientacoes iniciais

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git log -1 --format='Commit: %h%nPais: %p%nMensagem: %s'
Commit: 0ca5468
Pais: 8680cad b62e541
Mensagem: Resolve conflito e integra orientacoes de dev em main

Guilherme@DESKTOP-D832B9N UCRT64 ~/OneDrive/Desktop/conflitos-git (main)
$ git diff dev main -- README.md
diff --git a/README.md b/README.md
index 79a5b4a..9f5c970 100644
--- a/README.md
+++ b/README.md
@@ -2,4 +2,8 @@

 ## Orientacoes iniciais
 Leia este README antes de iniciar.
-Novas orientacoes: crie uma branch para cada tarefa e execute os testes antes do commit.
+Novas orientacoes: devem ser inseridas abaixo, na secao Fluxo de trabalho.
+
+## Fluxo de trabalho
+1. Crie uma branch para cada tarefa.
+2. Execute os testes antes do commit.
```

