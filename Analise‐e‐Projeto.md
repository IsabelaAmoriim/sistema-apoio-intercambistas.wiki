# Análise e Projeto do Software
<p align="center">
  <img src="https://github.com/user-attachments/assets/11f9403e-d164-4c69-9de5-b918109358ec" width="180">
</p>

<h1 align="center">Sistema de Apoio a Intercambistas</h1>
<p align="center"><b>SAI</b></p>

## Projeto Arquitetural

O sistema foi desenvolvido utilizando uma arquitetura baseada no padrão MVC (Model-View-Controller).

- **Model:** responsável pela representação das entidades do sistema e pela interação com o banco de dados SQLite.

- **View:** responsável pela interface do usuário, implementada por meio de páginas HTML estilizadas com CSS e, quando necessário, JavaScript.

- **Controller:** responsável pela lógica da aplicação e pelo controle das requisições HTTP, implementado por meio das rotas do framework Flask.

Essa arquitetura facilita a organização do código, promovendo separação de responsabilidades e maior manutenção do sistema.

## Estrutura do Projeto

A estrutura do projeto é organizada da seguinte forma:
app.py
models.py
templates/
static/
instance/
uploads/documents/

**app.py**
Contém as rotas principais da aplicação e a lógica de controle do sistema.

**models.py**
Define as entidades do sistema e a estrutura do banco de dados.

**templates/**
Contém as páginas HTML renderizadas pelo Flask.

**static/**
Contém arquivos estáticos como CSS, JavaScript e imagens.

**instance/**
Contém o banco de dados SQLite utilizado pela aplicação.

**uploads/documents/**
Diretório utilizado para armazenamento dos documentos enviados pelos usuários.

## Principais Entidades do Sistema

O sistema possui as seguintes entidades principais:

- Usuário
- País
- Universidade
- Documento
- Edital
- Inscrição

Essas entidades se relacionam para representar o processo de inscrição em editais de intercâmbio.

## Princípios de Projeto

Durante o desenvolvimento do sistema foram aplicados alguns princípios de engenharia de software:

**Separação de responsabilidades**
A lógica da aplicação foi separada entre backend e frontend.

**Reutilização de código**
Funções e componentes foram organizados para permitir reutilização em diferentes partes do sistema.

**Modularização**
O código foi estruturado em módulos, facilitando manutenção e evolução futura do sistema.

## Diagrama de Classes

O diagrama abaixo apresenta as principais entidades do sistema e seus relacionamentos.

<img src="https://github.com/user-attachments/assets/49a033e1-c1f9-4d41-a29f-9d4933ae6619" width="800">
