# Protótipo Mobile
 - [Link do figma](https://www.figma.com/proto/QczdQzOlfUyhrT4cHl0oUm/APP-Hor%C3%A1rios---Fatec?node-id=1-2&p=f&t=Fjoa67C9DvUKfnBt-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=98%3A293).
## Introdução

Este documento apresenta o protótipo de alta fidelidade do Sistema de Gestão e Organização Acadêmica Mobile da Fatec Dom Amaury Castanho.

O protótipo foi desenvolvido utilizando o Figma, com o objetivo de representar a identidade visual, a disposição dos elementos, as funcionalidades e os principais fluxos de navegação do aplicativo.

As interfaces foram planejadas considerando as necessidades dos dois perfis de usuário: Aluno e Professor.

## 1. Objetivos da prototipação

- Definir a organização visual das interfaces;
- Representar as funcionalidades previstas para o aplicativo;
- Validar os fluxos de navegação;
- Facilitar a identificação de melhorias de usabilidade;
- Orientar o desenvolvimento das interfaces mobile;
- Manter a consistência visual entre telas e componentes.

## 2. Ferramenta utilizada

| Informação | Descrição |
| --- | --- |
| Ferramenta | Figma |
| Tipo de protótipo | Alta fidelidade |
| Plataforma | Mobile |
| Público-alvo | Alunos e professores |
| Instituição | Fatec Dom Amaury Castanho |

---

## 3. Autenticação e identificação do usuário

### 3.1. Tela de boas-vindas

A tela de boas-vindas apresenta a proposta do aplicativo e permite que o usuário selecione seu perfil de acesso.

As opções disponíveis são:

- Sou Aluno;
- Sou Professor.

A seleção do perfil orienta o fluxo de acesso e as funcionalidades disponibilizadas ao usuário.

<p align="center">
  <img src="../assets/prototipo/boas-vindas.png" alt="Tela de boas-vindas" width="260">
</p>

<p align="center">
  <em>Figura 1 — Tela de boas-vindas e seleção de perfil.</em>
</p>

### 3.2. Login e cadastro

A tela de login permite que o usuário informe seu e-mail institucional e senha para acessar o aplicativo.

A tela de cadastro permite a criação de uma nova conta, apresentando os campos de e-mail, senha e confirmação de senha.

A tela de login também disponibiliza uma opção para recuperação de senha.

<p align="center">
  <img src="../assets/prototipo/login.png" alt="Tela de login" width="250">
  <img src="../assets/prototipo/cadastro.png" alt="Tela de cadastro" width="250">
</p>

<p align="center">
  <em>Figura 2 — Telas de login e cadastro, respectivamente.</em>
</p>

**Requisitos relacionados:** RF01, RF02, RF03 e RF04.

**Casos de uso relacionados:** UC01 e UC02.

> As interfaces de cadastro, login e recuperação de senha representam a proposta visual inicial do aplicativo. Essas interfaces poderão sofrer alterações após a definição do fluxo definitivo de autenticação em 2027.
---

## 4. Identificação acadêmica do aluno

### 4.1. Seleção de curso e período

As telas de seleção acadêmica permitem que o aluno informe o curso e o período em que está matriculado.

A tela de seleção de curso apresenta uma listagem dos cursos, acompanhada de um campo de pesquisa.

A tela de seleção de período apresenta as opções correspondentes aos períodos acadêmicos.

Essas informações auxiliam na identificação da grade horária correspondente ao vínculo acadêmico do aluno.

<p align="center">
  <img src="../assets/prototipo/escolher-curso.png" alt="Seleção de curso" width="250">
  <img src="../assets/prototipo/escolher-curso-1.png" alt="Seleção de período" width="250">
</p>

<p align="center">
  <em>Figura 3 — Seleção de curso e período acadêmico.</em>
</p>

**Requisitos relacionados:** RF01 e RF05.

**Regras de negócio relacionadas:** RN04 e RN07.

---

## 5. Tela principal

### 5.1. Home

A tela principal apresenta uma saudação ao usuário e um resumo de sua programação acadêmica.

O componente de horários permite consultar rapidamente as aulas, apresentando:

- Nome da disciplina;
- Horário de início e término;
- Professor responsável;
- Sala ou laboratório.

A opção "Ver todas as aulas" direciona o usuário à visualização completa da grade horária.

<p align="center">
  <img src="../assets/prototipo/home.png" alt="Tela principal" width="260">
</p>

<p align="center">
  <em>Figura 4 — Tela principal do aplicativo.</em>
</p>

**Requisito relacionado:** RF05.

**Caso de uso relacionado:** UC03.

---

## 6. Consulta e personalização da grade horária

### 6.1. Consulta de horários

A tela de horários apresenta a programação acadêmica individual do usuário, organizada por dias da semana.

As informações são apresentadas em cartões contendo os horários, as disciplinas, os professores responsáveis e os respectivos locais de aula.

A interface também apresenta controles para navegação entre os dias da semana.

<p align="center">
  <img src="../assets/prototipo/horarios.png" alt="Tela de horários" width="260">
</p>

<p align="center">
  <em>Figura 5 — Consulta da grade horária individual.</em>
</p>

**Requisito relacionado:** RF05.

**Caso de uso relacionado:** UC03.

### 6.2. Inclusão de disciplinas

A funcionalidade de inclusão de disciplinas permite que o aluno personalize sua grade horária individual.

O protótipo apresenta um modal contendo:

- Seleção da disciplina;
- Seleção do dia da semana;
- Seleção do horário da aula;
- Botão de confirmação da inclusão.

A inclusão deverá respeitar a verificação obrigatória de conflitos de horários, conforme as regras de negócio.

<p align="center">
  <img src="../assets/prototipo/horarios-escolha.png" alt="Inclusão de disciplina na grade" width="260">
</p>

<p align="center">
  <em>Figura 6 — Modal de inclusão de disciplina.</em>
</p>

**Requisito relacionado:** RF06.

**Casos de uso relacionados:** UC08 e UC09.

**Regras de negócio relacionadas:** RN08, RN09 e RN10.

### 6.3. Remoção de disciplinas

A remoção de disciplinas permite que o aluno retire uma matéria de sua grade horária pessoal.

Antes da remoção, o aplicativo deverá apresentar uma confirmação, evitando alterações acidentais.

As alterações realizadas não deverão modificar a programação acadêmica oficial proveniente do GINI.

<p align="center">
  <img src="../assets/prototipo/modal-adicionar-materia.png" alt="Confirmação de remoção de disciplina" width="320">
</p>

<p align="center">
  <em>Figura 7 — Modal de confirmação de remoção de disciplina.</em>
</p>

**Requisito relacionado:** RF06.

**Regras de negócio relacionadas:** RN08 e RN10.

---

## 7. Consulta de professores

### 7.1. Listagem de professores

A tela de professores apresenta a listagem dos docentes e disponibiliza recursos de pesquisa e acesso aos seus horários.

Os cartões apresentam informações de identificação do professor e uma opção para consultar sua programação acadêmica.

### 7.2. Detalhes do professor

A tela de detalhes apresenta os horários de aula do professor selecionado, organizados por dias da semana.

Entre as informações apresentadas estão:

- Identificação do professor;
- Disciplinas ministradas;
- Turmas;
- Horários de início e término;
- Locais de aula.

A localização apresentada é baseada nos horários acadêmicos cadastrados, não representando rastreamento físico do professor.

<p align="center">
  <img src="../assets/prototipo/professores.png" alt="Listagem de professores" width="250">
  <img src="../assets/prototipo/profeessores-detalhes.png" alt="Detalhes do professor" width="250">
</p>

<p align="center">
  <em>Figura 8 — Listagem de professores e consulta de horários do docente.</em>
</p>

**Requisito relacionado:** RF10.

**Caso de uso relacionado:** UC06.

---

## 8. Consulta de salas e laboratórios

### 8.1. Listagem de ambientes

A tela de salas e laboratórios permite consultar os espaços físicos da instituição e seus respectivos status de ocupação.

A interface utiliza indicadores visuais para distinguir os ambientes livres dos ambientes ocupados.

Também apresenta um campo de pesquisa e um controle de filtragem.

### 8.2. Detalhes do ambiente

A tela de detalhes apresenta informações específicas sobre a sala ou laboratório selecionado.

Entre as informações representadas no protótipo estão:

- Identificação do ambiente;
- Status de ocupação;
- Prédio e andar;
- Programação de ocupação;
- Disciplinas alocadas;
- Professores responsáveis;
- Equipamentos disponíveis.

Conforme a RN01, as informações técnicas de infraestrutura deverão estar disponíveis exclusivamente para usuários com perfil de professor.

<p align="center">
  <img src="../assets/prototipo/salas.png" alt="Listagem de salas e laboratórios" width="250">
  <img src="../assets/prototipo/sala-detalhe.png" alt="Detalhes de uma sala ou laboratório" width="250">
</p>

<p align="center">
  <em>Figura 9 — Consulta de ambientes e detalhes de infraestrutura.</em>
</p>

**Requisitos relacionados:** RF07, RF08 e RF09.

**Casos de uso relacionados:** UC04, UC05 e UC10.

**Regras de negócio relacionadas:** RN01 e RN12.

---

## 9. Configurações

A tela de configurações reúne opções relacionadas à conta, às preferências visuais e às informações gerais do aplicativo.

O protótipo apresenta as seguintes opções:

- Alterar senha;
- Relatar problema;
- Ativar ou desativar o modo escuro;
- Sair da conta;
- Sobre;
- Privacidade e segurança;
- Termos de uso.

<p align="center">
  <img src="../assets/prototipo/configuracoess.png" alt="Tela de configurações" width="260">
</p>

<p align="center">
  <em>Figura 10 — Tela de configurações do aplicativo.</em>
</p>

**Requisito relacionado:** RF11.

**Caso de uso relacionado:** UC07.

As demais opções representadas nesta tela deverão ser avaliadas em relação aos requisitos e ao escopo vigente do projeto.

---

## 10. Componentes visuais

### 10.1. Barra de navegação inferior

A barra de navegação inferior permite acessar as principais áreas do aplicativo.

Os destinos representados são:

- Tela inicial;
- Matérias;
- Salas;
- Professores;
- Configurações.

O item selecionado apresenta um destaque visual, permitindo identificar a seção atual.

<p align="center">
  <img src="../assets/prototipo/navegacao.png" alt="Barra de navegação inferior" width="350">
</p>

<p align="center">
  <em>Figura 11 — Componente de navegação inferior.</em>
</p>

### 10.2. Componente de consulta de horários

O componente de consulta de horários apresenta um resumo das aulas do usuário.

As informações são organizadas em cartões, permitindo identificar rapidamente a disciplina, o professor, o horário e o local da aula.

<p align="center">
  <img src="../assets/prototipo/consulta-horarios.png" alt="Componente de consulta de horários" width="350">
</p>

<p align="center">
  <em>Figura 12 — Componente de consulta de horários.</em>
</p>

---

## 11. Rastreabilidade das telas

| Tela ou componente | Requisito funcional | Caso de uso |
| --- | --- | --- |
| Boas-vindas | RF03 | UC02 |
| Login | RF03 | UC02 |
| Cadastro | RF01, RF02 | UC01 |
| Seleção de curso | RF01, RF05 | UC01, UC03 |
| Seleção de período | RF05 | UC03 |
| Tela principal | RF05 | UC03 |
| Horários | RF05 | UC03 |
| Inclusão de disciplina | RF06 | UC08, UC09 |
| Remoção de disciplina | RF06 | UC08 |
| Listagem de professores | RF10 | UC06 |
| Detalhes do professor | RF10 | UC06 |
| Listagem de salas e laboratórios | RF07 | UC04 |
| Detalhes do ambiente | RF08, RF09 | UC05, UC10 |
| Configurações | RF11 | UC07 |
| Componente de consulta de horários | RF05 | UC03 |
| Barra de navegação inferior | Transversal | Múltiplos casos de uso |

---

## 12. Considerações sobre o protótipo

O protótipo representa a proposta visual do aplicativo e serve como referência para o desenvolvimento das interfaces mobile.

As informações acadêmicas utilizadas na aplicação deverão ser provenientes do GINI, sistema externo responsável pela elaboração e manutenção dos horários acadêmicos oficiais.

Os dados apresentados nas telas possuem finalidade ilustrativa e não representam necessariamente informações acadêmicas reais ou atualizadas.

A representação de uma funcionalidade no protótipo não garante que ela esteja implementada ou aprovada no escopo vigente do projeto.



