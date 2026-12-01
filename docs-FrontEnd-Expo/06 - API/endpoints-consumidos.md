# Endpoints Consumidos

## 1. Introdução

Este documento apresenta os endpoints utilizados pelo frontend do Sistema de Gestão e Organização Acadêmica Mobile.

As informações foram identificadas a partir das requisições presentes no código-fonte do aplicativo.

Este documento não constitui a especificação completa da API, limitando-se aos serviços consumidos pelo frontend até o presente momento.

## 2. URL base

No ambiente de desenvolvimento, a URL base está configurada como:

```text
http://localhost:8080
```

Sua configuração está localizada em:

`src/services/api.ts`

## 3. Catálogo de endpoints

| Método | Endpoint | Finalidade |
| --- | --- | --- |
| GET | `/cursos` | Consultar os cursos disponíveis. |
| GET | `/cursos/{id}` | Consultar informações de um curso específico. |
| GET | `/turmas/{id}` | Consultar informações de uma turma específica. |
| GET | `/turmas?curso={id}` | Consultar as turmas vinculadas a um curso. |
| GET | `/alocacoes?turma={id}` | Consultar as alocações acadêmicas de uma turma. |
| GET | `/bloco-horarios` | Consultar os blocos de horários cadastrados. |
| GET | `/professores` | Consultar os professores cadastrados. |
| GET | `/professores/{id}` | Consultar informações de um professor específico. |
| GET | `/professores-disciplinas` | Consultar os vínculos entre professores e disciplinas. |
| GET | `/disciplinas` | Consultar as disciplinas cadastradas. |
| GET | `/alocacoes?usuario={id}` | Consultar os horários vinculados a um professor. |
| GET | `/salas` | Consultar salas e laboratórios. |
| GET | `/salas/{id}` | Consultar informações de um ambiente específico. |
| GET | `/alocacoes?dia_semana={dia}` | Consultar as alocações de determinado dia da semana. |
| GET | `/alocacoes?sala={id}` | Consultar as alocações de determinado ambiente. |
| GET | `/recurso-sala?salaId={id}` | Consultar os recursos disponíveis em determinado ambiente. |

Os endpoints de listagem podem receber os parâmetros de paginação `page` e `size`, conforme a requisição realizada pelo frontend.

## 4. Cursos e turmas

### 4.1. Consultar cursos

**Método:** GET

**Endpoint:**

```http
GET /cursos
```

**Finalidade:** recuperar os cursos disponíveis para seleção acadêmica.

**Arquivo consumidor:**

`src/app/(auth)/chooseCourse.tsx`

### 4.2. Consultar curso específico

**Método:** GET

**Endpoint:**

```http
GET /cursos/{id}
```

**Parâmetro:** identificador do curso.

**Arquivo consumidor:**

`src/app/(auth)/periodSelectionScreen.tsx`

### 4.3. Consultar turmas de um curso

**Método:** GET

**Endpoint:**

```http
GET /turmas?curso={id}&page=0&size=100
```

**Parâmetro:** identificador do curso.

**Arquivos consumidores:**

- `src/app/(auth)/periodSelectionScreen.tsx`;
- `src/services/schedule.ts`.

### 4.4. Consultar turma específica

**Método:** GET

**Endpoint:**

```http
GET /turmas/{id}
```

**Parâmetro:** identificador da turma.

**Arquivo consumidor:**

`src/services/schedule.ts`

O frontend utiliza essa consulta para verificar a correspondência entre a turma e o curso selecionado.

## 5. Horários acadêmicos

### 5.1. Consultar alocações de uma turma

**Método:** GET

**Endpoint:**

```http
GET /alocacoes?turma={id}&page=0&size=100
```

**Parâmetro:** identificador da turma.

**Arquivo consumidor:**

`src/services/schedule.ts`

As informações são utilizadas na construção da grade horária e na identificação das ofertas de disciplinas.

### 5.2. Consultar blocos de horários

**Método:** GET

**Endpoint:**

```http
GET /bloco-horarios?page=0&size=100
```

**Arquivo consumidor:**

`src/services/schedule.ts`

Os blocos são utilizados na organização dos intervalos de horários e na identificação de aulas vazias.

## 6. Professores

### 6.1. Consultar professores

**Método:** GET

**Endpoint:**

```http
GET /professores?page=0&size=100
```

**Arquivo consumidor:**

`src/app/(tabs)/professors.tsx`

### 6.2. Consultar informações de um professor

**Método:** GET

**Endpoint:**

```http
GET /professores/{id}
```

**Parâmetro:** identificador do professor.

**Arquivo consumidor:**

`src/app/(tabs)/professorsdetalhe.tsx`

### 6.3. Consultar vínculos entre professores e disciplinas

**Método:** GET

**Endpoint:**

```http
GET /professores-disciplinas?page=0&size=100
```

**Arquivo consumidor:**

`src/app/(tabs)/professors.tsx`

### 6.4. Consultar disciplinas

**Método:** GET

**Endpoint:**

```http
GET /disciplinas?page=0&size=100
```

**Arquivo consumidor:**

`src/app/(tabs)/professors.tsx`

As informações são utilizadas em conjunto com os vínculos acadêmicos para identificar as disciplinas associadas aos docentes.

### 6.5. Consultar horários de um professor

**Método:** GET

**Endpoint:**

```http
GET /alocacoes?usuario={id}&page=0&size=100
```

**Parâmetro:** identificador utilizado na consulta do professor.

**Arquivo consumidor:**

`src/app/(tabs)/professorsdetalhe.tsx`

## 7. Salas e laboratórios

### 7.1. Consultar ambientes

**Método:** GET

**Endpoint:**

```http
GET /salas?page=0&size=100
```

**Arquivo consumidor:**

`src/services/classrooms.ts`

### 7.2. Consultar ambiente específico

**Método:** GET

**Endpoint:**

```http
GET /salas/{id}
```

**Parâmetro:** identificador da sala ou laboratório.

**Arquivo consumidor:**

`src/services/classrooms.ts`

### 7.3. Consultar alocações por dia da semana

**Método:** GET

**Endpoint:**

```http
GET /alocacoes?dia_semana={dia}&page=0&size=100
```

**Parâmetro:** dia da semana.

Os valores utilizados pelo frontend incluem:

- DOMINGO;
- SEGUNDA;
- TERCA;
- QUARTA;
- QUINTA;
- SEXTA;
- SABADO.

**Arquivo consumidor:**

`src/services/classrooms.ts`

Os dados são utilizados para identificar os ambientes ocupados no momento da consulta.

### 7.4. Consultar grade de ocupação de um ambiente

**Método:** GET

**Endpoint:**

```http
GET /alocacoes?sala={id}&page=0&size=100
```

**Parâmetro:** identificador da sala ou laboratório.

**Arquivo consumidor:**

`src/services/classrooms.ts`

### 7.5. Consultar recursos de um ambiente

**Método:** GET

**Endpoint:**

```http
GET /recurso-sala?salaId={id}&page=0&size=100
```

**Parâmetro:** identificador do ambiente.

**Arquivo consumidor:**

`src/services/classrooms.ts`

A consulta dos recursos é condicionada ao perfil identificado pelo frontend.

Conforme a RN01, os detalhes técnicos da infraestrutura deverão ser disponibilizados exclusivamente aos professores.

A restrição também deverá ser garantida pela API.

## 8. Métodos HTTP utilizados

Na implementação analisada, as requisições acadêmicas identificadas utilizam o método GET.

O aplicativo não realiza operações de criação, atualização ou exclusão dos horários acadêmicos oficiais.

As alterações da grade personalizada são realizadas localmente, sem modificar os dados de origem.

