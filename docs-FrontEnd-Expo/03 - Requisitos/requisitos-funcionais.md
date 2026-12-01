# Requisitos Funcionais

## Introdução

Este documento apresenta os requisitos funcionais do Sistema de Gestão e Organização Acadêmica Mobile da Fatec Dom Amaury Castanho.

Os requisitos funcionais descrevem as funcionalidades que deverão ser disponibilizadas aos usuários, considerando as regras de negócio e os perfis de acesso definidos para o aplicativo.

## Classificação de prioridade

- **Essencial:** funcionalidade indispensável para o funcionamento do sistema.
- **Importante:** funcionalidade relevante para atender às necessidades dos usuários.
- **Desejável:** funcionalidade complementar que contribui para a experiência do usuário.

---

## RF01 — Cadastro de aluno

### Descrição

O sistema deverá permitir que alunos vinculados à instituição realizem o cadastro utilizando seu e-mail institucional.

### Perfis autorizados

- Aluno.

### Prioridade

Essencial.

### Dados necessários

- Nome completo;
- E-mail institucional;
- Senha;
- Curso.

### Regras relacionadas

- RN02;
- RN03;
- RN04.

### Casos de uso relacionados

- UC01.

### Critérios de aceitação

- Os campos obrigatórios deverão ser preenchidos;
- O e-mail deverá possuir formato e domínio institucional válidos;
- Não poderá existir outra conta vinculada ao mesmo e-mail;
- O usuário deverá ser informado sobre o resultado do cadastro.


### Situação

Pendente de refinamento.

A funcionalidade permanece prevista no escopo do projeto. Entretanto, seus fluxos, dados obrigatórios, mecanismos de validação e integração serão definidos pela equipe em 2027.
---

## RF02 — Cadastro de professor

### Descrição

O sistema deverá permitir que professores vinculados à instituição realizem o cadastro utilizando seu e-mail institucional.

### Perfis autorizados

- Professor.

### Prioridade

Essencial.

### Dados necessários

- Nome completo;
- E-mail institucional;
- Senha.

### Regras relacionadas

- RN02;
- RN03;
- RN04.

### Casos de uso relacionados

- UC01.

### Critérios de aceitação

- Os campos obrigatórios deverão ser preenchidos;
- O e-mail deverá possuir formato e domínio institucional válidos;
- Não poderá existir outra conta vinculada ao mesmo e-mail;
- O usuário deverá ser informado sobre o resultado do cadastro.

### Situação

Pendente de refinamento.

A funcionalidade permanece prevista no escopo do projeto. Entretanto, seus fluxos, dados obrigatórios, mecanismos de validação e integração serão definidos pela equipe em 2027.
---

## RF03 — Autenticação

### Descrição

O sistema deverá permitir que alunos e professores acessem o aplicativo utilizando o e-mail institucional e a senha cadastrados.

### Perfis autorizados

- Aluno;
- Professor.

### Prioridade

Essencial.

### Dados necessários

- E-mail institucional;
- Senha.

### Regras relacionadas

- RN02;
- RN05;
- RN06.

### Casos de uso relacionados

- UC02.

### Critérios de aceitação

- O sistema deverá validar as credenciais informadas;
- Credenciais inválidas não deverão permitir o acesso;
- O perfil associado à conta deverá ser identificado;
- O usuário deverá acessar somente as funcionalidades autorizadas para seu perfil.

### Situação

Pendente de refinamento.

A funcionalidade permanece prevista no escopo do projeto. Entretanto, seus fluxos, dados obrigatórios, mecanismos de validação e integração serão definidos pela equipe em 2027.
---

## RF04 — Recuperação de senha

### Descrição

O sistema deverá disponibilizar um recurso para que alunos e professores possam redefinir suas senhas em caso de esquecimento.

### Perfis autorizados

- Aluno;
- Professor.

### Prioridade

Importante.

### Dados necessários

- E-mail institucional cadastrado;
- Nova senha, conforme o fluxo de recuperação definido.

### Regras relacionadas

- RN02;
- RN06.

### Casos de uso relacionados

Ainda não possui caso de uso específico.

### Critérios de aceitação

- O usuário deverá conseguir iniciar o processo de recuperação;
- A recuperação deverá estar vinculada à conta do respectivo usuário;
- A redefinição deverá ocorrer de maneira segura;
- Após a conclusão, o usuário deverá conseguir acessar sua conta utilizando a nova senha.

### Situação

Pendente de refinamento.

A funcionalidade permanece prevista no escopo do projeto. Entretanto, seus fluxos, dados obrigatórios, mecanismos de validação e integração serão definidos pela equipe em 2027.
---

## RF05 — Visualização de horário individual

### Descrição

O sistema deverá apresentar a grade horária individual de alunos e professores, utilizando as informações acadêmicas provenientes do GINI.

Para alunos, a grade deverá considerar seu vínculo acadêmico e suas personalizações individuais, quando existentes.

Para professores, a grade deverá considerar as aulas atribuídas ao respectivo docente.

### Perfis autorizados

- Aluno;
- Professor.

### Prioridade

Essencial.

### Dados necessários

- Curso e turma, quando aplicável;
- Disciplinas;
- Dias da semana;
- Horários de início e término;
- Professores responsáveis;
- Salas e laboratórios.

### Regras relacionadas

- RN05;
- RN06;
- RN07;
- RN11;
- RN17.

### Casos de uso relacionados

- UC03.

### Critérios de aceitação

- A grade deverá corresponder ao vínculo acadêmico do usuário;
- As aulas deverão apresentar disciplina, horário e localização;
- Os professores responsáveis deverão ser identificados;
- Os intervalos sem disciplinas deverão ser identificados como horários livres;
- O usuário deverá conseguir consultar a programação acadêmica por dia.

---

## RF06 — Personalização de horário do aluno

### Descrição

O sistema deverá permitir que alunos personalizem suas grades horárias individuais, incluindo ou removendo disciplinas em razão de dependências (DPs), desistências ou dispensas.

As alterações deverão afetar exclusivamente a grade pessoal do aluno, sem modificar os horários acadêmicos oficiais mantidos pelo GINI.

### Perfis autorizados

- Aluno.

### Prioridade

Essencial.

### Dados necessários

- Grade horária individual;
- Disciplina selecionada;
- Oferta da disciplina;
- Dia da semana;
- Horários de início e término.

### Regras relacionadas

- RN06;
- RN07;
- RN08;
- RN09;
- RN10;
- RN11;
- RN17.

### Casos de uso relacionados

- UC08;
- UC09.

### Critérios de aceitação

- Somente alunos poderão personalizar suas grades;
- O aluno deverá conseguir adicionar disciplinas disponíveis;
- O aluno deverá conseguir remover disciplinas da grade pessoal;
- Toda inclusão deverá passar pela verificação de conflitos de horários;
- A grade personalizada não deverá apresentar disciplinas com horários sobrepostos;
- As alterações não deverão modificar a grade acadêmica oficial;
- A personalização não deverá efetivar matrículas, desistências ou dispensas oficiais.

---

## RF07 — Status de salas e laboratórios

### Descrição

O sistema deverá permitir a consulta da disponibilidade de salas e laboratórios, indicando se os ambientes estão livres ou ocupados no momento da consulta.

A classificação deverá utilizar as informações de alocação acadêmica provenientes do GINI.

### Perfis autorizados

- Aluno;
- Professor.

### Prioridade

Importante.

### Dados necessários

- Identificação do ambiente;
- Dia e horário da consulta;
- Alocações acadêmicas do ambiente.

### Regras relacionadas

- RN05;
- RN12;
- RN17.

### Casos de uso relacionados

- UC04.

### Critérios de aceitação

- O sistema deverá listar os ambientes cadastrados;
- Cada ambiente deverá apresentar seu status de ocupação;
- Ambientes com atividades alocadas no horário consultado deverão ser classificados como ocupados;
- Ambientes sem atividades alocadas no horário consultado deverão ser classificados como livres.

---

## RF08 — Detalhes da infraestrutura

### Descrição

O sistema deverá permitir que professores consultem as informações técnicas de salas e laboratórios, incluindo a capacidade máxima e os equipamentos disponíveis.

### Perfis autorizados

- Professor.

### Prioridade

Importante.

### Dados necessários

- Identificação do ambiente;
- Capacidade máxima;
- Equipamentos disponíveis.

### Regras relacionadas

- RN01;
- RN05;
- RN06;
- RN17.

### Casos de uso relacionados

- UC10.

### Critérios de aceitação

- Somente professores deverão possuir acesso aos detalhes técnicos;
- O sistema deverá apresentar a capacidade máxima do ambiente;
- O sistema deverá apresentar os equipamentos disponíveis;
- Alunos não deverão possuir acesso a essas informações.

---

## RF09 — Grade de ocupação de espaços

### Descrição

O sistema deverá permitir que alunos e professores consultem a grade de ocupação de uma sala ou laboratório específico.

### Perfis autorizados

- Aluno;
- Professor.

### Prioridade

Importante.

### Dados necessários

- Identificação do ambiente;
- Dias da semana;
- Horários de ocupação;
- Disciplinas alocadas;
- Professores responsáveis.

### Regras relacionadas

- RN05;
- RN12;
- RN17.

### Casos de uso relacionados

- UC04;
- UC05.

### Critérios de aceitação

- O usuário deverá conseguir selecionar uma sala ou laboratório;
- O sistema deverá apresentar os horários de ocupação do ambiente;
- As disciplinas e os professores responsáveis deverão ser identificados;
- Os intervalos livres deverão ser diferenciados dos ocupados.

---

## RF10 — Localização e horário de docentes

### Descrição

O sistema deverá permitir a busca por professores, apresentando seus horários de aula, disciplinas ministradas e os respectivos locais de aula.

A localização deverá ser baseada nas alocações acadêmicas cadastradas no GINI, não representando rastreamento da localização física do professor.

### Perfis autorizados

- Aluno;
- Professor.

### Prioridade

Importante.

### Dados necessários

- Nome do professor;
- Disciplinas;
- Dias da semana;
- Horários de aula;
- Salas e laboratórios.

### Regras relacionadas

- RN05;
- RN17.

### Casos de uso relacionados

- UC06.

### Critérios de aceitação

- O usuário deverá conseguir pesquisar professores pelo nome;
- O sistema deverá apresentar os resultados correspondentes à pesquisa;
- O usuário deverá conseguir consultar os horários do professor selecionado;
- As disciplinas e os respectivos locais de aula deverão ser apresentados;
- Caso nenhum professor seja encontrado, o sistema deverá informar a ausência de resultados.

---

## RF11 — Alternância de tema

### Descrição

O sistema deverá permitir que alunos e professores alternem entre o tema claro e o tema escuro da aplicação.

### Perfis autorizados

- Aluno;
- Professor.

### Prioridade

Desejável — classificação proposta para validação pelo grupo.

### Dados necessários

- Preferência de tema do usuário.

### Regras relacionadas

Não possui regra de negócio específica.

### Casos de uso relacionados

- UC07.

### Critérios de aceitação

- O usuário deverá conseguir selecionar o tema claro ou escuro;
- A alteração deverá ser aplicada imediatamente;
- As telas e os componentes deverão respeitar a paleta de cores do tema selecionado;
- A alteração deverá preservar a consistência visual da aplicação.

