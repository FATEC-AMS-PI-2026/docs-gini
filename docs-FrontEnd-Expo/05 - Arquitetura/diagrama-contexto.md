# Diagrama de Contexto

## 1. Introdução

Este documento apresenta o contexto de funcionamento do Sistema de Gestão e Organização Acadêmica Mobile.

O diagrama identifica os usuários, os sistemas externos e as interações existentes entre o aplicativo Mobile e os serviços necessários para disponibilizar as informações acadêmicas.

O escopo deste documento está limitado ao frontend, não detalhando a arquitetura interna dos sistemas externos.

## 2. Diagrama de contexto


<p align="center">
  <img src="../assets/diagrama%20de%20contexto.png" alt="Diagrama de contexto" width="300">
</p>

<p align="center">
  <em>Figura 1 — Diagrama de contexto do frontend Mobile. Fonte: elaboração própria.</em>
</p>


## 3. Elementos do contexto

| Elemento | Classificação | Responsabilidade |
| --- | --- | --- |
| Aluno | Ator | Consultar informações acadêmicas e personalizar sua grade horária. |
| Professor | Ator | Consultar horários, professores, salas, laboratórios e detalhes técnicos dos ambientes. |
| Aplicativo Mobile | Sistema documentado | Disponibilizar as interfaces e funcionalidades de consulta e organização acadêmica individual. |
| API | Dependência externa | Disponibilizar os serviços e dados consumidos pelo aplicativo. |
| GINI | Sistema externo | Elaborar e manter a programação acadêmica oficial da instituição. |

## 4. Interações

### 4.1. Aluno e aplicativo Mobile

O aluno utiliza o aplicativo para:

- Consultar sua grade horária;
- Personalizar sua programação individual;
- Adicionar disciplinas em dependência;
- Consultar professores;
- Consultar salas e laboratórios;
- Gerenciar suas preferências visuais.

### 4.2. Professor e aplicativo Mobile

O professor utiliza o aplicativo para:

- Consultar informações acadêmicas;
- Consultar horários de aula;
- Consultar outros professores;
- Consultar salas e laboratórios;
- Visualizar detalhes técnicos da infraestrutura;
- Gerenciar suas preferências visuais.

### 4.3. Aplicativo Mobile e API

O aplicativo realiza requisições HTTP para recuperar informações acadêmicas.

Os dados retornados pela API são processados pelo frontend e apresentados nas interfaces.

A comunicação utiliza a URL base configurada no módulo `src/services/api.ts`.

### 4.4. API e GINI

O GINI é o sistema responsável pela gestão dos horários acadêmicos oficiais.

Conforme a proposta do projeto, os dados acadêmicos disponibilizados ao aplicativo deverão ter origem no GINI.

A ligação entre o GINI e a API representa uma dependência conceitual dos dados acadêmicos.

O mecanismo técnico de integração entre esses sistemas não é detalhado neste documento, pois não pertence ao escopo do frontend.

## 5. Limites do sistema

O aplicativo Mobile é responsável pela consulta e apresentação das informações acadêmicas e pela organização individual da grade do aluno.

Não são responsabilidades do aplicativo:

- Elaborar a grade horária oficial;
- Alterar os horários acadêmicos oficiais;
- Alocar professores em disciplinas;
- Alocar aulas em salas e laboratórios;
- Gerenciar administrativamente os cursos;
- Modificar os registros acadêmicos oficiais do GINI;
- Gerenciar diretamente o banco de dados dos sistemas externos.

As personalizações realizadas pelo aluno deverão afetar exclusivamente sua programação individual.

