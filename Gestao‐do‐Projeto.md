# Gestão do Projeto

## Metodologia

O projeto foi desenvolvido utilizando a metodologia ágil Scrum, conforme proposto na disciplina de Processo de Desenvolvimento de Software.

O desenvolvimento foi dividido em quatro sprints, nas quais as funcionalidades foram planejadas, implementadas e revisadas de forma incremental.

A ferramenta Jira Software foi utilizada para gerenciar o backlog do projeto, organizar as tarefas e acompanhar o progresso das sprints.

## Equipe

O projeto foi desenvolvido por uma equipe composta pelos seguintes integrantes:

**Product Owner (PO)**
- Isabela Amorim de Paula

Responsável por priorizar o backlog do produto e definir as histórias de usuário.

**Equipe de Desenvolvimento**
- Clara Magalhães dos Santos -> frontend
- Breno Enedino Carrijo Pereira -> modelagem do banco
- Patrick Ramos Barbosa -> backend
- Eduardo Souza Rocha -> rotas e integração

Responsáveis pela implementação das funcionalidades do sistema.

**Scrum Master**
- Isabela Amorim de Paula

Devido ao tamanho reduzido da equipe, os papéis de Product Owner e Scrum Master foram centralizados no mesmo integrante.

## Informações do Projeto

- Data de kick-off: 19/12/2025
- Total de sprints: 4
- Ferramenta de gestão: Jira Software

## Sprints do Projeto

As sprints do projeto foram organizadas e acompanhadas através da ferramenta Jira Software, onde cada história de usuário foi dividida em subtarefas distribuídas entre os membros da equipe.

---

## Sprint 1 – Ajustes iniciais do projeto

**Objetivo:** organização inicial do projeto e preparação do ambiente de desenvolvimento.

### Tasks
- Criação do repositório no GitHub
- Definição da linguagem e tecnologias utilizadas
- Definição final do escopo do sistema
- Escrita e organização das histórias de usuário no backlog

### História 1
**Como estudante, quero me cadastrar no sistema para poder acessar as funcionalidades básicas.**

#### Subtasks
- Testar funcionalidade de cadastro
- Criar modelo de usuário no backend
- Implementar rota de cadastro
- Criar tabela de usuários
- Criar estrutura do banco SQLite
- Criar formulário HTML de cadastro

### História 2
**Como estudante, quero realizar login no sistema para acessar minha área restrita.**

#### Subtasks
- Testar login
- Verificar usuário no banco
- Criar formulário HTML de login
- Implementar rota de login
- Implementar sessão simples

---

## Sprint 2

### História 1
**Como administrador, quero cadastrar e editar países disponíveis para intercâmbio.**

#### Subtasks
- Modelagem da entidade País no banco de dados
- Implementação da estrutura de backend para País
- Implementação das rotas relacionadas a País
- Desenvolvimento da interface de cadastro de País
- Desenvolvimento da interface de listagem de países
- Integração entre frontend e backend (País)
- Implementação de melhoria de segurança no sistema de autenticação
- Testes das funcionalidades relacionadas a País

### História 2
**Como administrador, quero cadastrar a lista de documentos exigidos para o intercâmbio.**

#### Subtasks
- Modelagem da entidade Documento no banco de dados
- Implementação da estrutura de backend para Documento
- Implementação das rotas relacionadas a Documento
- Desenvolvimento da interface de cadastro de Documento
- Desenvolvimento da interface de edição de documentos
- Integração entre frontend e backend (Documento)
- Testes das funcionalidades relacionadas a Documento

---

## Sprint 3

### História 1
**Como administrador, quero cadastrar universidades vinculadas a um país.**

#### Subtasks
- Modelagem da entidade Universidade no banco de dados
- Implementação da estrutura de backend para Universidade
- Implementação das rotas relacionadas a Universidade
- Desenvolvimento da interface de cadastro de Universidade
- Modelagem da entidade Edital no banco de dados
- Implementação do vínculo entre Universidade e País
- Integração entre frontend e backend (Universidade)
- Testes das funcionalidades relacionadas a Universidade e Editais

---

## Sprint 4

### História 1
**Como estudante, quero visualizar uma lista de editais disponíveis para intercâmbio.**

#### Subtasks
- Implementação da entidade Inscrição no banco de dados
- Implementação da estrutura de backend para Inscrição
- Implementação da rota para listar editais disponíveis
- Desenvolvimento da interface de listagem de editais
- Exibição das informações de país associadas ao edital
- Integração entre frontend e backend da listagem de editais
- Testes da funcionalidade de visualização de editais

### História 2
**Como estudante, quero visualizar detalhes de um edital.**

#### Subtasks
- Implementação da rota de visualização de detalhes do edital
- Implementação da lógica de verificação de datas do edital
- Desenvolvimento da interface da página de detalhes do edital
- Exibição das informações de universidade associada ao edital
- Implementação da funcionalidade de inscrição em edital
- Integração entre frontend e backend da inscrição
- Testes da funcionalidade de inscrição em edital

### História 3
**Como estudante, quero visualizar um checklist de documentos necessários para o intercâmbio.**

#### Subtasks
- Modelagem da relação Inscrição ↔ Documentos exigidos
- Implementação da estrutura de backend para gerenciamento de documentos da inscrição
- Implementação da rota para listar documentos obrigatórios do edital
- Implementação da funcionalidade de upload de documentos
- Desenvolvimento da interface de checklist de documentos da inscrição
- Integração entre frontend e backend do upload de documentos
- Testes da funcionalidade de checklist e upload de documentos

## Backlog

O backlog inicial foi composto por 8 histórias principais relacionadas às funcionalidades do sistema.

Durante o desenvolvimento, as histórias foram priorizadas e implementadas ao longo das sprints, resultando na implementação completa das funcionalidades planejadas.

## Transbordos
Durante o desenvolvimento do projeto não ocorreram transbordos entre sprints. Todas as tarefas planejadas para cada sprint foram concluídas dentro do prazo estabelecido. O encerramento de algumas sprints no Jira foi realizado posteriormente apenas para fins de documentação e apresentação do projeto, não representando atraso na execução das atividades.

## Burndown Chart

O gráfico de Burndown foi utilizado para acompanhar a quantidade de trabalho restante ao longo das sprints, permitindo verificar se a equipe estava progredindo conforme o planejamento.

<p align="center">
<img src="https://github.com/user-attachments/assets/f1732c50-45e5-4911-b25c-446adc0cac59" width="700">
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/f4ec9a26-0a26-4c11-963e-3e2bf7bf37f8" width="700">
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/b7defba9-7442-4abe-acc1-12049eb6bf7d" width="700">
</p>

**Observação:** No gráfico é possível observar que algumas atividades ultrapassam a data de *planned end* da sprint. Isso ocorreu porque o encerramento da sprint no Jira foi realizado posteriormente para fins de documentação do projeto, especificamente para a gravação do vídeo solicitado na disciplina, no qual era necessário apresentar o backlog e o acompanhamento das tarefas na ferramenta. Ressalta-se que as atividades previstas para a sprint foram concluídas dentro do prazo planejado.
