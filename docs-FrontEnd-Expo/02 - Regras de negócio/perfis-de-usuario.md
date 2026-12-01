# Perfis de Usuário

## Introdução

O Sistema de Gestão e Organização Acadêmica Mobile possui dois perfis de usuário: Aluno e Professor.

Cada perfil possui funcionalidades e permissões específicas, definidas de acordo com suas necessidades acadêmicas e com as regras de negócio do aplicativo.

## Generalização dos usuários

No diagrama de casos de uso, o ator Usuário representa a generalização dos atores Aluno e Professor, agrupando as funcionalidades comuns aos dois perfis.

O ator Usuário não constitui um perfil de acesso independente.

### Funcionalidades comuns

- Realizar cadastro com e-mail institucional;
- Realizar login;
- Recuperar senha;
- Visualizar a grade horária individual;
- Consultar o status de salas e laboratórios;
- Visualizar a grade de ocupação dos espaços físicos;
- Buscar professores;
- Consultar horários e locais de aula dos professores;
- Alternar entre o tema claro e escuro.

---

## Observação sobre os dados cadastrais

Os dados cadastrais apresentados neste documento representam a proposta inicial do projeto.

A definição dos campos obrigatórios, do processo de cadastro e dos mecanismos de identificação dos usuários será revisada após a definição do fluxo de autenticação, prevista para 2027.

## 1. Aluno

### Descrição

Representa os estudantes vinculados à Fatec Dom Amaury Castanho que utilizam o aplicativo para consultar informações acadêmicas e organizar suas grades horárias individuais.

### Dados cadastrais obrigatórios

- Nome completo;
- E-mail institucional;
- Senha;
- Curso.

### Funcionalidades exclusivas

- Personalizar a grade horária individual;
- Adicionar disciplinas em dependência (DP);
- Remover disciplinas da grade pessoal;
- Verificar conflitos de horários durante a personalização da grade.

### Restrições

- Não poderá visualizar os detalhes técnicos da infraestrutura de salas e laboratórios;
- Não poderá alterar a grade horária oficial dos cursos;
- Não poderá modificar os dados acadêmicos provenientes do GINI;
- Não poderá alterar a grade horária individual de outros usuários;
- Não poderá realizar matrículas, desistências ou dispensas oficiais de disciplinas pelo aplicativo.

### Casos de uso relacionados

| Identificador | Caso de uso |
| --- | --- |
| UC01 | Realizar Cadastro com E-mail Institucional |
| UC02 | Realizar Login com E-mail Institucional |
| UC03 | Visualizar Grade Horária Individual |
| UC04 | Consultar Status de Salas e Laboratórios em Tempo Real |
| UC05 | Visualizar Grade de Ocupação do Espaço Físico |
| UC06 | Buscar Professores |
| UC07 | Alternar Tema |
| UC08 | Personalizar Grade Horária |
| UC09 | Verificar Conflitos de Horário |

### Regras de negócio relacionadas

- RN01;
- RN02;
- RN03;
- RN04;
- RN05;
- RN06;
- RN07;
- RN08;
- RN09;
- RN10;
- RN11;
- RN12;
- RN17.

---

## 2. Professor

### Descrição

Representa os docentes vinculados à Fatec Dom Amaury Castanho que utilizam o aplicativo para consultar seus horários de aula, informações acadêmicas e a disponibilidade e infraestrutura dos espaços físicos da instituição.

### Dados cadastrais obrigatórios

- Nome completo;
- E-mail institucional;
- Senha.

### Funcionalidades exclusivas

- Visualizar os detalhes técnicos da infraestrutura de salas e laboratórios;
- Consultar a capacidade máxima dos ambientes;
- Consultar os equipamentos disponíveis nos ambientes.

### Restrições

- Não poderá utilizar as funcionalidades de personalização da grade destinadas aos alunos;
- Não poderá alterar os horários acadêmicos oficiais;
- Não poderá modificar a alocação de aulas, professores, salas ou laboratórios;
- Não poderá modificar os dados acadêmicos provenientes do GINI.

### Casos de uso relacionados

| Identificador | Caso de uso |
| --- | --- |
| UC01 | Realizar Cadastro com E-mail Institucional |
| UC02 | Realizar Login com E-mail Institucional |
| UC03 | Visualizar Grade Horária Individual |
| UC04 | Consultar Status de Salas e Laboratórios em Tempo Real |
| UC05 | Visualizar Grade de Ocupação do Espaço Físico |
| UC06 | Buscar Professores |
| UC07 | Alternar Tema |
| UC10 | Visualizar Detalhes Técnicos da Infraestrutura |

### Regras de negócio relacionadas

- RN01;
- RN02;
- RN03;
- RN04;
- RN05;
- RN06;
- RN07;
- RN08;
- RN11;
- RN12;
- RN17.


