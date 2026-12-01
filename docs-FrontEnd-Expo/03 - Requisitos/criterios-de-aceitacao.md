# Critérios de Aceitação

## Introdução

Este documento apresenta os critérios de aceitação dos requisitos funcionais do Sistema de Gestão e Organização Acadêmica Mobile.

Os critérios estabelecem as condições que deverão ser atendidas para que as funcionalidades sejam consideradas corretas.

Os cenários utilizam a estrutura BDD (Behavior-Driven Development):

- Dado: condição inicial;
- Quando: ação realizada;
- Então: resultado esperado;
- E: condição ou ação complementar.

---
## Observação sobre os critérios de autenticação

Os critérios de aceitação associados aos requisitos RF01, RF02, RF03 e RF04 representam cenários preliminares de cadastro, autenticação e recuperação de senha.

Esses critérios estão sujeitos a alterações e deverão ser revisados após a definição do fluxo definitivo de autenticação, prevista para 2027.

Os demais critérios permanecem válidos como referência para a avaliação das funcionalidades acadêmicas do aplicativo.

---

## CA-RF01 — Cadastro de aluno

### Cenário 1 — Cadastro válido

Dado que o aluno possui um e-mail institucional válido <br>
E não possui uma conta cadastrada <br>
Quando preencher todos os campos obrigatórios corretamente <br>
E confirmar o cadastro <br>
Então o sistema deverá registrar a conta do aluno <br>
E informar a conclusão do cadastro. <br>

### Cenário 2 — E-mail não institucional

Dado que o aluno está realizando seu cadastro <br>
Quando informar um e-mail que não pertence aos domínios institucionais autorizados <br>
Então o sistema deverá impedir o cadastro <br>
E informar que o e-mail é inválido. <br>

### Cenário 3 — E-mail já cadastrado

Dado que existe uma conta vinculada ao e-mail informado <br>
Quando o aluno tentar realizar um novo cadastro <br>
Então o sistema deverá impedir a criação de uma conta duplicada <br>
E informar o motivo ao usuário. <br>

### Cenário 4 — Campos obrigatórios não preenchidos

Dado que o aluno está preenchendo o formulário de cadastro<br>
Quando deixar um ou mais campos obrigatórios sem preenchimento<br>
E tentar confirmar o cadastro<br>
Então o sistema deverá impedir a conclusão<br>
E indicar os campos que precisam ser preenchidos.<br>

---

## CA-RF02 — Cadastro de professor

### Cenário 1 — Cadastro válido

Dado que o professor possui um e-mail institucional válido<br>
E não possui uma conta cadastrada<br>
Quando informar seu nome completo, e-mail institucional e senha<br>
E confirmar o cadastro<br>
Então o sistema deverá registrar a conta do professor<br>
E informar a conclusão do cadastro.<br>

### Cenário 2 — E-mail inválido

Dado que o professor está realizando seu cadastro<br>
Quando informar um e-mail que não atende às condições institucionais<br>
Então o sistema deverá impedir o cadastro<br>
E informar o problema ao usuário.<br>

### Cenário 3 — E-mail já cadastrado

Dado que existe uma conta vinculada ao e-mail informado<br>
Quando o professor tentar realizar um novo cadastro<br>
Então o sistema deverá impedir a criação de uma conta duplicada.<br>

### Cenário 4 — Campos obrigatórios não preenchidos

Dado que o professor está preenchendo o formulário de cadastro<br>
Quando deixar um campo obrigatório sem preenchimento<br>
E tentar confirmar o cadastro<br>
Então o sistema deverá impedir a conclusão<br>
E indicar os campos que precisam ser preenchidos.<br>

---

## CA-RF03 — Autenticação

### Cenário 1 — Autenticação válida

Dado que o usuário possui uma conta cadastrada<br>
Quando informar seu e-mail institucional e senha corretamente<br>
E confirmar o login<br>
Então o sistema deverá autenticar o usuário<br>
E disponibilizar as funcionalidades correspondentes ao seu perfil.<br>

### Cenário 2 — Credenciais inválidas

Dado que o usuário está na tela de login<br>
Quando informar um e-mail ou senha incorretos<br>
Então o sistema deverá impedir a autenticação<br>
E apresentar uma mensagem de erro<br>
E manter o usuário na tela de login.<br>

### Cenário 3 — Acesso sem autenticação

Dado que o usuário não está autenticado<br>
Quando tentar acessar uma funcionalidade acadêmica restrita<br>
Então o sistema deverá impedir o acesso.<br>

### Cenário 4 — Permissões por perfil

Dado que o usuário foi autenticado<br>
Quando acessar as funcionalidades do aplicativo<br>
Então o sistema deverá respeitar as permissões associadas ao seu perfil.<br>

---

## CA-RF04 — Recuperação de senha

### Cenário 1 — Solicitação de recuperação

Dado que o usuário possui uma conta cadastrada<br>
E esqueceu sua senha<br>
Quando selecionar a opção de recuperação de senha<br>
E informar seu e-mail institucional<br>
Então o sistema deverá disponibilizar o processo de recuperação definido.<br>

### Cenário 2 — Redefinição válida

Dado que o usuário iniciou um processo válido de recuperação<br>
Quando concluir a redefinição da senha<br>
Então o sistema deverá atualizar a credencial de acesso<br>
E permitir a autenticação utilizando a nova senha.<br>

### Cenário 3 — Redefinição não autorizada

Dado que uma solicitação de redefinição não possui autorização válida<br>
Quando ocorrer uma tentativa de alteração da senha<br>
Então o sistema deverá impedir a redefinição.<br>

---

## CA-RF05 — Visualização de horário individual

### Cenário 1 — Consulta de horário do aluno

Dado que o aluno está autenticado<br>
E possui vínculo acadêmico definido<br>
Quando acessar sua grade horária<br>
Então o sistema deverá apresentar as aulas correspondentes ao seu vínculo<br>
E considerar as personalizações existentes.<br>

### Cenário 2 — Consulta de horário do professor

Dado que o professor está autenticado<br>
E possui aulas atribuídas na programação acadêmica<br>
Quando acessar sua grade horária<br>
Então o sistema deverá apresentar as aulas atribuídas ao respectivo docente.<br>

### Cenário 3 — Visualização das informações de uma aula

Dado que o usuário está consultando sua grade horária<br>
Quando visualizar uma aula cadastrada<br>
Então o sistema deverá apresentar a disciplina<br>
E o horário de início e término<br>
E o professor responsável<br>
E o local da aula.<br>

### Cenário 4 — Horário sem aula

Dado que existe um intervalo sem disciplina alocada na grade horária<br>
Quando o usuário consultar sua programação<br>
Então o sistema deverá identificar o intervalo como "Aula vazia".<br>

### Cenário 5 — Consulta por dia

Dado que o usuário está visualizando sua grade horária<br>
Quando selecionar outro dia da semana<br>
Então o sistema deverá apresentar as aulas correspondentes ao dia selecionado.<br>

---

## CA-RF06 — Personalização de horário do aluno

### Cenário 1 — Inclusão de disciplina sem conflito

Dado que o aluno está autenticado<br>
E possui uma grade horária individual<br>
E existe uma oferta de disciplina em dependência<br>
Quando selecionar uma disciplina cujo horário não apresenta conflito<br>
E confirmar sua inclusão<br>
Então o sistema deverá adicionar a disciplina à grade personalizada.<br>

### Cenário 2 — Inclusão de disciplina com conflito

Dado que o aluno possui uma disciplina em determinado dia e horário<br>
Quando tentar incluir outra disciplina com intervalo sobreposto<br>
Então o sistema deverá identificar o conflito<br>
E informar o problema ao aluno<br>
E impedir que a grade permaneça com horários sobrepostos.<br>

### Cenário 3 — Remoção de disciplina

Dado que o aluno possui uma disciplina em sua grade pessoal<br>
Quando solicitar a remoção dessa disciplina<br>
Então o sistema deverá removê-la da programação individual<br>
E atualizar a grade personalizada.<br>

### Cenário 4 — Preservação dos horários oficiais

Dado que o aluno está personalizando sua grade horária<br>
Quando adicionar ou remover uma disciplina<br>
Então somente sua grade individual deverá ser alterada<br>
E os dados acadêmicos oficiais provenientes do GINI deverão permanecer inalterados.<br>

### Cenário 5 — Tentativa de personalização por professor

Dado que o usuário está autenticado com perfil de professor<br>
Quando tentar acessar as funcionalidades de personalização destinadas aos alunos<br>
Então o sistema deverá impedir o acesso.<br>

### Cenário 6 — Personalização sem matrícula oficial

Dado que o aluno selecionou uma disciplina em dependência<br>
Quando concluir sua inclusão na grade personalizada<br>
Então a disciplina deverá ser adicionada somente à programação pessoal<br>
E nenhuma matrícula acadêmica oficial deverá ser realizada.<br>

---

## CA-RF07 — Status de salas e laboratórios

### Cenário 1 — Consulta dos ambientes

Dado que o usuário está autenticado<br>
E existem salas e laboratórios cadastrados<br>
Quando acessar a funcionalidade de consulta de ambientes<br>
Então o sistema deverá apresentar os ambientes disponíveis para consulta<br>
E seus respectivos status de ocupação.<br>

### Cenário 2 — Ambiente ocupado

Dado que existe uma atividade alocada em determinado ambiente<br>
E o horário atual está dentro do período de ocupação<br>
Quando o usuário consultar o ambiente<br>
Então o sistema deverá apresentar o status "Ocupado".<br>

### Cenário 3 — Ambiente livre

Dado que não existe atividade alocada em determinado ambiente no horário atual<br>
Quando o usuário consultar o ambiente<br>
Então o sistema deverá apresentar o status "Livre".<br>

---

## CA-RF08 — Detalhes da infraestrutura

### Cenário 1 — Consulta realizada por professor

Dado que o usuário está autenticado com perfil de professor<br>
E existem informações técnicas cadastradas para determinado ambiente<br>
Quando selecionar uma sala ou laboratório<br>
E acessar seus detalhes<br>
Então o sistema deverá apresentar a capacidade máxima<br>
E os equipamentos disponíveis no ambiente.<br>

### Cenário 2 — Tentativa de acesso por aluno

Dado que o usuário está autenticado com perfil de aluno<br>
Quando tentar acessar os detalhes técnicos de uma sala ou laboratório<br>
Então o sistema deverá impedir o acesso às informações restritas.<br>

---

## CA-RF09 — Grade de ocupação de espaços

### Cenário 1 — Consulta da grade de ocupação

Dado que o usuário está autenticado<br>
E existe uma sala ou laboratório cadastrado<br>
Quando selecionar o ambiente<br>
Então o sistema deverá apresentar sua programação de ocupação.<br>

### Cenário 2 — Visualização de horário ocupado

Dado que uma atividade está alocada no ambiente selecionado<br>
Quando o usuário consultar o respectivo intervalo de horário<br>
Então o sistema deverá apresentar a disciplina<br>
E o professor responsável<br>
E o período de ocupação.<br>

### Cenário 3 — Visualização de horário livre

Dado que existe um intervalo sem atividade alocada no ambiente selecionado<br>
Quando o usuário consultar a grade de ocupação<br>
Então o sistema deverá identificar o intervalo como livre.<br>

---

## CA-RF10 — Localização e horário de docentes

### Cenário 1 — Pesquisa de professor existente

Dado que existem professores cadastrados nas informações acadêmicas<br>
Quando o usuário pesquisar pelo nome de um professor<br>
Então o sistema deverá apresentar os resultados correspondentes à pesquisa.<br>

### Cenário 2 — Professor não encontrado

Dado que nenhum professor corresponde ao termo pesquisado<br>
Quando o usuário realizar a pesquisa<br>
Então o sistema deverá informar que nenhum registro foi encontrado.<br>

### Cenário 3 — Consulta dos horários do professor

Dado que o usuário selecionou um professor<br>
Quando acessar suas informações acadêmicas<br>
Então o sistema deverá apresentar suas disciplinas<br>
E seus respectivos horários de aula<br>
E as salas ou laboratórios associados às aulas.<br>

---

## CA-RF11 — Alternância de tema

### Cenário 1 — Ativação do tema escuro

Dado que o aplicativo está utilizando o tema claro<br>
Quando o usuário ativar a opção de modo escuro<br>
Então o sistema deverá aplicar a paleta de cores do tema escuro<br>
E atualizar a aparência das telas e componentes.<br>

### Cenário 2 — Ativação do tema claro

Dado que o aplicativo está utilizando o tema escuro<br>
Quando o usuário desativar a opção de modo escuro<br>
Então o sistema deverá aplicar a paleta de cores do tema claro<br>
E atualizar a aparência das telas e componentes.<br>

### Cenário 3 — Consistência visual

Dado que o usuário selecionou um tema<br>
Quando navegar entre as telas do aplicativo<br>
Então as interfaces deverão respeitar o tema selecionado<br>
E manter os padrões definidos no Design System.<br>

---

## Rastreabilidade

| Critério de aceitação | Requisito funcional | Caso de uso |
| --- | --- | --- |
| CA-RF01 | RF01 | UC01 |
| CA-RF02 | RF02 | UC01 |
| CA-RF03 | RF03 | UC02 |
| CA-RF04 | RF04 | A definir |
| CA-RF05 | RF05 | UC03 |
| CA-RF06 | RF06 | UC08, UC09 |
| CA-RF07 | RF07 | UC04 |
| CA-RF08 | RF08 | UC10 |
| CA-RF09 | RF09 | UC05 |
| CA-RF10 | RF10 | UC06 |
| CA-RF11 | RF11 | UC07 |

