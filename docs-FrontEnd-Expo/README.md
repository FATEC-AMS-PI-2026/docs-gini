# 📱 Documentação — Frontend Mobile

Sistema de Gestão e Organização Acadêmica Mobile

![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)

## Sobre o projeto

O Sistema de Gestão e Organização Acadêmica Mobile é um projeto desenvolvido por alunos do curso de Análise e Desenvolvimento de Sistemas da Fatec Dom Amaury Castanho, em Itu.

O aplicativo tem como objetivo facilitar a consulta de informações acadêmicas, permitindo que alunos e professores visualizem horários de aula, consultem professores e verifiquem a disponibilidade de salas e laboratórios.

Os dados acadêmicos oficiais são provenientes do [GINI](https://github.com/PI-AMS-2025-2026/backend-java) 
, sistema externo responsável pela elaboração e manutenção dos horários acadêmicos da instituição.

## Funcionalidades previstas

- Cadastro e acesso de alunos e professores;
- Consulta da grade horária individual;
- Personalização da grade horária do aluno;
- Inclusão e remoção de disciplinas;
- Verificação de conflitos de horários;
- Consulta de professores e seus horários;
- Consulta de salas e laboratórios;
- Visualização de detalhes técnicos da infraestrutura;
- Alternância entre os temas claro e escuro.

> Os fluxos definitivos de cadastro, autenticação e recuperação de senha estão pendentes de definição pela equipe, com revisão prevista para 2027.

## Protótipo

 - [Link do protótipo no figma](https://www.figma.com/proto/QczdQzOlfUyhrT4cHl0oUm/APP-Hor%C3%A1rios---Fatec?node-id=1-2&p=f&t=Fjoa67C9DvUKfnBt-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=98%3A293).

<p align="center">
  <img src="./assets/prototipo/boas-vindas.png" alt="Tela de boas-vindas" width="200">
  <img src="./assets/prototipo/home.png" alt="Tela principal" width="200">
  <img src="./assets/prototipo/horarios.png" alt="Grade horária" width="200">
</p>

<p align="center">
  <em>Principais telas do protótipo desenvolvido no Figma.</em>
</p>

---

## 📚 Índice da documentação

### 01 — Visão geral

Apresenta a contextualização, os objetivos, o escopo e o público-alvo do aplicativo.

- [Problema](./01%20-%20Visão%20geral/problema.md)
- [Objetivos](./01%20-%20Visão%20geral/objetivos.md)
- [Escopo](./01%20-%20Visão%20geral/escopo.md)
- [Personas](./01%20-%20Visão%20geral/personas.md)

### 02 — Regras de negócio

Apresenta as políticas, condições, restrições e permissões do aplicativo.

- [Regras de negócio](./02%20-%20Regras%20de%20negócio/regras-de-negocio.md)
- [Perfis de usuário](./02%20-%20Regras%20de%20negócio/perfis-de-usuario.md)
- [Permissões](./02%20-%20Regras%20de%20negócio/permissoes.md)

### 03 — Requisitos

Apresenta as funcionalidades, características de qualidade e condições de aceitação do sistema.

- [Requisitos funcionais](./03%20-%20Requisitos/requisitos-funcionais.md)
- [Requisitos não funcionais](./03%20-%20Requisitos/requisitos-nao-funcionais.md)
- [Casos de uso](./03%20-%20Requisitos/casos-de-uso.md)
- [Critérios de aceitação](./03%20-%20Requisitos/criterios-de-aceitacao.md)

### 04 — Protótipo

Apresenta as interfaces desenvolvidas no Figma e os fluxos de navegação do aplicativo.

- [Protótipo Mobile](./04%20-%20Protótipo/prototipo.md)
- [Fluxos de tela](./04%20-%20Protótipo/fluxos-de-tela.md)

### 05 — Arquitetura

Apresenta a organização técnica do frontend, seus componentes e dependências.

- [Arquitetura geral](./05%20-%20Arquitetura/arquitetura-geral.md)
- [Diagrama de contexto](./05%20-%20Arquitetura/diagrama-contexto.md)
- [Diagrama de componentes](./05%20-%20Arquitetura/diagrama-componentes.md)

### 06 — API

Apresenta a comunicação do aplicativo com a API e os mecanismos de integração.

- [Integração com a API](./06%20-%20API/integração.md)
- [Endpoints consumidos](./06%20-%20API/endpoints-consumidos.md)
- [Tratamento de erros](./06%20-%20API/tratamento-de-dados.md)

### 07 — Planejamento

Apresenta a organização das atividades, entregas e critérios de qualidade da equipe Mobile.

- [Backlog](./07%20-%20Planejamento/backlog.md)
- [Roadmap](./07%20-%20Planejamento/roadmap.md)
- [Definição de pronto](./07%20-%20Planejamento/definicao-de-pronto.md)
- [Critérios de entrega](./07%20-%20Planejamento/criterios-de-entrega.md)

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| Expo | Desenvolvimento e execução do aplicativo. |
| React Native | Construção das interfaces mobile. |
| TypeScript | Tipagem e organização do código-fonte. |
| Expo Router | Gerenciamento das rotas e navegação. |
| NativeWind | Estilização das interfaces. |
| AsyncStorage | Armazenamento local. |
| React Context API | Gerenciamento dos temas. |
| Figma | Prototipação das interfaces. |
| Git e GitHub | Versionamento e gerenciamento do projeto. |

## 🔗 Links importantes

| Recurso | Acesso |
| --- | --- |
| Código-fonte do Mobile | [FrontEnd-Expo-Horario](https://github.com/FATEC-AMS-PI-2026/FrontEnd-Expo-Horario) |
| Branch de desenvolvimento | [dev](https://github.com/FATEC-AMS-PI-2026/FrontEnd-Expo-Horario/tree/dev) |
| Documentação do projeto | [docs-gini](https://github.com/FATEC-AMS-PI-2026/docs-gini) |
| Quadro de atividades | [GitHub Projects](https://github.com/orgs/FATEC-AMS-PI-2026/projects/6) |

As atividades da equipe Mobile são identificadas pelo prefixo `MOBILE` no quadro do projeto.

## Escopo da documentação

Esta documentação é destinada exclusivamente ao frontend Mobile, abrangendo sua especificação, interfaces, arquitetura, estruturas de dados, integração com a API e planejamento.

A implementação interna do backend, a modelagem do banco de dados e o desenvolvimento do GINI não fazem parte deste escopo.

As funcionalidades previstas e as limitações da implementação atual são detalhadas nos respectivos documentos.

---

<p align="center">
  <strong>Fatec Dom Amaury Castanho — Itu</strong>
  <br>
  Análise e Desenvolvimento de Sistemas — AMS
  <br>
  Projeto Integrador — 2026
</p>
