# Fluxos de Tela

## Introdução

Este documento apresenta os principais fluxos de navegação do Sistema de Gestão e Organização Acadêmica Mobile da Fatec Dom Amaury Castanho.

Os fluxos representam as interações entre as telas do aplicativo, considerando os perfis de usuário, os requisitos funcionais e as regras de negócio.

As representações visuais das interfaces estão disponíveis no documento [Protótipo](./prototipo.md).

## 1. Fluxo geral de navegação

O acesso ao aplicativo inicia-se na tela de boas-vindas, onde o usuário seleciona seu perfil.

Após a autenticação e a identificação acadêmica, quando necessária, o usuário poderá acessar as principais áreas do aplicativo.

```mermaid
flowchart TD
    A[Boas-vindas] --> B{Selecionar perfil}
    B --> C[Aluno]
    B --> D[Professor]
    C --> E[Login]
    D --> E
    E --> F[Tela principal]
    F --> G[Matérias]
    F --> H[Salas]
    F --> I[Professores]
    F --> J[Configurações]
```

---

## 2. Fluxo de autenticação

> Os fluxos de autenticação apresentados nesta seção são preliminares e representam a proposta inicial do aplicativo. A sequência definitiva de cadastro, login, recuperação de senha e identificação do usuário será revisada pela equipe em 2027.

### 2.1. Login

O usuário deverá selecionar seu perfil e informar suas credenciais de acesso.

Caso as credenciais sejam válidas, o acesso às funcionalidades autorizadas será disponibilizado.

Caso contrário, o usuário deverá permanecer na tela de login.

```mermaid
flowchart TD
    A[Boas-vindas] --> B[Selecionar perfil]
    B --> C[Login]
    C --> D[Informar e-mail e senha]
    D --> E{Credenciais válidas?}
    E -->|Sim| F[Tela principal]
    E -->|Não| G[Exibir mensagem de erro]
    G --> C
```

**Perfis envolvidos:** Aluno e Professor.

**Requisito relacionado:** RF03.

**Caso de uso relacionado:** UC02.

### 2.2. Cadastro

O usuário que ainda não possui uma conta poderá acessar a opção de criação de conta.

O cadastro deverá respeitar as validações dos dados obrigatórios e do e-mail institucional.

```mermaid
flowchart TD
    A[Login] --> B[Criar conta]
    B --> C[Preencher dados cadastrais]
    C --> D{Dados válidos?}
    D -->|Não| E[Exibir mensagem de erro]
    E --> C
    D -->|Sim| F[Registrar conta]
    F --> G[Login]
```

**Perfis envolvidos:** Aluno e Professor.

**Requisitos relacionados:** RF01 e RF02.

**Caso de uso relacionado:** UC01.

---

## 3. Fluxo de identificação acadêmica

O aluno deverá selecionar as informações acadêmicas necessárias para a identificação de sua grade horária.

```mermaid
flowchart TD
    A[Aluno autenticado] --> B{Vínculo acadêmico definido?}
    B -->|Não| C[Selecionar curso]
    C --> D[Selecionar período]
    D --> E[Confirmar informações]
    E --> F[Tela principal]
    B -->|Sim| F
```

**Perfil envolvido:** Aluno.

**Requisitos relacionados:** RF01 e RF05.

**Regra de negócio relacionada:** RN07.

---

## 4. Fluxo de consulta da grade horária

O usuário poderá consultar um resumo dos horários na tela principal ou acessar a grade completa por meio da barra de navegação inferior.

```mermaid
flowchart TD
    A[Tela principal] --> B[Resumo dos horários]
    B --> C[Ver todas as aulas]
    A --> D[Menu Matérias]
    C --> E[Grade horária individual]
    D --> E
    E --> F[Selecionar dia da semana]
    F --> G[Consultar horários e disciplinas]
    G --> F
```

**Perfis envolvidos:** Aluno e Professor.

**Requisito relacionado:** RF05.

**Caso de uso relacionado:** UC03.

---

## 5. Fluxo de personalização da grade horária

### 5.1. Inclusão de disciplinas

A inclusão de disciplinas será disponibilizada exclusivamente aos alunos.

Antes de concluir a inclusão, o sistema deverá verificar a existência de conflitos de horários.

```mermaid
flowchart TD
    A[Grade horária do aluno] --> B[Selecionar opção de adicionar]
    B --> C[Modal Adicionar Matéria]
    C --> D[Selecionar disciplina]
    D --> E[Selecionar dia e aula]
    E --> F[Confirmar inclusão]
    F --> G{Existe conflito de horário?}
    G -->|Sim| H[Informar conflito]
    H --> C
    G -->|Não| I[Adicionar disciplina]
    I --> J[Atualizar grade personalizada]
```

**Perfil envolvido:** Aluno.

**Requisito relacionado:** RF06.

**Casos de uso relacionados:** UC08 e UC09.

**Regras de negócio relacionadas:** RN08, RN09 e RN10.

### 5.2. Remoção de disciplinas

A remoção deverá ser confirmada pelo aluno antes de alterar a grade personalizada.

```mermaid
flowchart TD
    A[Grade horária do aluno] --> B[Selecionar disciplina]
    B --> C[Selecionar opção Remover]
    C --> D[Modal de confirmação]
    D --> E{Confirmar remoção?}
    E -->|Não| A
    E -->|Sim| F[Remover disciplina da grade pessoal]
    F --> G[Atualizar grade personalizada]
```

**Perfil envolvido:** Aluno.

**Requisito relacionado:** RF06.

**Regras de negócio relacionadas:** RN08 e RN10.

A inclusão e a remoção de disciplinas deverão afetar somente a grade individual do aluno, preservando os dados acadêmicos oficiais provenientes do GINI.

---

## 6. Fluxo de consulta de professores

O usuário poderá acessar a listagem de professores, realizar uma pesquisa e consultar os horários do docente selecionado.

```mermaid
flowchart TD
    A[Menu Professores] --> B[Listagem de professores]
    B --> C[Pesquisar professor]
    C --> D{Professor encontrado?}
    D -->|Não| E[Informar ausência de resultados]
    E --> B
    D -->|Sim| F[Selecionar professor]
    B --> F
    F --> G[Detalhes do professor]
    G --> H[Consultar horários e locais de aula]
    H --> B
```

**Perfis envolvidos:** Aluno e Professor.

**Requisito relacionado:** RF10.

**Caso de uso relacionado:** UC06.

---

## 7. Fluxo de consulta de salas e laboratórios

O usuário poderá consultar a disponibilidade dos ambientes e selecionar uma sala ou laboratório para visualizar sua programação de ocupação.

A disponibilização dos detalhes técnicos deverá respeitar o perfil do usuário.

```mermaid
flowchart TD
    A[Menu Salas] --> B[Listagem de salas e laboratórios]
    B --> C[Consultar status de ocupação]
    C --> D[Selecionar ambiente]
    D --> E[Detalhes do ambiente]
    E --> F[Consultar grade de ocupação]
    E --> G{Perfil do usuário}
    G -->|Professor| H[Consultar detalhes técnicos]
    G -->|Aluno| I[Exibir somente informações autorizadas]
```

**Perfis envolvidos:** Aluno e Professor.

**Requisitos relacionados:** RF07, RF08 e RF09.

**Casos de uso relacionados:** UC04, UC05 e UC10.

**Regras de negócio relacionadas:** RN01 e RN12.

---

## 8. Fluxo de configurações

O usuário poderá acessar a área de configurações para consultar as opções gerais do aplicativo e alterar suas preferências visuais.

```mermaid
flowchart TD
    A[Menu Configurações] --> B[Tela de configurações]
    B --> C[Alternar tema]
    C --> D{Tema selecionado}
    D -->|Claro| E[Aplicar tema claro]
    D -->|Escuro| F[Aplicar tema escuro]
    E --> B
    F --> B
```

**Perfis envolvidos:** Aluno e Professor.

**Requisito relacionado:** RF11.

**Caso de uso relacionado:** UC07.

As demais opções apresentadas no protótipo de configurações deverão ter seus fluxos detalhados após a validação de seus respectivos requisitos.

---

## 9. Resumo dos fluxos

| Fluxo | Perfis autorizados | Requisitos relacionados |
| --- | --- | --- |
| Login | Aluno e Professor | RF03 |
| Cadastro | Aluno e Professor | RF01, RF02 |
| Identificação acadêmica | Aluno | RF01, RF05 |
| Consulta da grade horária | Aluno e Professor | RF05 |
| Inclusão de disciplinas | Aluno | RF06 |
| Remoção de disciplinas | Aluno | RF06 |
| Consulta de professores | Aluno e Professor | RF10 |
| Consulta de salas e laboratórios | Aluno e Professor | RF07, RF09 |
| Consulta de detalhes técnicos | Professor | RF08 |
| Alternância de tema | Aluno e Professor | RF11 |

---

## 10. Considerações

Os fluxos apresentados representam o comportamento esperado do aplicativo, considerando as interfaces desenvolvidas no Figma e os requisitos definidos para o projeto.

As funcionalidades de consulta deverão utilizar os dados acadêmicos provenientes do GINI, sem modificar os registros oficiais de origem.

As permissões e restrições de acesso deverão respeitar os documentos de regras de negócio e permissões de usuário.

