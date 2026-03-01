# Guia para Subir Projetos no GitHub

Este repositório tem como objetivo servir como um guia permanente para envio de projetos ao GitHub, utilizando diferentes métodos.

## Sumário

- [Pré-requisitos](#pré-requisitos)
- [Método 1 — Enviar pelo site do GitHub](#método-1--enviar-pelo-site-do-github)
- [Método 2 — Enviar pelo terminal (Git)](#método-2--enviar-pelo-terminal-git)
- [Método 3 — Enviar pelo Visual Studio Code](#método-3--enviar-pelo-visual-studio-code)
- [Arquivo .gitignore](#arquivo-gitignore)
- [Atualizando o projeto](#atualizando-o-projeto)
- [Problemas comuns](#problemas-comuns)
- [Licença](#licença)
- [Autor](#autor)

## Pré-requisitos

- Conta no GitHub
- Git instalado  
  https://git-scm.com/downloads
- Projeto criado no computador
- Acesso à internet

## Método 1 — Enviar pelo site do GitHub

### Passo 1: Criar repositório

1. Acesse: https://github.com/jonnaspedro
2. Clique em **New repository**
3. Defina:
   - Repository name
   - Description (opcional)
   - Public ou Private
4. Clique em **Create repository**

### Passo 2: Enviar arquivos

1. Clique em **uploading an existing file**
2. Selecione ou arraste os arquivos do projeto
3. Clique em **Commit changes**

## Método 2 — Enviar pelo terminal (Git)

### Passo 1: Criar repositório no GitHub

1. Acesse: https://github.com/jonnaspedro
2. Clique em **New repository**
3. Crie o repositório
4. Copie a URL do repositório

Exemplo: https://github.com/jonnaspedro/nome-do-projeto.git

### Passo 2: Executar comandos no terminal

Abra o terminal na pasta do projeto e execute:

```bash
git init
git add .
git commit -m "Primeiro commit"
git branch -M main
git remote add origin https://github.com/jonnaspedro/nome-do-projeto.git
git push -u origin main
```
## Método 3 - Enviar pelo Visual Studio Code

- Abra o projeto no Visual Studio Code
- Clique no ícone Source Control
- Clique em Initialize Repository
- Clique em Publish to GitHub
- Escolha Public ou Private

## Arquivo .gitignore

Crie um arquivo chamado .gitignore para evitar subir arquivos desnecessários.

```bash
node_modules
.env
dist
build
```

## Atualizando o projeto

Sempre que houver alterações no projeto:

```bash
git add .
git commit -m "Descrição da alteração"
git push
```

## Problemas comuns

Erro: remote origin already exists

```bash
git remote remove origin
git remote add origin https://github.com/jonnaspedro/nome-do-projeto.git
```

Erro: branch main não existe

```bash
git branch -M main
git push -u origin main
```

## Licença

Este projeto está licenciado sob a licença MIT.
Sinta-se livre para usar, modificar e distribuir.

## Autor

- Jonnas Pedro
- GitHub: https://github.com/jonnaspedro
