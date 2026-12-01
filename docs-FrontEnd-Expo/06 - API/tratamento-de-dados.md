# Tratamento de Erros

## 1. Introdução

Este documento apresenta os mecanismos utilizados pelo frontend para identificar e tratar erros relacionados às requisições HTTP, ao armazenamento local, à validação de dados e à interação com os usuários.

O tratamento de erros busca evitar a interrupção inesperada das funcionalidades e fornecer informações que auxiliem o usuário na resolução dos problemas.

## 2. Categorias de erros

| Categoria | Descrição |
| --- | --- |
| Erros de validação | Dados obrigatórios ausentes ou informações em formato inválido. |
| Erros de comunicação | Falhas durante a comunicação com a API. |
| Erros HTTP | Respostas da API com códigos de status que indicam falhas. |
| Erros de armazenamento | Falhas durante a leitura ou gravação de informações locais. |
| Erros de seleção acadêmica | Informações de curso ou turma ausentes, inválidas ou incompatíveis. |
| Conflitos de horários | Sobreposição de aulas durante a personalização da grade. |
| Erros inesperados | Falhas não identificadas pelas demais categorias. |

## 3. Tratamento de requisições

As requisições realizadas pelo frontend utilizam mecanismos de tratamento de exceções, principalmente por meio de `try`, `catch` e da verificação de `response.ok`.

Exemplo representativo:

```typescript
try {
    const response = await fetch(url);

    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }

    const data = await response.json();
} catch (error) {
    console.error("Erro ao consultar informações:", error);
}
```

O tratamento específico depende do serviço ou da tela responsável pela requisição.

## 4. Códigos HTTP

A tela de matérias possui mensagens associadas a determinados códigos HTTP.

| Código | Significado | Tratamento esperado |
| --- | --- | --- |
| 400 | Requisição inválida | Informar que os dados da requisição precisam ser verificados. |
| 401 | Não autenticado | Orientar o usuário a realizar o acesso novamente. |
| 403 | Acesso proibido | Informar que o usuário não possui permissão. |
| 404 | Recurso não encontrado | Informar que os dados solicitados não foram encontrados. |
| 408 | Tempo limite da requisição | Orientar o usuário a verificar a conexão. |
| 500 | Erro interno do servidor | Informar que ocorreu uma falha no servidor. |

A existência dessas mensagens no frontend não garante que a API retorne todos esses códigos em cada endpoint.

Também não foi confirmada a existência de um mecanismo automático de notificação da equipe em caso de erro.

## 5. Tratamento de erros na grade horária

O arquivo `src/services/schedule.ts` define a classe `ScheduleError`, utilizada para representar erros relacionados à consulta acadêmica.

```typescript
export class ScheduleError extends Error {
    constructor(public readonly code: string | number) {
        super(String(code));
    }
}
```

Os erros são processados pela tela:

`src/app/(tabs)/subjects.tsx`

Entre os códigos tratados estão:

| Código | Descrição |
| --- | --- |
| `SELECTION_REQUIRED` | Seleção acadêmica ausente, inválida ou incompatível. |
| `NETWORK_ERROR` | Falha classificada como erro de comunicação. |
| `UNKNOWN` | Erro não identificado. |
| Código HTTP | Falha retornada durante uma requisição. |

A tela possui um componente denominado `ErrorState`, responsável pela apresentação das mensagens de erro e pela disponibilização de uma ação de recuperação.

Quando necessário, o usuário poderá ser direcionado novamente à seleção de curso e turma.

## 6. Estados das interfaces

As telas de consulta podem apresentar diferentes estados durante o processamento das informações.

| Estado | Finalidade |
| --- | --- |
| Carregamento | Indicar que os dados estão sendo consultados. |
| Sucesso | Apresentar os dados recuperados. |
| Erro | Informar a ocorrência de uma falha. |
| Ausência de resultados | Informar que não existem registros correspondentes à consulta. |

A implementação desses estados varia entre as telas existentes.

## 7. Cancelamento de requisições

Determinadas consultas utilizam `AbortController`.

Quando uma requisição é cancelada, o frontend pode interromper seu processamento e evitar a apresentação de mensagens de erro relacionadas a cancelamentos esperados.

Esse recurso está presente em serviços e telas de consulta acadêmica.

## 8. Conflitos de horários

A verificação de conflitos está localizada em:

`src/services/personalSchedule.ts`

O módulo compara os dias e intervalos das disciplinas selecionadas com os horários existentes na grade.

Quando uma inclusão apresenta conflito, o sistema deverá impedir a permanência de horários sobrepostos.

A implementação também possui uma operação que permite liberar os horários conflitantes antes de realizar uma nova inclusão, submetendo a grade novamente às validações.

As alterações são restritas à programação individual do aluno.

## 9. Erros de armazenamento local

As operações de leitura e gravação de informações no AsyncStorage podem apresentar falhas.

Entre as informações que dependem desse armazenamento estão:

- Perfil do usuário;
- Seleção acadêmica;
- Personalizações da grade horária;
- Preferências relacionadas à transição acadêmica.

As telas e serviços utilizam tratamento de exceções conforme suas respectivas responsabilidades.

Em caso de falha, o usuário deverá receber uma orientação adequada, evitando a perda silenciosa das alterações realizadas.

## 10. Fluxo geral de tratamento

```mermaid
flowchart TD
    A[Realizar operação] --> B{Operação concluída?}
    B -->|Sim| C[Atualizar interface]
    B -->|Não| D[Identificar erro]
    D --> E[Apresentar mensagem]
    E --> F{Nova tentativa disponível?}
    F -->|Sim| A
    F -->|Não| G[Orientar usuário]
```

O diagrama representa o comportamento geral esperado para o tratamento de erros no aplicativo.

## 11. Melhorias previstas

- Padronizar as mensagens apresentadas nas diferentes telas;
- Centralizar o tratamento de erros HTTP;
- Definir comportamentos consistentes para falhas de conexão;
- Integrar o tratamento de sessões expiradas após a implementação da autenticação;
- Garantir mensagens adequadas para falhas de armazenamento;
- Evitar a apresentação de informações técnicas desnecessárias ao usuário;
- Validar os comportamentos por meio de testes.

Essas melhorias representam recomendações para evolução do frontend, não funcionalidades necessariamente implementadas.
