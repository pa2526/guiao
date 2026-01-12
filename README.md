# Instalar e utilizar o git

## Passo 1: garantir que o commando `git` se encontra disponível

1. Abrir Terminal
2. Correr `git version`
3. Se estiver disponível, deverá ser apresentada uma mensagem tal como `git version 2.34.1`
4. Caso não esteja disponível, então deverá ser realizada a instalação, por exemplo, visitando o website https://gitforwindows.org/

## Passo 2: obter o repositório correspondente

Para efeitos de demonstração iremos assumir que o grupo é o 99: devem substituir o número pelo número correspondente (01 ou 02 ou 03 ...).

* 1. Abrir o terminal
* 2. Mudar de directoria/pasta até ao local onde pretendem descarregar o repositório (comando `cd` seguido da directoria/pasta correspondente)
* 3. Tipicamente, o comando `pwd` ou `dir` permite confirmar em que directoria/pasta se encontram
* 4. `git clone https://github.com/pa2526/grupo99.git` 
* 4a. Devem inserir o vosso utilizador e password (nota de utilização avançada: alternativamente podem gerar um par de chaves; inserir a pública aqui: https://github.com/settings/keys e fazer clone via ssh ao invés de https)

## Passo 3: confirmar a pasta obtida

* 1. Através do navegador de ficheiros "gráfico", visitar a pasta correspondente (que deverá ter o nome `grupo99`) 
* 2. Deverá conter um ficheiro README.md com algum conteúdo
* 3. Deverá também conter uma directoria/pasta com o nome `src` --- é nesta directoria que devem colocar o código (`src`)

## Passo 4: colocar os ficheiros na pasta correspondente

Considere o caso onde coloca o ficheiro `todo.py` na pasta `src` (nota: são esperados vários ficheiros, mas para efeitos demonstrativos apenas se considera este; nota 2: já existe um ficheiro README.md criado por mim).

Considere também o caso que edita (utilizando um editor de texto / pycharm) o ficheiro `README.md` e insere o conteúdo relativo ao relatório.

Ao executar no terminal o comando `git status` (na directoria correspondente), deverá observar o seguinte output:

```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	src/todo.py
```

O que o programa `git` indica é que existem modificações no ficheiro `README.md` (`modified:   README.md`) e um ficheiro novo que ainda não está a ser "seguido" (`src/todo.py`). 

## Passo 5: adicionar os ficheiros modificados (`modified`) e os ficheiros novos (`untracked`)

Para indicar que os ficheiros devem ser considerados para submissão, existe o comando `git add`. Por exemplo, ao correr `git add README.md` indica ao programa `git` que este ficheiro `README.md` deve ser considerado. Após este primeiro `git add`, o comando `git status` mostra o seguinte (nota, corra o comando `git status` para que visualize o output também):

```
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	src/todo.py
```

O estado de `README.md` alterou-se de `Changes not staged for commit:` para `Changes to be committed:` (o que significa que será considerado no próximo commit --- mais à frente, descreve-se o processo de realização de um `commit`).

Contudo, ainda falta informar o `git` que o ficheiro `src/todo.py` também deverá ser considerado: de igual forma, utiliza-se o comando `git add`. Por exemplo,  `git add src/todo.py`. Após este último comando, o comando `git status` devolve a seguinte informação:

```
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   README.md
	new file:   src/todo.py
```

Indica que ambos os ficheiros serão considerados no próximo `commit`, que o ficheiro `README.md` foi modificado e que `src/todo.py` é um novo ficheiro. Nota: deverá correr o comando `git add` para todos os ficheiros que pretenda adicionar ao repositório.

## Passo 6: realizar um `commit`

De forma breve, um `commit` corresponde a gravar o estado actual dos conteúdos do repositório (`grupo99` com o correspondente número substituído). Para cada commit deverá ser indicada uma mensagem descritiva das modificações correspondentes. Por exemplo, assuma que uma mensagem adequada para este contexto seria "Ficheiro README.md modificado; Adicionado ficheiro todo.py". 

O comando correspondente será o seguinte:

```
git commit -m "Ficheiro README.md modificado; Adicionado ficheiro todo.py"
```

Uma situação muito comum que ocorre quando se realiza o primeiro commit, é o seguinte:
```
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.
```

Esta mensagem do `git` indica que o nome de utilizador e correspondente email não é conhecido do programa `git`. 

Para corrigir, devemos então indicar qual o nome e email. Isto pode ser realizado através dos seguintes comandos:
```
git config user.name "Nome"
git config user.email "email@dominio.pt"
```

Naturalmente, deverá substituir "Nome" pelo nome que será visível no commit, e "email@dominio.pt" pelo email associado ao utilizador do GitHub correspondente. Após indicar ao `git` qual o nome e email, devemos tentar realizar o commit outra vez (repetindo o comando anterior):

```
git commit -m "Ficheiro README.md modificado; Adicionado ficheiro todo.py"
```

O output esperado será o seguinte:
```
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

Que indica que tudo correu como o esperado. De notar a seguinte parte da mensagem: `use "git push" to publish your local commits`. Esta mensagem realça o facto de que o commit (o estado do repositório) apenas se encontra gravado localmente e que deverá ser executado o comando `git push` para que as modificações sejam publicadas (visiveís no GitHub). Antes de realizarmos um `git push` vamos executar outro comando, o `git log`.

```
git log

commit 3fb7cb2685615b65b772eb2da0a3f30818e9f945 (HEAD -> main)
Author: _____ <____@___>
Date:   Mon Jan 12 17:04:07 2026 +0000

    Ficheiro README.md modificado; Adicionado ficheiro todo.py

commit 64f521f941bf082492f40dff191339bff277dfe0 (origin/main)
Author: _____ <____@___>
Date:   Mon Jan 12 15:13:27 2026 +0000

    template
```

O resultado de executar o comando `git log` indica-nos que existe 2 estados gravados: o commit com a hash começada por `3fb7` e o commit com a hash começada por `64f5` (nota avançada: pesquisar sobre o comando `git checkout` para entender como "navegar" entre estados).

Mas voltando ao ponto principal: realizar um push, executando o comando `git push`, para que as modificações sejam publicadas no GitHub.

```
git push 

Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 399 bytes | 399.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github.com:___/____.git
   64f521f..3fb7cb2  main -> main
```

O comando git devolve uma mensagem que indica o resumo da operação realizada. Devem então confirmar que as modificações realizadas foram efectivamente publicadas no GitHub, através da url respectiva.






