# Escopo do Projeto

## Visão geral

O projeto é uma aplicação mobile de consulta e organização acadêmica individual, destinada aos alunos e professores da Fatec Dom Amaury Castanho.

O aplicativo utilizará informações acadêmicas provenientes de um sistema externo de gestão de horários, responsável pela elaboração e manutenção da programação acadêmica oficial da instituição.

Os dois sistemas possuem responsabilidades distintas e complementares.

## Dentro do escopo

### Gestão de usuários e acesso

- Cadastro de alunos;
- Cadastro de professores;
- Autenticação utilizando e-mail institucional e senha;
- Recuperação de senha;
- Identificação dos perfis de usuário.

> **Observação:** As funcionalidades de cadastro, autenticação e recuperação de senha fazem parte do escopo previsto do aplicativo. Entretanto, seus fluxos, mecanismos de autenticação e regras específicas serão definidos e validados pela equipe durante o próximo período letivo, em 2027.

### Consulta de horários acadêmicos

- Visualização da grade horária individual;
- Consulta dos horários de aula;
- Consulta das disciplinas;
- Consulta dos professores responsáveis pelas aulas;
- Consulta dos locais de aula;
- Identificação de horários sem aulas.

### Personalização da grade horária

- Personalização da grade individual pelo aluno;
- Inclusão de disciplinas em dependência (DP);
- Remoção de disciplinas da grade pessoal;
- Verificação de conflitos de horários.

A personalização deverá afetar exclusivamente a grade individual do aluno, sem alterar a programação acadêmica oficial.

### Consulta de salas e laboratórios

- Consulta do status de ocupação dos ambientes;
- Identificação de salas e laboratórios livres ou ocupados;
- Visualização da grade de ocupação dos ambientes;
- Consulta das aulas alocadas em cada espaço;
- Visualização dos detalhes técnicos da infraestrutura pelos professores.

### Consulta de professores

- Busca por professores cadastrados;
- Consulta das disciplinas ministradas;
- Consulta dos horários de aula;
- Consulta das salas e laboratórios vinculados às aulas.

### Preferências do aplicativo

- Alternância entre tema claro e tema escuro.

## Fora do escopo

- Criação da grade horária oficial dos cursos;
- Edição dos horários acadêmicos oficiais;
- Cadastro da disponibilidade dos professores para elaboração dos horários;
- Alocação de professores em disciplinas;
- Alocação de aulas em salas e laboratórios;
- Gerenciamento administrativo dos cursos;
- Publicação dos horários oficiais;
- Cadastro e manutenção dos dados acadêmicos de origem;
- Matrícula oficial em disciplinas;
- Geração de relatórios administrativos;
- Alteração das informações mantidas pelo sistema externo.

## Limites da solução

- O aplicativo será destinado aos alunos e professores da Fatec Dom Amaury Castanho.
- Os dados acadêmicos oficiais serão provenientes do sistema externo de gestão de horários.
- A consulta das informações dependerá da disponibilidade e atualização dos dados de origem.
- A personalização de horários não deverá modificar a grade acadêmica oficial.
- A inclusão de disciplinas na grade pessoal não representará uma matrícula acadêmica.
- A localização de professores será baseada nos horários e locais de aula cadastrados, não em rastreamento por GPS.
- O status de ocupação dos ambientes será determinado pelas informações de horários cadastradas.
- O acesso aos detalhes técnicos da infraestrutura será restrito aos professores.

## Integração com o sistema externo

O sistema externo de gestão de horários será responsável por fornecer as informações acadêmicas utilizadas pelo aplicativo.

Entre os dados consumidos estão:

- Cursos;
- Turmas;
- Disciplinas;
- Professores;
- Horários;
- Salas;
- Laboratórios;
- Alocações acadêmicas.

O apliicativo utilizará essas informações para consulta e organização acadêmica individual, sem assumir as responsabilidades administrativas do sistema de origem.

## Entregas previstas

### Produto Mínimo Viável (MVP)

- Cadastro e login;
- Visualização da grade horária;
- Consulta de salas e laboratórios;
- Consulta dos horários acadêmicos.

### Demais funcionalidades previstas

- Personalização da grade horária;
- Inclusão de disciplinas em dependência (DP);
- Validação de conflitos de horários;
- Busca por professores;
- Consulta de detalhes técnicos da infraestrutura;
- Alternância de tema.

### Evoluções futuras

- Notificações sobre alterações de horários e locais de aula;
- Expansão para outras unidades do Centro Paula Souza.

## Observação

Este documento apresenta o escopo planejado do produto, não representando necessariamente o estado atual de implementação de todas as funcionalidades.
