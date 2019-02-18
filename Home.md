Bem vindo a Wiki do projeto **pep2-reservas**!

Aqui vou deixar algumas informações úteis a respeito do projeto, do fluxo de trabalho e do git.

# Dicas / tutoriais

### Adicionando um alias ao git
https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases

### Mostrando o branch no projeto do git atual
Busca no google:
`git branch on terminal`

### Fluxo de trabalho
A seguir, o fluxo de trabalho que vocês devem seguir neste e em seus projetos:
```git
git status
git checkout master
git fetch origin/master
git checkout -B working
-- trabalha
git add .
git commit -m "mensagem de commit"
git checkout master
git fetch origin
git rebase working
git push origin master
```