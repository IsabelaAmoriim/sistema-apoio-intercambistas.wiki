# Gestão do Projeto
<p align="center">
  <img src="https://github.com/user-attachments/assets/11f9403e-d164-4c69-9de5-b918109358ec" width="180">
</p>

<h1 align="center">Sistema de Apoio a Intercambistas</h1>
<p align="center"><b>SAI</b></p>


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


## Sprint 1 – Ajustes iniciais do projeto

### Tasks
1. Criação do repositório no GitHub → Isabela 
2. Definição da linguagem e tecnologias utilizadas  
3. Definição final do escopo do sistema  
4. Escrita e organização das histórias de usuário no backlog → Isabela 

---

## Sprint 2 – Funcionalidades iniciais para estudantes

### História 1  
**Como estudante, quero me cadastrar no sistema para poder acessar as funcionalidades básicas.**

#### Subtasks
- Testar funcionalidade de cadastro → Isabela 
- Criar modelo de usuário no backend → Patrick
- Implementar rota de cadastro → Eduardo 
- Criar tabela de usuários → Breno 
- Criar estrutura do banco SQLite → Breno
- Criar formulário HTML de cadastro → Clara 

### História 2  
**Como estudante, quero realizar login no sistema para acessar minha área restrita.**

#### Subtasks
- Testar login → Isabela
- Verificar usuário no banco → Breno 
- Criar formulário HTML de login → Clara  
- Implementar rota de login → Eduardo 
- Implementar sessão simples → Patrick 

---

## Sprint 3 – Funcionalidades administrativas

### História 1  
**Como administrador, quero cadastrar e editar países disponíveis para intercâmbio**

#### Subtasks
- Modelagem da entidade País no banco de dados → Breno
- Implementação da estrutura de backend para País → Patrick
- Implementação das rotas relacionadas a País → Eduardo
- Desenvolvimento da interface de cadastro de País → Clara
- Desenvolvimento da interface de listagem de países → Clara
- Integração entre frontend e backend (País) → Eduardo
- Implementação de melhoria de segurança no sistema de autenticação → Isabela
- Testes das funcionalidades relacionadas a País → Isabela

---

### História 2  
**Como administrador, quero cadastrar a lista de documentos exigidos para o intercâmbio**

#### Subtasks
- Modelagem da entidade Documento no banco de dados → Breno
- Implementação da estrutura de backend para Documento → Patrick
- Implementação das rotas relacionadas a Documento → Eduardo
- Desenvolvimento da interface de cadastro de Documento → Clara
- Desenvolvimento da interface de edição de documentos → Clara
- Integração entre frontend e backend (Documento) → Eduardo
- Testes das funcionalidades relacionadas a Documento → Isabela

---

### História 3  
**Como administrador, quero cadastrar universidades vinculadas a um país**

#### Subtasks
- Modelagem da entidade Universidade no banco de dados → Breno
- Implementação da estrutura de backend para Universidade → Patrick
- Implementação das rotas relacionadas a Universidade → Eduardo
- Desenvolvimento da interface de cadastro de Universidade → Clara
- Modelagem da entidade Edital no banco de dados → Breno
- Implementação do vínculo entre Universidade e País → Eduardo
- Integração entre frontend e backend (Universidade) → Eduardo
- Testes das funcionalidades relacionadas a Universidade e Editais → Isabela

---

## Sprint 4 – Funcionalidades finais para estudantes

### História 1  
**Como estudante, quero visualizar uma lista de países disponíveis para intercâmbio**  
*(na prática será lista de editais que contém país)*

#### Subtasks
- Implementação da entidade Inscrição no banco de dados → Breno
- Implementação da estrutura de backend para Inscrição → Patrick
- Implementação da rota para listar editais disponíveis para estudantes → Eduardo
- Desenvolvimento da interface de listagem de editais disponíveis → Clara
- Exibição das informações de país associadas ao edital → Clara
- Integração entre frontend e backend da listagem de editais → Eduardo
- Testes da funcionalidade de visualização de editais → Isabela

---

### História 2  
**Como estudante, quero visualizar universidades associadas a cada país**  
*(na prática será visualização dentro do edital)*

#### Subtasks
- Implementação da rota para visualizar detalhes de um edital → Eduardo
- Implementação da lógica de verificação de datas do edital → Patrick
- Desenvolvimento da interface da página de detalhes do edital → Clara
- Exibição das informações de universidade associada ao edital → Clara
- Implementação da funcionalidade de inscrição no edital → Patrick
- Integração entre frontend e backend da inscrição → Eduardo
- Testes da funcionalidade de inscrição em edital → Isabela

---

### História 3  
**Como estudante, quero visualizar um checklist de documentos necessários para o intercâmbio**

#### Subtasks
- Modelagem da relação Inscrição ↔ Documentos exigidos → Breno
- Implementação da estrutura de backend para gerenciamento de documentos da inscrição → Patrick
- Implementação da rota para listar documentos obrigatórios do edital → Eduardo
- Implementação da funcionalidade de upload de documentos → Patrick
- Desenvolvimento da interface de checklist de documentos da inscrição → Clara
- Integração entre frontend e backend do upload de documentos → Eduardo
- Testes da funcionalidade de checklist e upload de documentos → Isabela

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

## Organização do Projeto

Durante o desenvolvimento do trabalho, a equipe utilizou o Notion para organizar os materiais da disciplina, centralizando entregas, imagens, documentação e o relatório final.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c296f17d-4686-4395-b5d6-fec9102bfe26" width="600">
</p>

<p align="center">
  <em>Figura – Estrutura de organização do projeto no Notion.</em>
</p>
