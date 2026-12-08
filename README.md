# Get-it: servidor web em Python puro

Aplicação de anotações construída **sem framework web**: o servidor HTTP é implementado diretamente sobre sockets, com roteamento, leitura de requisições e montagem de respostas próprios.

Projeto 1A de Tecnologias Web (Insper, 2026/2). Autor: André Vasconcellos.

## Funcionalidades

- Criar, listar, editar e excluir anotações (com tela de confirmação)
- Favoritar anotações, que aparecem primeiro na lista
- Validação de campos obrigatórios e página 404

## Tecnologias

Python (`socket`, `sqlite3`, `dataclasses`), SQLite, HTML, CSS e JavaScript.

## Conceitos aplicados

Protocolo HTTP (métodos, códigos de status e redirecionamento 303), persistência com SQL e separação entre servidor, views, banco de dados e templates.

## Como executar

```bash
python servidor.py
```

Acesse http://localhost:8080.

## Testes

```bash
python -m unittest test_utils
```

A evolução deste projeto em Django está no [Projeto 1B](https://github.com/decov12/tecweb-2026-2-projeto1B).
