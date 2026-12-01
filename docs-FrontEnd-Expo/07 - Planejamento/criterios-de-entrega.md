# Critérios de Entrega

## 1. Introdução

Este documento estabelece os critérios gerais para a entrega do frontend do Sistema de Gestão e Organização Acadêmica Mobile.

A entrega deverá considerar a implementação das funcionalidades previstas, a qualidade do código, a integração com a API, a documentação e a validação dos principais fluxos do aplicativo.

## 2. Entrega do código-fonte

- [ ] O código-fonte está versionado no repositório oficial.
- [ ] A estrutura de pastas está organizada.
- [ ] As dependências necessárias estão declaradas no `package.json`.
- [ ] O projeto possui instruções de instalação e execução.
- [ ] Os arquivos desnecessários ou gerados automaticamente não estão versionados.
- [ ] Não existem credenciais ou informações sensíveis expostas.
- [ ] As alterações foram revisadas e integradas conforme o fluxo da equipe.

## 3. Entrega das funcionalidades

| Funcionalidade | Referência |
| --- | --- |
| Cadastro de aluno | RF01 |
| Cadastro de professor | RF02 |
| Autenticação | RF03 |
| Recuperação de senha | RF04 |
| Consulta da grade horária individual | RF05 |
| Personalização da grade do aluno | RF06 |
| Consulta da disponibilidade dos ambientes | RF07 |
| Consulta de detalhes técnicos da infraestrutura | RF08 |
| Consulta da grade de ocupação | RF09 |
| Busca e consulta de horários dos professores | RF10 |
| Alternância entre tema claro e escuro | RF11 |

As funcionalidades exigidas para a versão entregue deverão atender aos respectivos critérios de aceitação.

Funcionalidades incompletas, parcialmente implementadas ou dependentes de integração externa deverão ser identificadas explicitamente.

## 4. Entrega das integrações

- [ ] A URL base da API está configurada para o ambiente de demonstração.
- [ ] Os endpoints consumidos estão documentados.
- [ ] As consultas acadêmicas previstas foram verificadas.
- [ ] Os dados recebidos são apresentados corretamente.
- [ ] As falhas de comunicação são tratadas.
- [ ] As dependências externas estão identificadas.
- [ ] As funcionalidades não integradas estão registradas.

O aplicativo não deverá modificar os dados acadêmicos oficiais mantidos pelo GINI.

## 5. Entrega da interface

- [ ] As telas correspondem ao protótipo aprovado ou às alterações acordadas.
- [ ] A navegação entre as telas funciona adequadamente.
- [ ] Os componentes reutilizáveis apresentam consistência visual.
- [ ] Os temas claro e escuro foram considerados.
- [ ] As mensagens de erro são compreensíveis.
- [ ] Os estados de carregamento são apresentados quando necessário.
- [ ] Os critérios de acessibilidade aplicáveis foram verificados.

## 6. Entrega dos testes

- [ ] Os principais fluxos do aplicativo foram verificados.
- [ ] As funcionalidades foram avaliadas conforme os critérios de aceitação.
- [ ] Os cenários de erro foram considerados.
- [ ] As personalizações da grade não apresentam conflitos indevidos.
- [ ] As permissões dos perfis foram avaliadas.
- [ ] O funcionamento nos ambientes de execução suportados foi verificado.
- [ ] Os problemas conhecidos foram registrados.

## 7. Entrega da documentação

A documentação deverá contemplar os seguintes conteúdos:

| Seção | Conteúdo |
| --- | --- |
| Visão geral | Problema, objetivos, escopo e personas. |
| Regras de negócio | Regras, perfis e permissões. |
| Requisitos | Requisitos funcionais, não funcionais, casos de uso e critérios de aceitação. |
| Protótipo | Telas e fluxos de navegação. |
| Arquitetura | Organização do frontend, diagramas e estrutura do projeto. |
| Modelo de dados | Tipos, estruturas utilizadas e armazenamento local. |
| API | Integração, endpoints consumidos, autenticação e tratamento de erros. |
| Planejamento | Backlog, roadmap, definição de pronto e critérios de entrega. |

Os documentos deverão manter coerência entre si e com o código-fonte analisado.

A documentação interna do backend e a modelagem física do banco de dados não fazem parte da entrega do frontend Mobile.

## 8. Demonstração do aplicativo

A demonstração deverá apresentar as funcionalidades disponíveis na versão entregue.

Sempre que aplicável, deverão ser demonstrados:

- Seleção do perfil;
- Fluxo de acesso;
- Seleção acadêmica;
- Consulta dos horários;
- Personalização da grade;
- Verificação de conflitos;
- Consulta de professores;
- Consulta de salas e laboratórios;
- Consulta dos detalhes técnicos autorizados;
- Alternância de tema.

Funcionalidades que utilizam dados fictícios ou integrações provisórias deverão ser identificadas durante a demonstração.

## 9. Limitações e pendências

As limitações existentes deverão ser registradas de maneira clara, incluindo:

- Funcionalidades não concluídas;
- Dependências da API;
- Integrações provisórias;
- Utilização de dados fictícios;
- Restrições dos ambientes de execução;
- Problemas conhecidos;
- Requisitos ainda não atendidos.

O registro de uma limitação não substitui seu atendimento quando a funcionalidade for obrigatória para a entrega.

## 10. Validação final

A entrega deverá ser avaliada considerando:

- Atendimento ao escopo estabelecido;
- Funcionamento das funcionalidades exigidas;
- Qualidade e organização do código;
- Coerência com as regras de negócio;
- Atendimento aos critérios de aceitação;
- Qualidade da documentação;
- Cumprimento das orientações estabelecidas pelos professores.

