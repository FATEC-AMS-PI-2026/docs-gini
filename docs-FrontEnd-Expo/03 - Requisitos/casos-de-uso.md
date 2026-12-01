# Casos de Uso

## Introdução

Este documento apresenta os casos de uso do Sistema de Gestão e Organização Acadêmica Mobile da Fatec Dom Amaury Castanho.

Os casos de uso descrevem as interações entre os usuários e o aplicativo, representando as funcionalidades disponíveis para cada perfil.

O aplicativo utiliza informações acadêmicas provenientes do GINI, sistema externo responsável pela elaboração e gestão dos horários acadêmicos oficiais.

## 1. Atores

| Ator | Descrição |
| --- | --- |
| Usuário | Ator genérico que representa as funcionalidades compartilhadas entre alunos e professores. |
| Aluno | Estudante da instituição que utiliza o aplicativo para consultar informações acadêmicas e personalizar sua grade horária. |
| Professor | Docente da instituição que utiliza o aplicativo para consultar horários, ocupação de ambientes e detalhes técnicos da infraestrutura. |

O ator Usuário representa uma generalização dos atores Aluno e Professor, não constituindo um perfil de acesso independente.

## 2. Diagrama de casos de uso

O diagrama apresenta as funcionalidades do aplicativo, os atores envolvidos e os relacionamentos existentes entre os casos de uso.

![Diagrama de Casos de Uso](../assets/Diagrama%20de%20caso%20de%20uso.png)


## 3. Catálogo de casos de uso

| ID | Caso de uso | Ator principal | Requisitos relacionados |
| --- | --- | --- | --- |
| UC01 | Realizar Cadastro com E-mail Institucional | Usuário | RF01, RF02 |
| UC02 | Realizar Login com E-mail Institucional | Usuário | RF03 |
| UC03 | Visualizar Grade Horária Individual | Usuário | RF05 |
| UC04 | Consultar Status de Salas e Laboratórios em Tempo Real | Usuário | RF07 |
| UC05 | Visualizar Grade de Ocupação do Espaço Físico | Usuário | RF09 |
| UC06 | Buscar Professores | Usuário | RF10 |
| UC07 | Alternar Tema Claro/Escuro | Usuário | RF11 |
| UC08 | Personalizar Grade Horária | Aluno | RF06 |
| UC09 | Verificar Conflitos de Horário | Aluno | RF06 |
| UC10 | Visualizar Detalhes Técnicos da Infraestrutura | Professor | RF08 |


### Observação sobre os casos de uso de acesso

Os casos de uso UC01 — Realizar Cadastro e UC02 — Realizar Login representam a proposta inicial de acesso ao aplicativo.

Esses casos de uso, assim como suas respectivas narrativas, deverão ser revisados após a definição do fluxo definitivo de autenticação, prevista para 2027.

Os demais casos de uso permanecem como referência para as funcionalidades acadêmicas do aplicativo.

## 4. Descrição dos casos de uso

### UC01 — Realizar Cadastro com E-mail Institucional

Permite que alunos e professores realizem o cadastro no aplicativo utilizando seus dados pessoais e e-mail institucional.

### UC02 — Realizar Login com E-mail Institucional

Permite que usuários cadastrados acessem o aplicativo utilizando suas credenciais e as permissões correspondentes ao perfil associado à conta.

### UC03 — Visualizar Grade Horária Individual

Permite que alunos e professores consultem suas grades horárias, incluindo disciplinas, horários, professores responsáveis e locais de aula.

### UC04 — Consultar Status de Salas e Laboratórios em Tempo Real

Permite que alunos e professores consultem a disponibilidade dos ambientes acadêmicos, identificando salas e laboratórios livres ou ocupados de acordo com os horários cadastrados.

### UC05 — Visualizar Grade de Ocupação do Espaço Físico

Permite que alunos e professores consultem a programação de ocupação de uma sala ou laboratório específico, identificando disciplinas, professores e horários livres e ocupados.

### UC06 — Buscar Professores

Permite pesquisar docentes cadastrados e consultar seus horários, disciplinas ministradas e respectivos locais de aula.

### UC07 — Alternar Tema Claro/Escuro

Permite que o usuário altere a aparência do aplicativo, selecionando entre o tema claro e o tema escuro.

### UC08 — Personalizar Grade Horária

Permite que alunos organizem suas grades horárias individuais, incluindo disciplinas em dependência (DP), sem modificar a programação acadêmica oficial.

### UC09 — Verificar Conflitos de Horário

Verifica obrigatoriamente a existência de sobreposição de horários durante a inclusão de disciplinas na grade personalizada do aluno.

### UC10 — Visualizar Detalhes Técnicos da Infraestrutura

Permite exclusivamente aos professores consultar informações referentes à capacidade máxima e aos equipamentos disponíveis em salas e laboratórios.

## 5. Relacionamentos entre casos de uso

### 5.1. Generalização

| Ator específico | Ator genérico |
| --- | --- |
| Aluno | Usuário |
| Professor | Usuário |

Os atores Aluno e Professor herdam as funcionalidades associadas ao ator Usuário.

### 5.2. Relacionamento de inclusão (include)

| Caso de uso principal | Caso de uso incluído |
| --- | --- |
| UC08 — Personalizar Grade Horária | UC09 — Verificar Conflitos de Horário |

A verificação de conflitos deverá ser executada obrigatoriamente durante a inclusão de disciplinas na grade horária personalizada.

### 5.3. Relacionamentos de extensão (extend)

| Caso de uso de extensão | Caso de uso base |
| --- | --- |
| UC05 — Visualizar Grade de Ocupação do Espaço Físico | UC04 — Consultar Status de Salas e Laboratórios |
| UC10 — Visualizar Detalhes Técnicos da Infraestrutura | UC04 — Consultar Status de Salas e Laboratórios |

O UC05 estende a consulta de ambientes, permitindo visualizar a programação detalhada de ocupação.

O UC10 estende a consulta de ambientes para professores, permitindo visualizar informações técnicas da infraestrutura.

## 6. Narrativas de casos de uso

As narrativas detalham os atores, pré-condições, pós-condições, fluxos principais, fluxos alternativos e fluxos de exceção de cada caso de uso.

[Consultar as Narrativas de Casos de Uso](../assets/Narrativas%20de%20caso%20de%20uso.docx)
