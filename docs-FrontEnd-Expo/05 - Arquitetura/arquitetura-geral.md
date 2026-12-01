# Arquitetura Geral

## 1. Introdução

Este documento apresenta a arquitetura do frontend do Sistema de Gestão e Organização Acadêmica Mobile, desenvolvido para alunos e professores da Fatec Dom Amaury Castanho.

O aplicativo é responsável pela apresentação das informações acadêmicas, interação com os usuários, navegação entre telas, consumo da API e gerenciamento das informações armazenadas localmente.

Os dados acadêmicos oficiais são provenientes do GINI, sistema externo responsável pela elaboração e manutenção dos horários acadêmicos.

A arquitetura interna do backend e do GINI não faz parte do escopo deste documento.

## 2. Modelo arquitetural

O aplicativo segue uma arquitetura cliente-servidor, na qual o frontend é responsável pela interação com o usuário e pelo consumo dos serviços disponibilizados pela API.

Internamente, o código é organizado em módulos com diferentes responsabilidades, separando interfaces, componentes reutilizáveis, serviços e configurações de tema.

Essa organização contribui para:

- Separação de responsabilidades;
- Reutilização de componentes;
- Facilidade de manutenção;
- Padronização das interfaces;
- Organização do código-fonte;
- Evolução das funcionalidades.

## 3. Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| React | Construção das interfaces e gerenciamento de estado. |
| React Native | Desenvolvimento das interfaces mobile. |
| Expo | Ambiente de desenvolvimento e execução do aplicativo. |
| TypeScript | Tipagem estática e organização do código. |
| Expo Router | Navegação baseada na estrutura de arquivos. |
| NativeWind | Estilização dos componentes por classes utilitárias. |
| Tailwind CSS | Definição de estilos utilitários. |
| Lucide React Native | Utilização de ícones nas interfaces. |
| Expo Vector Icons | Biblioteca complementar de ícones. |
| AsyncStorage | Persistência de informações no dispositivo. |
| React Context API | Compartilhamento das configurações de tema. |
| Fetch API | Comunicação HTTP com a API. |
| React Native Reanimated | Recursos de animação das interfaces. |
| ESLint | Análise estática e padronização do código. |
| Vitest | Ferramenta configurada para testes automatizados. |

## 4. Organização arquitetural

A arquitetura interna do frontend é organizada de acordo com as responsabilidades de seus módulos.

### 4.1. Camada de apresentação

Responsável pela interação direta com os usuários.

Está localizada principalmente nos diretórios:

- `src/app/`;
- `src/components/`.

Suas responsabilidades incluem:

- Apresentação das informações acadêmicas;
- Captura das interações dos usuários;
- Exibição de formulários;
- Exibição de mensagens de erro;
- Apresentação dos estados de carregamento;
- Organização das interfaces;
- Navegação entre funcionalidades.

As telas utilizam componentes reutilizáveis para manter a consistência visual do aplicativo.

### 4.2. Navegação

A navegação é gerenciada pelo Expo Router, que utiliza a estrutura de arquivos para definir as rotas da aplicação.

O diretório `src/app/` contém os grupos de rotas e os arquivos responsáveis pela navegação.

Os principais grupos são:

- `(auth)`: telas de acesso, cadastro e identificação acadêmica;
- `(tabs)`: principais funcionalidades do aplicativo;
- `classdetails`: detalhes de salas e laboratórios;
- `settings`: telas complementares de configurações.

A navegação principal utiliza uma barra inferior com cinco destinos:

- Início;
- Matérias;
- Salas;
- Professores;
- Configurações.

Os arquivos `_layout.tsx` são responsáveis pela configuração dos layouts e da estrutura de navegação.

### 4.3. Componentes reutilizáveis

O diretório `src/components/` reúne componentes utilizados em diferentes telas.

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
- PasswordStrength.

A utilização desses componentes contribui para a padronização visual e evita a duplicação de código.

### 4.4. Serviços e processamento de dados

O diretório `src/services/` concentra serviços e funções auxiliares utilizados pelas telas.

| Arquivo | Responsabilidade |
| --- | --- |
| `api.ts` | Definição da URL base da API. |
| `schedule.ts` | Consulta, filtragem e transformação dos dados de horários acadêmicos. |
| `classrooms.ts` | Consulta de ambientes, recursos e alocações acadêmicas. |
| `personalSchedule.ts` | Personalização da grade e verificação de conflitos de horários. |
| `userProfile.ts` | Armazenamento, recuperação e remoção do perfil do usuário. |
| `validation.ts` | Validação de e-mail e avaliação da força da senha. |
| `yearTransition.ts` | Gerenciamento da sugestão de transição acadêmica. |

Algumas telas também realizam requisições diretamente utilizando a URL base definida em `api.ts`, como as telas de consulta de professores e seleção acadêmica.

Os serviços do frontend não substituem as responsabilidades do backend.

### 4.5. Gerenciamento de estado

O aplicativo utiliza recursos do React para controlar os estados das interfaces.

Entre os recursos utilizados estão:

- `useState`;
- `useEffect`;
- `useMemo`;
- `useCallback`;
- `useRef`;
- Context API.

Esses recursos são utilizados para controlar:

- Dados apresentados nas telas;
- Estados de carregamento;
- Mensagens de erro;
- Campos de formulários;
- Seleções realizadas pelo usuário;
- Preferências visuais;
- Atualização das interfaces.

O gerenciamento global de tema é realizado por meio do `ThemeContext`.

### 4.6. Armazenamento local

O aplicativo utiliza AsyncStorage para persistir determinadas informações no dispositivo.

Entre as informações armazenadas estão:

- Perfil selecionado pelo usuário;
- Curso e turma selecionados;
- Referências das personalizações da grade horária;
- Informações relacionadas à recusa da sugestão de transição acadêmica.

A grade personalizada utiliza referências aos registros de origem, permitindo que as informações de professores, salas e horários sejam novamente recuperadas da API.

O armazenamento local não substitui a base de dados acadêmica oficial.

### 4.7. Gerenciamento de temas

O gerenciamento dos temas está localizado em `src/theme/`.

O arquivo `ThemeContext.tsx` disponibiliza o `ThemeProvider` e o hook `useAppTheme`.

O contexto permite:

- Identificar o tema atual;
- Alternar entre tema claro e escuro;
- Disponibilizar as cores do tema;
- Compartilhar as configurações visuais entre as telas.

O tema inicial considera a preferência do sistema operacional.

Na implementação atual, o tema é mantido no estado do contexto, não sendo identificada persistência dessa preferência no AsyncStorage.

## 5. Comunicação com a API

A comunicação entre o aplicativo e o backend ocorre por meio de requisições HTTP utilizando a função `fetch`.

A URL base é definida no arquivo:

`src/services/api.ts`

Na configuração atual de desenvolvimento:

```ts
export const API_URL = "http://localhost:8080";
```

O aplicativo utiliza os dados retornados pela API para disponibilizar informações acadêmicas.

Entre as informações consultadas estão:

- Cursos;
- Turmas;
- Professores;
- Disciplinas;
- Horários;
- Salas e laboratórios;
- Recursos dos ambientes;
- Alocações acadêmicas.

Os serviços também realizam operações de filtragem, ordenação e transformação dos dados recebidos, adequando as informações às necessidades das interfaces.

A configuração com `localhost` é destinada ao ambiente local. Para execução em um dispositivo físico, deverá ser utilizado um endereço acessível ao dispositivo.

A documentação detalhada das requisições e dos endpoints consumidos será apresentada na seção de integração com a API.

## 6. Fluxo de processamento das informações

```mermaid
flowchart TD
    A[Aluno ou Professor] --> B[Tela do aplicativo]
    B --> C[Serviço ou requisição da tela]
    C --> D[API]
    D --> E[Resposta JSON]
    E --> F[Processamento dos dados]
    F --> G[Atualização do estado]
    G --> H[Exibição das informações]
```

## 7. Separação de responsabilidades

| Responsabilidade | Frontend Mobile | Backend e sistemas externos |
| --- | --- | --- |
| Apresentação das interfaces | Sim | Não |
| Navegação entre telas | Sim | Não |
| Validação inicial de formulários | Sim | Não se limita ao frontend |
| Consumo dos dados acadêmicos | Sim | Disponibilização dos dados |
| Personalização local da grade | Sim | Não identificada na implementação atual |
| Gerenciamento de tema | Sim | Não |
| Persistência local | Sim | Não |
| Autenticação segura das credenciais | Consumo do serviço | Validação pelo servidor |
| Gestão dos horários acadêmicos oficiais | Não | GINI |
| Modelagem e manutenção do banco de dados | Não | Fora do escopo do frontend |
