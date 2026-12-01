# Permissões de Usuário

## Introdução

Este documento estabelece as permissões de acesso às funcionalidades do Sistema de Gestão e Organização Acadêmica Mobile, considerando os perfis Aluno e Professor.

As permissões são definidas com base nas regras de negócio, nos requisitos funcionais e nos casos de uso do aplicativo.

## 1. Matriz de permissões

| Funcionalidade | Aluno | Professor |
| --- | :---: | :---: |
| Realizar cadastro | Sim | Sim |
| Realizar login | Sim | Sim |
| Recuperar senha | Sim | Sim |
| Visualizar grade horária individual | Sim | Sim |
| Consultar status de salas e laboratórios | Sim | Sim |
| Visualizar grade de ocupação dos espaços físicos | Sim | Sim |
| Buscar professores | Sim | Sim |
| Consultar horários e locais de aula dos professores | Sim | Sim |
| Alternar entre tema claro e escuro | Sim | Sim |
| Personalizar grade horária individual | Sim | Não |
| Adicionar disciplinas em dependência (DP) | Sim | Não |
| Remover disciplinas da grade pessoal | Sim | Não |
| Verificar conflitos na grade personalizada | Sim | Não |
| Visualizar capacidade máxima de salas e laboratórios | Não | Sim |
| Visualizar equipamentos disponíveis nos ambientes | Não | Sim |
| Alterar a grade horária oficial | Não | Não |
| Alterar a alocação de professores e disciplinas | Não | Não |
| Alterar a alocação de salas e laboratórios | Não | Não |
| Modificar os dados acadêmicos provenientes do GINI | Não | Não |
| Realizar matrículas oficiais em disciplinas | Não | Não |

## 2. Níveis de acesso

### 2.1. Acesso não autenticado

As seguintes funcionalidades estarão disponíveis antes da autenticação:

- Cadastro;
- Login;
- Recuperação de senha.

### 2.2. Acesso autenticado

As funcionalidades relacionadas à consulta e organização acadêmica estarão disponíveis somente para usuários autenticados.

As permissões deverão respeitar o perfil associado à conta do usuário.

### 2.3. Acesso exclusivo do aluno

O perfil Aluno possuirá acesso às seguintes funcionalidades exclusivas:

- Personalização da grade horária individual;
- Inclusão de disciplinas em dependência (DP);
- Remoção de disciplinas da grade pessoal;
- Verificação de conflitos de horários durante a personalização.

### 2.4. Acesso exclusivo do professor

O perfil Professor possuirá acesso exclusivo aos detalhes técnicos da infraestrutura de salas e laboratórios, incluindo:

- Capacidade máxima dos ambientes;
- Equipamentos disponíveis.

## 3. Restrições de acesso

### 3.1. Conta individual

Cada usuário deverá utilizar sua própria conta.

As informações e preferências individuais deverão estar associadas ao respectivo usuário, respeitando as permissões de seu perfil.

**Regra relacionada:** RN06.

### 3.2. Personalização da grade horária

Somente alunos poderão realizar alterações em suas grades horárias individuais.

Essas alterações não poderão modificar a programação acadêmica oficial ou interferir nas grades de outros usuários.

A inclusão de disciplinas deverá respeitar a validação de conflitos de horários.

**Regras relacionadas:** RN08, RN09 e RN10.

### 3.3. Detalhes técnicos da infraestrutura

Alunos e professores poderão consultar a disponibilidade e a grade de ocupação de salas e laboratórios.

Entretanto, somente professores poderão visualizar informações referentes à capacidade máxima e aos equipamentos disponíveis nos ambientes.

**Regra relacionada:** RN01.

### 3.4. Dados acadêmicos oficiais

Independentemente do perfil, nenhum usuário poderá utilizar o aplicativo Mobile para alterar os dados acadêmicos oficiais provenientes do GINI.

A elaboração, alteração e manutenção dos horários acadêmicos oficiais são responsabilidades do sistema externo de gestão de horários.

**Regras relacionadas:** RN10 e RN17.

## 4. Validação das permissões

O acesso às funcionalidades e informações restritas deverá considerar o perfil do usuário autenticado.

As restrições não deverão depender exclusivamente da ocultação de elementos da interface, devendo ser respeitadas também nas operações que disponibilizam informações protegidas.

Usuários não autenticados ou sem a permissão necessária não deverão acessar funcionalidades restritas.

### Situação da implementação

As permissões apresentadas neste documento representam as regras de acesso previstas para os perfis Aluno e Professor.

O mecanismo definitivo de autenticação, identificação do usuário e validação das permissões será definido posteriormente pela equipe.

Atualmente, o frontend utiliza a identificação local do perfil, não constituindo um mecanismo seguro de autenticação e autorização pelo servidor.

## 5. Regras de negócio relacionadas

| Identificador | Regra de negócio |
| --- | --- |
| RN01 | Restrição de acesso aos detalhes técnicos da infraestrutura |
| RN02 | Obrigatoriedade de um e-mail institucional em formato válido |
| RN05 | Autenticação obrigatória |
| RN06 | Acesso individual e permissões por perfil |
| RN08 | Personalização exclusiva para alunos |
| RN09 | Proibição de conflitos na grade personalizada |
| RN10 | Preservação da grade horária oficial |
| RN17 | Fonte oficial dos dados acadêmicos |
