# Integração com a API

## 1. Introdução

Este documento apresenta a integração entre o frontend do Sistema de Gestão e Organização Acadêmica Mobile e a API responsável pela disponibilização das informações acadêmicas.

O aplicativo utiliza os serviços disponibilizados pela API para consultar e apresentar informações aos alunos e professores.

Os dados acadêmicos oficiais têm como origem o GINI, sistema externo responsável pela elaboração e manutenção dos horários acadêmicos.

Este documento aborda exclusivamente a integração realizada pelo frontend, sem detalhar a implementação interna do backend.

## 2. Comunicação com a API

A comunicação ocorre por meio de requisições HTTP utilizando a função `fetch`, disponibilizada no ambiente de execução do aplicativo.

As informações retornadas pela API são recebidas em formato JSON e processadas pelo frontend antes de serem apresentadas nas interfaces.

```mermaid
flowchart LR
    A[Aplicativo Mobile] -->|Requisição HTTP| B[API]
    B -->|Resposta JSON| A
```

## 3. Configuração da URL base

A URL base da API está definida no arquivo:

`src/services/api.ts`

Atualmente, o projeto utiliza a seguinte configuração:

```typescript
export const API_URL = "http://localhost:8080";
```

A constante `API_URL` é importada pelas telas e serviços responsáveis pelas requisições.

### 3.1. Execução local

Durante a execução no navegador, o endereço `localhost` poderá ser utilizado quando o backend estiver sendo executado na mesma máquina.

### 3.2. Execução em dispositivo físico

Para executar o aplicativo em um dispositivo físico utilizando Expo Go, será necessário configurar um endereço de rede acessível ao dispositivo.

Exemplo:

```typescript
export const API_URL = "http://192.168.0.100:8080";
```

O endereço apresentado é ilustrativo e deverá ser substituído pelo endereço IP da máquina que executa a API.

O dispositivo deverá possuir acesso à rede utilizada pelo servidor.

## 4. Organização da integração

| Arquivo | Responsabilidade |
| --- | --- |
| `src/services/api.ts` | Configuração da URL base. |
| `src/services/schedule.ts` | Consulta de horários, turmas, ofertas de disciplinas e blocos de horários. |
| `src/services/classrooms.ts` | Consulta de salas, recursos e ocupação dos ambientes. |
| `src/app/(auth)/chooseCourse.tsx` | Consulta dos cursos disponíveis. |
| `src/app/(auth)/periodSelectionScreen.tsx` | Consulta de informações do curso e das turmas disponíveis. |
| `src/app/(tabs)/professors.tsx` | Consulta de professores, disciplinas e vínculos acadêmicos. |
| `src/app/(tabs)/professorsdetalhe.tsx` | Consulta dos dados e horários de um professor específico. |

Parte das requisições está organizada em serviços reutilizáveis, enquanto outras são realizadas diretamente nas telas.

## 5. Estrutura das requisições

Exemplo de consulta de cursos:

```typescript
const response = await fetch(`${API_URL}/cursos`);

if (!response.ok) {
    throw new Error(`Erro na requisição: ${response.status}`);
}

const data = await response.json();
```

O fluxo consiste em:

1. Realizar a requisição;
2. Verificar o status da resposta;
3. Converter a resposta para JSON;
4. Processar os dados recebidos;
5. Atualizar o estado da interface;
6. Apresentar as informações ao usuário.

## 6. Paginação

Diversas consultas realizadas pelo aplicativo utilizam paginação.

Os parâmetros utilizados incluem:

| Parâmetro | Descrição |
| --- | --- |
| `page` | Número da página consultada, iniciando em zero. |
| `size` | Quantidade de registros solicitados por página. |

Exemplo:

```http
GET /professores?page=0&size=100
```

Os serviços e telas que percorrem todas as páginas utilizam principalmente os campos `content` e `totalPages` retornados pela API.

Exemplo ilustrativo de resposta:

```json
{
  "content": [],
  "totalPages": 1
}
```


## 7. Processamento das informações

Após o recebimento dos dados, o frontend realiza operações necessárias à apresentação das informações.

Entre essas operações estão:

- Filtragem dos dados;
- Ordenação dos registros;
- Organização dos horários por dia da semana;
- Verificação da correspondência entre curso e turma;
- Identificação das alocações acadêmicas vigentes;
- Identificação da ocupação dos ambientes;
- Transformação dos dados em estruturas utilizadas pelos componentes.

## 8. Cancelamento de requisições

Determinados serviços e telas utilizam `AbortController` e `AbortSignal` para permitir o cancelamento de requisições.

Esse mecanismo contribui para evitar atualizações indevidas das interfaces após o encerramento ou substituição de uma consulta.


## 9. Personalização da grade horária

As informações acadêmicas oficiais são recuperadas por meio da API.

Entretanto, as alterações realizadas na grade personalizada do aluno são processadas pelo frontend e persistidas localmente utilizando AsyncStorage.
A personalização não envia alterações para os registros acadêmicos oficiais.

## 10. Limitações atuais

- A URL base está configurada diretamente no código-fonte.
- A autenticação das credenciais ainda não está integrada à API.
- A consulta da próxima turma para transição acadêmica utiliza dados fictícios.
- A comunicação em ambiente de produção ainda deverá ser configurada e validada.
