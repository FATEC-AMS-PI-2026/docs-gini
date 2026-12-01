# Diagrama de Componentes

## 1. Introdução

Este documento apresenta os principais componentes arquiteturais do frontend do Sistema de Gestão e Organização Acadêmica Mobile.

O diagrama representa a organização dos módulos internos, suas responsabilidades e as dependências existentes entre navegação, telas, componentes reutilizáveis, serviços, gerenciamento de temas e armazenamento local.

A API é representada como uma dependência externa, sem detalhamento de sua implementação.

## 2. Diagrama de componentes

O diagrama a seguir representa a organização interna do frontend Mobile, destacando seus principais componentes e relacionamentos.

<p align="center">
  <img src="../assets/diagrama%20de%20componentes.png" alt="Diagrama de componentes do frontend Mobile" width="800">
</p>

<p align="center">
  <em>Figura 1 — Diagrama de componentes do frontend Mobile. Fonte: elaboração própria.</em>
</p>

## 3. Descrição dos componentes

### 3.1. Expo Router

**Localização:** `src/app/`

Responsável pelo gerenciamento da navegação, pela organização das rotas e pela definição dos layouts do aplicativo.

O Expo Router utiliza a estrutura de arquivos e diretórios para definir as rotas disponíveis, permitindo a organização das telas em grupos de navegação.

O layout principal também disponibiliza o contexto de tema para as interfaces.

### 3.2. Telas

**Localização:** `src/app/`

Responsáveis pela apresentação das informações acadêmicas e pela interação direta com os usuários.

As telas utilizam os componentes reutilizáveis, os serviços, o armazenamento local e o contexto de tema para disponibilizar as funcionalidades do aplicativo.

| Grupo | Responsabilidade |
| --- | --- |
| `(auth)` | Seleção de perfil, login, cadastro e identificação acadêmica. |
| `(tabs)` | Consulta de horários, professores, salas e configurações principais. |
| `classdetails` | Consulta detalhada de salas e laboratórios. |
| `settings` | Telas complementares de configurações. |

### 3.3. Componentes reutilizáveis

**Localização:** `src/components/`

Responsáveis por fornecer elementos visuais compartilhados entre as telas do aplicativo, contribuindo para a consistência das interfaces e a reutilização de código.

Entre os componentes existentes estão:

- Button;
- Input;
- Text;
- Card;
- Badge;
- SearchBar;
- ScheduleItem;
- Switch;
- Tabs;
- Accordion;
- PasswordStrength;
- BottomMenu;
- YearTransitionModal.

Esses componentes contribuem para a padronização visual do aplicativo, respeitando as definições do Design System.

A navegação inferior das telas principais é configurada por meio do componente `Tabs` do Expo Router.

### 3.4. Serviços

**Localização:** `src/services/`

Responsáveis pela comunicação com a API, pelo processamento das informações acadêmicas, pelas validações locais e pelo gerenciamento de determinadas informações armazenadas no dispositivo.

| Serviço | Responsabilidade |
| --- | --- |
| `api.ts` | Centralizar a URL base utilizada nas requisições HTTP. |
| `schedule.ts` | Recuperar, filtrar, ordenar e transformar os dados de horários acadêmicos. |
| `personalSchedule.ts` | Processar as personalizações da grade individual e verificar conflitos de horários. |
| `classrooms.ts` | Consultar salas, laboratórios, recursos e alocações acadêmicas. |
| `userProfile.ts` | Gerenciar o armazenamento, a recuperação e a remoção do perfil do usuário. |
| `validation.ts` | Validar o formato do e-mail e avaliar a força da senha. |
| `yearTransition.ts` | Gerenciar a sugestão de transição acadêmica do aluno. |

Os serviços permitem separar parte do processamento dos dados da camada de apresentação, contribuindo para a organização e manutenção do código.

O arquivo `api.ts` é responsável exclusivamente pela configuração da URL base, não executando diretamente as requisições.


### 3.5. AsyncStorage

**Tecnologia:** `@react-native-async-storage/async-storage`

Responsável pela persistência local das informações utilizadas pelo aplicativo.

O armazenamento local é acessado tanto pelas telas quanto por determinados serviços.

Entre as informações armazenadas estão:

- Perfil selecionado pelo usuário;
- Curso e turma selecionados;
- Referências das personalizações da grade horária;
- Informações relacionadas à transição acadêmica.

As personalizações da grade são armazenadas por meio de referências aos registros acadêmicos, permitindo que as informações oficiais sejam recuperadas novamente da API.

O AsyncStorage não substitui o banco de dados oficial e não modifica os registros acadêmicos provenientes do GINI.

### 3.6. ThemeContext

**Localização:** `src/theme/ThemeContext.tsx`

Responsável pelo gerenciamento e compartilhamento das configurações de tema do aplicativo.

Utiliza a Context API do React para disponibilizar as preferências visuais e as paletas de cores para as telas e componentes.

Entre suas responsabilidades estão:

- Identificar o tema atual;
- Disponibilizar as cores correspondentes ao tema;
- Permitir a alternância entre os temas claro e escuro;
- Compartilhar as configurações visuais entre as interfaces.

O `ThemeProvider` disponibiliza o contexto para a aplicação, enquanto o hook `useAppTheme` permite acessar suas informações.

### 3.7. API — Dependência externa

A API é responsável por disponibilizar os dados acadêmicos consumidos pelo aplicativo.

A comunicação ocorre por meio de requisições HTTP, utilizando a função `fetch`, com recebimento de dados em formato JSON.

Entre as informações consumidas estão:

- Cursos;
- Turmas;
- Disciplinas;
- Professores;
- Horários acadêmicos;
- Salas e laboratórios;
- Recursos dos ambientes;
- Alocações acadêmicas.

A API está representada fora da delimitação do frontend, pois sua implementação não pertence ao escopo desta documentação.

Os dados acadêmicos oficiais têm como origem o GINI, sistema externo responsável pela elaboração e manutenção dos horários acadêmicos.

## 4. Relacionamento entre os componentes

As conexões representadas no diagrama demonstram as principais dependências entre os componentes do frontend.

| Origem | Destino | Relacionamento |
| --- | --- | --- |
| Expo Router | Telas | Organização das rotas, layouts e navegação. |
| Telas | Componentes reutilizáveis | Composição e padronização das interfaces. |
| Telas | Serviços | Consulta, validação e processamento de informações. |
| Telas | AsyncStorage | Armazenamento e recuperação de informações locais. |
| Telas | ThemeContext | Acesso às configurações de tema. |
| Serviços | AsyncStorage | Gerenciamento de informações persistidas no dispositivo. |
| Serviços | API | Comunicação HTTP e consumo de dados acadêmicos. |

O diagrama apresenta uma visão simplificada da arquitetura. Algumas telas também realizam requisições diretamente à API, e componentes reutilizáveis podem consumir as informações disponibilizadas pelo ThemeContext.

## 5. Dependências tecnológicas

| Dependência | Finalidade |
| --- | --- |
| Expo Router | Gerenciamento da navegação. |
| React Native | Desenvolvimento das interfaces mobile. |
| React Context API | Compartilhamento das configurações de tema. |
| AsyncStorage | Persistência de informações locais. |
| API | Disponibilização dos dados acadêmicos consumidos pelo aplicativo. |
