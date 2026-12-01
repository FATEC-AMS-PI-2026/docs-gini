# Roadmap do Frontend Mobile

## 1. Introdução

Este documento apresenta as etapas de desenvolvimento do frontend do Sistema de Gestão e Organização Acadêmica Mobile.

As etapas representam agrupamentos de entregas relacionadas, não necessariamente uma sequência rígida de execução.

## 2. Visão geral

```mermaid
flowchart TD
    A[Identidade visual e Design System] --> B[Interfaces de acesso e identificação acadêmica]
    B --> C[Tela principal e navegação]
    C --> D[Interfaces de consulta acadêmica]
    D --> E[Integração com a API]
    E --> F[Personalização e evolução das funcionalidades]
    F --> G[Revisão e compatibilidade]
    G --> H[Documentação e entrega]
    H -.-> I[2027 - Definição e integração da autenticação]
```

A definição e a integração definitiva da autenticação estão previstas para 2027 e não fazem parte das entregas obrigatórias do período letivo atual.


## 3. Etapas de desenvolvimento

### Etapa 1 — Identidade visual e Design System

**Objetivo:** estabelecer os padrões visuais utilizados nas interfaces do aplicativo.

**Entregas:**

- Definição dos tokens de design;
- Padronização das cores;
- Padronização dos espaçamentos;
- Padronização da tipografia;
- Definição dos estilos de botões e campos de entrada;
- Desenvolvimento da identidade visual;
- Criação de imagens, ícones e ilustrações.

**Issues relacionadas:**

| Issue | Atividade |
| --- | --- |
| [#91](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/91) | Criação de Tokens de design |
| [#168](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/168) | Criação de identidade visual e imagens para o aplicativo |

---

### Etapa 2 — Interfaces de acesso e identificação acadêmica

**Objetivo:** desenvolver as interfaces responsáveis pelo acesso dos usuários e pela identificação acadêmica dos alunos.

**Entregas:**

- Tela de escolha de perfil;
- Tela de login;
- Tela de cadastro;
- Tela de seleção de curso;
- Tela de seleção de período.

**Issues relacionadas:**

| Issue | Atividade |
| --- | --- |
| [#48](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/48) | Escolha de perfil |
| [#50](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/50) | Login |
| [#51](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/51) | Cadastro |
| [#52](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/52) | Escolha de curso |
| [#54](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/54) | Escolha de período |


As interfaces de login, cadastro e seleção de perfil representam a proposta inicial de acesso ao aplicativo.

O fluxo definitivo de autenticação será definido em 2027, podendo resultar em alterações nas interfaces e nos requisitos relacionados.

---

### Etapa 3 — Tela principal e navegação

**Objetivo:** estabelecer a estrutura de navegação e o acesso às principais funcionalidades do aplicativo.

**Entregas:**

- Desenvolvimento da Home;
- Organização das rotas;
- Desenvolvimento da navegação entre telas;
- Desenvolvimento da tela de configurações;
- Disponibilização das preferências visuais.

**Issues relacionadas:**

| Issue | Atividade |
| --- | --- |
| [#58](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/58) | Home |
| [#75](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/75) | Navegação |
| [#55](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/55) | Configurações |

---

### Etapa 4 — Interfaces de consulta acadêmica

**Objetivo:** desenvolver as interfaces relacionadas à consulta dos horários acadêmicos, professores, salas e laboratórios.

**Entregas:**

- Componente de visualização de horários;
- Componente de grade horária;
- Tela de horários;
- Listagem de professores;
- Tela de detalhes dos professores;
- Listagem de salas e laboratórios;
- Componente de apresentação dos ambientes;
- Tela de detalhes das salas e laboratórios.

**Issues relacionadas:**

| Issue | Atividade |
| --- | --- |
| [#60](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/60) | Card de horário |
| [#62](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/62) | Grade de horários |
| [#63](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/63) | Horários |
| [#65](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/65) | Professores |
| [#66](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/66) | Detalhes do professor |
| [#72](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/72) | Salas |
| [#73](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/73) | Card de sala |
| [#74](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/74) | Detalhes da sala |

---

### Etapa 5 — Integração com a API

**Objetivo:** integrar as interfaces do aplicativo aos serviços responsáveis pela disponibilização das informações acadêmicas.

**Entregas:**

- Estabelecimento da comunicação com o backend;
- Integração da consulta de horários;
- Integração da listagem de professores;
- Integração dos detalhes e horários dos professores;
- Integração dos detalhes dos ambientes;
- Integração da seleção de período e turma.

**Issues relacionadas:**

| Issue | Atividade |
| --- | --- |
| [#134](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/134) | Conexão com o backend em Java |
| [#154](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/154) | Refatoração da tela de detalhes da Sala |
| [#156](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/156) | Integração da tela de horários com o Backend |
| [#167](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/167) | Integração da tela de listagem de professores com o Backend |
| [#172](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/172) | Integração da tela de detalhes de professores com o backend |
| [#176](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/176) | Integração da tela de seleção de período com o backend |

O aplicativo deverá consumir os dados acadêmicos provenientes do GINI, preservando os registros oficiais do sistema de origem.

---

### Etapa 6 — Personalização e evolução das funcionalidades

**Objetivo:** complementar as funcionalidades acadêmicas e aprimorar os mecanismos de acesso e organização individual.

**Entregas:**

- Personalização da grade horária;
- Inclusão e remoção de disciplinas;
- Verificação de conflitos de horários;
- Implementação da autenticação;
- Implementação da redefinição de senha;
- Desenvolvimento da lógica de transição acadêmica.

**Issues relacionadas:**

| Issue | Atividade |
| --- | --- |
| [#156](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/156) | Integração da tela de horários com o Backend |
| [#153](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/153) | Criação de autenticação do aplicativo |
| [#157](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/157) | Redefinição de Senha |
| [#159](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/159) | Lógica de troca de ano |

As alterações realizadas na grade individual do aluno não deverão modificar a programação acadêmica oficial.

---

### Etapa 7 — Revisão e compatibilidade

**Objetivo:** identificar inconsistências, corrigir problemas e melhorar a usabilidade das interfaces.

**Entregas:**

- Refatoração da tela principal;
- Revisão das interfaces;
- Identificação de inconsistências entre os ambientes Web e Mobile;
- Correção dos problemas encontrados;
- Validação dos fluxos de navegação.

**Issues relacionadas:**

| Issue | Atividade |
| --- | --- |
| [#171](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/171) | Refatoração da Home |
| [#26 — FrontEnd-Expo-Horario](https://github.com/FATEC-AMS-PI-2026/FrontEnd-Expo-Horario/issues/26) | Revisão de front-end para compatibilidade Web/Mobile |

---

### Etapa 8 — Documentação e entrega

**Objetivo:** consolidar a documentação do aplicativo, garantindo a rastreabilidade entre requisitos, funcionalidades e implementação.

**Entregas:**

- Documentação da visão geral;
- Documentação das regras de negócio;
- Documentação dos requisitos;
- Organização dos casos de uso e narrativas;
- Documentação do protótipo;
- Documentação da arquitetura;
- Documentação das integrações;
- Documentação do planejamento;
- Registro das limitações existentes.

**Issue relacionada:**

| Issue | Atividade |
| --- | --- |
| [#174](https://github.com/FATEC-AMS-PI-2026/docs-gini/issues/174) | Criação de casos de uso na documentação |

---

## 4. Resumo das etapas

| Etapa | Entrega principal |
| --- | --- |
| 01 | Identidade visual e Design System |
| 02 | Interfaces de acesso e identificação acadêmica |
| 03 | Tela principal e navegação |
| 04 | Interfaces de consulta acadêmica |
| 05 | Integração com a API |
| 06 | Personalização e evolução das funcionalidades |
| 07 | Revisão e compatibilidade |
| 08 | Documentação e entrega |

## 5. Acompanhamento

O acompanhamento das atividades é realizado por meio do GitHub Projects.

Os responsáveis, prioridades, situações e prazos são gerenciados diretamente no quadro oficial.

Este roadmap apresenta uma organização das entregas identificadas no projeto, sem substituir o planejamento operacional da equipe.
