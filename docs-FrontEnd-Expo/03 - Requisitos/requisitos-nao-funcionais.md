# Requisitos Não Funcionais

## Introdução

Este documento apresenta os requisitos não funcionais do Sistema de Gestão e Organização Acadêmica Mobile.

Os requisitos não funcionais estabelecem as características de qualidade, desempenho, segurança, disponibilidade, acessibilidade e usabilidade que deverão ser atendidas pelo sistema.

As metas apresentadas representam requisitos previstos para o produto e deverão ser verificadas por meio de testes e avaliações.

---

## RNF01 — Disponibilidade

### Descrição

O sistema deverá garantir disponibilidade de funcionamento igual ou superior a 99% do tempo.

### Prioridade

Essencial.

### Critérios de verificação

- Monitorar a disponibilidade dos serviços necessários ao funcionamento do aplicativo;
- Registrar períodos de indisponibilidade;
- Verificar o atendimento à meta de disponibilidade estabelecida.

---

## RNF02 — Concorrência de usuários

### Descrição

O sistema deverá suportar o acesso simultâneo de, no mínimo, 1.500 usuários, sem degradação significativa de desempenho.

### Prioridade

Essencial.

### Critérios de verificação

- Realizar testes de carga;
- Simular acessos simultâneos;
- Avaliar o comportamento dos serviços durante os testes;
- Verificar se o sistema mantém os níveis de desempenho esperados.

---

## RNF03 — Tempo de resposta

### Descrição

O sistema deverá processar e responder às requisições dos usuários em um tempo máximo de 5 segundos.

### Prioridade

Importante.

### Critérios de verificação

- Medir o tempo de resposta das requisições;
- Avaliar o carregamento das informações acadêmicas;
- Verificar o atendimento ao limite estabelecido.

---

## RNF04 — Multiplataforma

### Descrição

O aplicativo deverá ser compatível com dispositivos móveis que utilizem os sistemas operacionais Android e iOS.

A interface deverá adaptar-se às diferentes dimensões de tela dos dispositivos suportados.

### Prioridade

Desejável.

### Critérios de verificação

- Executar o aplicativo em dispositivos Android;
- Executar o aplicativo em dispositivos iOS;
- Verificar a adaptação das interfaces;
- Avaliar o funcionamento das principais funcionalidades em ambas as plataformas.

---

## RNF05 — Segurança de dados

### Descrição

O sistema deverá proteger os dados pessoais e as informações sensíveis dos usuários contra acessos não autorizados.

As senhas não deverão ser armazenadas em texto puro, devendo ser protegidas por mecanismos seguros de armazenamento de credenciais, como funções de hash apropriadas para senhas.

### Prioridade

Importante.

### Critérios de verificação

- Verificar a proteção das credenciais armazenadas;
- Verificar a proteção dos dados durante a comunicação entre cliente e servidor;
- Validar os mecanismos de autenticação e autorização;
- Verificar se informações restritas não estão disponíveis para usuários sem permissão.

---

## RNF06 — Conformidade legal (LGPD)

### Descrição

O sistema deverá garantir a privacidade e o tratamento adequado dos dados pessoais dos usuários, respeitando a Lei Geral de Proteção de Dados Pessoais (LGPD).

### Prioridade

Essencial.

### Critérios de verificação

- Identificar os dados pessoais coletados;
- Verificar a finalidade do tratamento dos dados;
- Avaliar os mecanismos de proteção das informações;
- Verificar a adequação do tratamento de dados à legislação aplicável.

---

## RNF07 — Usabilidade

### Descrição

A interface do aplicativo deverá ser intuitiva, permitindo que alunos e professores realizem suas atividades com uma curva de aprendizado mínima.

### Prioridade

Importante.

### Critérios de verificação

- Avaliar a facilidade de navegação;
- Verificar a clareza das informações apresentadas;
- Avaliar a compreensão dos formulários e mensagens;
- Realizar avaliações de usabilidade com usuários representativos dos perfis do aplicativo.

---

## RNF08 — Acessibilidade

### Descrição

O design e a interface do aplicativo deverão atender às diretrizes de acessibilidade WCAG 2.1, nível AA, considerando os critérios aplicáveis à aplicação mobile.

### Prioridade

Desejável.

### Critérios de verificação

- Avaliar o contraste entre textos e elementos visuais;
- Verificar a legibilidade das informações;
- Avaliar a identificação de elementos interativos;
- Verificar a compatibilidade com recursos de acessibilidade dos dispositivos;
- Avaliar os critérios aplicáveis das diretrizes WCAG 2.1.

---

## RNF09 — Padronização visual

### Descrição

O aplicativo deverá manter consistência visual entre suas telas e componentes, respeitando os padrões definidos no Design System do projeto.

### Prioridade

Importante.

### Critérios de verificação

- Verificar a utilização dos componentes padronizados;
- Avaliar a consistência da tipografia;
- Verificar a utilização da paleta de cores;
- Avaliar os padrões de espaçamento;
- Verificar a consistência dos temas claro e escuro.

---

## RNF10 — Sincronização e atualização

### Descrição

O sistema deverá considerar a atualização dos dados acadêmicos provenientes do GINI, incluindo as alterações de horários, disciplinas, professores, salas, laboratórios e períodos letivos.

A transição entre semestres deverá permitir a disponibilização das informações correspondentes ao período acadêmico vigente.

O aplicativo não será responsável pela alteração ou manutenção dos dados acadêmicos oficiais no sistema de origem.

### Prioridade

Essencial.

### Critérios de verificação

- Verificar a atualização das informações acadêmicas consumidas;
- Avaliar o comportamento do aplicativo após alterações nos dados de origem;
- Verificar a disponibilização das informações do período letivo vigente;
- Avaliar o tratamento das grades personalizadas durante a transição entre semestres;
- Verificar se os registros oficiais do GINI permanecem inalterados.

---

## Resumo dos requisitos não funcionais

| ID | Requisito | Prioridade |
| --- | --- | --- |
| RNF01 | Disponibilidade | Essencial |
| RNF02 | Concorrência de usuários | Essencial |
| RNF03 | Tempo de resposta | Importante |
| RNF04 | Multiplataforma | Desejável |
| RNF05 | Segurança de dados | Importante |
| RNF06 | Conformidade legal (LGPD) | Essencial |
| RNF07 | Usabilidade | Importante |
| RNF08 | Acessibilidade | Desejável |
| RNF09 | Padronização visual | Importante |
| RNF10 | Sincronização e atualização | Essencial |

## Referências

- Documento de Visão do Projeto Integrador — Seção 11.2;
- Documento de Regras de Negócio;
- Lei nº 13.709/2018 — Lei Geral de Proteção de Dados;
- Web Content Accessibility Guidelines (WCAG) 2.1.
