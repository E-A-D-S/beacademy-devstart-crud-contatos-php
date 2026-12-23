# CRUD de contatos em PHP

Agenda de contatos em PHP puro, com os dados gravados em um arquivo CSV. Foi o projeto de encerramento do módulo de introdução ao PHP.

![Listagem de contatos](docs/telas/listar.webp)

## O que faz

- Cadastra contatos com nome, e-mail e telefone.
- Lista os contatos em uma tabela.
- Edita e exclui cada registro.
- Faz o roteamento das páginas em um único `index.php` e tem página de erro 404.
- Tem uma tela de login (apenas o formulário, sem autenticação) e uma página de relatório.

| Cadastro | Edição |
|---|---|
| ![Mensagem de cadastro realizado](docs/telas/cadastrado.webp) | ![Edição de um contato](docs/telas/editar.webp) |

## O que pratiquei

Ler e escrever arquivos com `fopen`, `fwrite` e `file`, tratar formulários com `$_GET` e `$_POST`, rotear com `match` e separar as telas em arquivos próprios.

## Tecnologias

PHP 8 (testado no PHP 8.3) e Bootstrap 5.2.0-beta1 por CDN. Não usa banco de dados nem Composer.

## Como rodar

```bash
git clone https://github.com/E-A-D-S/beacademy-devstart-crud-contatos-php.git
cd beacademy-devstart-crud-contatos-php
php -S localhost:8000
```

Abra http://localhost:8000/listar. Os contatos ficam em `dados/contatos.csv`.

## Estrutura

```
index.php      roteamento
acoes.php      cadastro, listagem, edição e exclusão
telas/         páginas e partes do layout
dados/         contatos.csv
funções/       exercícios de funções do módulo
```

## Sobre o projeto

Feito em junho de 2022, no curso Devstart (Paylivre e BeAcademy). Projeto de estudo mantido como registro; as versões são as da época.

Em 2026 reorganizei o repositório, revisando os dados de exemplo e a documentação, com IA como ferramenta de apoio nessa revisão.
