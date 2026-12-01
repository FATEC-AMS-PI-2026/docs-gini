# Regras de Negócio

## Introdução

Este documento apresenta as regras de negócio do Sistema de Gestão e Organização Acadêmica Mobile, desenvolvido por alunos da Fatec Dom Amaury Castanho.

As regras estabelecem as políticas, condições e restrições que deverão ser respeitadas pelo sistema, independentemente das tecnologias utilizadas em sua implementação.

O aplicativo é destinado à consulta de informações acadêmicas e à organização individual dos horários de alunos e professores.

Os dados acadêmicos oficiais utilizados pelo aplicativo são provenientes do GINI, sistema de gestão de horários desenvolvido pela turma do 5º ano do curso de Análise e Desenvolvimento de Sistemas — AMS 2026.

O GINI é responsável pela elaboração e manutenção da programação acadêmica oficial, enquanto o aplicativo Mobile utiliza essas informações para consulta e personalização da grade horária individual, sem modificar os registros de origem.

A situação "Ativa" indica que a regra faz parte da especificação vigente do produto, não necessariamente que sua implementação está concluída.
---

## RN01 — Restrição de acesso aos detalhes técnicos da infraestrutura

### Descrição

Somente professores poderão consultar os detalhes técnicos da infraestrutura de salas e laboratórios.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- O usuário deverá estar autenticado;
- O usuário deverá possuir perfil de professor para acessar os detalhes técnicos.

### Resultado esperado

Informações sobre equipamentos disponíveis e capacidade máxima dos ambientes serão restritas aos professores.

### Requisitos relacionados

- RF08.

### Casos de uso relacionados

- UC04;
- UC10.

### Situação

Ativa.

---

## RN02 — Obrigatoriedade de um e-mail institucional em formato válido

### Descrição

O cadastro e a autenticação dos usuários deverão utilizar exclusivamente e-mails institucionais válidos, respeitando os domínios autorizados para cada perfil de usuário.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- O e-mail deverá pertencer ao domínio institucional;

### Resultado esperado

E-mails que não atendam às condições estabelecidas não deverão ser aceitos para cadastro ou autenticação.

### Requisitos relacionados

- RF01;
- RF02;
- RF03.

### Casos de uso relacionados

- UC01;
- UC02.

### Situação

Pendente de validação.

A regra representa uma definição preliminar e deverá ser revisada após a definição do fluxo de cadastro e autenticação, prevista para 2027.
---

## RN03 — Unicidade do e-mail cadastrado

### Descrição

Cada e-mail institucional poderá estar vinculado a somente uma conta no sistema.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- O e-mail informado não deverá estar vinculado a uma conta existente.

### Resultado esperado

Não será permitido o cadastro de contas duplicadas utilizando o mesmo e-mail institucional.

### Requisitos relacionados

- RF01;
- RF02.

### Casos de uso relacionados

- UC01.

### Situação

Ativa.

---

## RN04 — Obrigatoriedade dos dados cadastrais

### Descrição

Os dados obrigatórios para cadastro deverão ser definidos de acordo com o perfil do usuário.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

Para alunos, deverão ser informados:

- Nome completo;
- E-mail institucional;
- Senha;
- Curso.

Para professores, deverão ser informados:

- Nome completo;
- E-mail institucional;
- Senha.

### Resultado esperado

O cadastro somente será permitido quando todos os dados obrigatórios do respectivo perfil estiverem preenchidos e forem válidos.

### Requisitos relacionados

- RF01;
- RF02.

### Casos de uso relacionados

- UC01.

### Situação

Ativa.

---

## RN05 — Autenticação obrigatória

### Descrição

O acesso às funcionalidades de consulta e organização acadêmica será restrito aos usuários autenticados.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- O usuário deverá possuir uma conta cadastrada;
- As credenciais informadas deverão ser válidas.

### Resultado esperado

Usuários não autenticados não poderão acessar as funcionalidades acadêmicas restritas do aplicativo.

### Requisitos relacionados

- RF03.

### Casos de uso relacionados

- UC02.

### Situação

Ativa.

---

## RN06 — Acesso individual e permissões por perfil

### Descrição

As contas de usuário serão individuais e as permissões de acesso deverão respeitar o perfil associado à conta.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- Cada usuário deverá utilizar suas próprias credenciais;
- O perfil associado à conta deverá ser identificado;
- O acesso deverá respeitar as permissões do perfil.

### Resultado esperado

Cada usuário poderá acessar somente sua própria conta e as funcionalidades autorizadas para seu perfil.

### Requisitos relacionados

- RF03.

### Casos de uso relacionados

- UC02.

### Situação

Ativa.

---

## RN07 — Correspondência da grade horária individual

### Descrição

A grade horária individual deverá corresponder ao vínculo acadêmico do usuário.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- Para alunos, a grade regular deverá considerar o curso e a turma correspondentes;
- Para professores, a grade deverá considerar as aulas atribuídas ao respectivo docente;
- As informações deverão utilizar os dados acadêmicos oficiais disponibilizados pelo sistema GINI.

### Resultado esperado

A programação acadêmica apresentada deverá corresponder ao vínculo do usuário, considerando as personalizações individuais quando aplicáveis.

### Requisitos relacionados

- RF05;
- RF06.

### Casos de uso relacionados

- UC03;
- UC08.

### Situação

Ativa.

---

## RN08 — Personalização exclusiva para alunos

### Descrição

A personalização da grade horária individual será permitida exclusivamente aos usuários com perfil de aluno.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- O usuário deverá estar autenticado;
- O usuário deverá possuir perfil de aluno.

### Resultado esperado

Professores não poderão utilizar as funcionalidades de personalização da grade destinadas aos alunos.

### Requisitos relacionados

- RF06.

### Casos de uso relacionados

- UC08.

### Situação

Ativa.

---

## RN09 — Proibição de conflitos na grade personalizada

### Descrição

Não poderão existir disciplinas com intervalos de horários sobrepostos no mesmo dia da grade horária personalizada.

### Usuários envolvidos

- Aluno.

### Condições

- A inclusão de uma disciplina deverá considerar o dia da semana e os horários de início e término;
- Os intervalos deverão ser comparados com as disciplinas presentes na grade individual;
- Conflitos deverão ser resolvidos antes da conclusão da inclusão.

### Resultado esperado

A grade horária personalizada deverá permanecer sem sobreposição de horários entre as disciplinas.

### Requisitos relacionados

- RF06.

### Casos de uso relacionados

- UC08;
- UC09.

### Situação

Ativa.

---

## RN10 — Preservação da grade horária oficial

### Descrição

As personalizações realizadas pelos alunos deverão afetar exclusivamente suas grades individuais.

### Usuários envolvidos

- Aluno.

### Condições

- As alterações deverão estar restritas à grade pessoal;
- A programação acadêmica oficial deverá permanecer inalterada;
- A inclusão ou remoção de disciplinas não deverá representar uma operação acadêmica oficial.

### Resultado esperado

A personalização da grade não deverá modificar os horários oficiais, interferir nas grades dos demais usuários ou realizar matrículas, desistências e dispensas oficiais.

### Requisitos relacionados

- RF05;
- RF06.

### Casos de uso relacionados

- UC08;
- UC09.

### Situação

Ativa.

---

## RN11 — Classificação de intervalos livres na grade horária

### Descrição

Um intervalo da grade horária será considerado livre quando não existir uma disciplina alocada naquele período.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- Deverá ser considerado o dia e o intervalo de horário;
- Não deverá existir uma aula alocada naquele período da grade individual.

### Resultado esperado

Os intervalos sem disciplinas serão considerados horários disponíveis na programação individual.

### Requisitos relacionados

- RF05;
- RF06.

### Casos de uso relacionados

- UC03;
- UC08;
- UC09.

### Situação

Ativa.

---

## RN12 — Classificação da ocupação de salas e laboratórios

### Descrição

A disponibilidade de salas e laboratórios deverá ser determinada pelas alocações acadêmicas cadastradas para o dia e horário consultado.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- O ambiente deverá estar cadastrado nos dados acadêmicos;
- Um ambiente será considerado ocupado quando possuir uma atividade alocada no horário consultado;
- Um ambiente será considerado livre quando não possuir uma atividade alocada no horário consultado.

### Resultado esperado

A classificação dos ambientes deverá corresponder às informações da programação acadêmica disponível.

### Requisitos relacionados

- RF07;
- RF09.

### Casos de uso relacionados

- UC04;
- UC05.

### Situação

Ativa.

---

## RN17 — Fonte oficial dos dados acadêmicos

### Descrição

As informações acadêmicas oficiais utilizadas pelo aplicativo deverão ser provenientes do GINI, sistema externo responsável pela gestão dos horários acadêmicos.

### Usuários envolvidos

- Aluno;
- Professor.

### Condições

- Os dados de cursos, turmas, disciplinas, professores, horários, salas e laboratórios deverão ser provenientes do GINI;
- O aplicativo não será responsável pela elaboração ou manutenção da programação acadêmica oficial;
- As alterações nos dados acadêmicos oficiais deverão ocorrer exclusivamente no sistema responsável por sua gestão (GINI);
- As personalizações realizadas pelos alunos deverão afetar somente suas grades individuais.

### Resultado esperado

O aplicativo deverá utilizar os dados acadêmicos oficiais para consulta e organização individual, sem modificar os registros de origem.

### Requisitos relacionados

- RF05;
- RF06;
- RF07;
- RF08;
- RF09;
- RF10.

### Casos de uso relacionados

- UC03;
- UC04;
- UC05;
- UC06;
- UC08;
- UC09;
- UC10.

### Situação

Ativa.
