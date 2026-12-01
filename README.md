# GINI, visão geral do projeto

Introdução rápida. Provavelmente possui muitos erros.
## O que é o GINI

GINI é o Projeto Integrador da Fatec Itu (turma de ADS, AMS 2025-2026) e o
objetivo dele é automatizar a criação, validação e gerenciamento da grade
horária acadêmica da faculdade. Em outras palavras: em vez do coordenador
montar a grade de aulas na mão (ou numa planilha gigante cheia de erro),
o sistema ajuda a montar isso de forma validada, evitando os problemas
clássicos de horário, tipo:

* professor escalado em duas aulas ao mesmo tempo
* sala pequena demais pra turma
* sala do tipo errado pra disciplina (ex: aula de informática numa sala sem
  computador)
* professor sem o descanso mínimo de 12h entre uma jornada e outra
* professor dando aula de uma disciplina que ele nem tá habilitado a dar

## Quem usa o sistema

Hoje (conferido direto no enum `TipoUsuario` do código e no Swagger) só
existem 2 tipos de usuário que fazem login no sistema:

* **ADMINISTRADOR**: cuida dos cadastros de base. Curso, disciplina, turma,
  professor, sala, tipo de sala, recurso, usuário. É quem monta o "estoque"
  de dados que o sistema vai usar.
* **COORDENADOR**: é quem monta a grade horária de verdade. Cria o quadro
  horário e faz as alocações (professor x disciplina x turma x sala x
  horário), respeitando a disponibilidade que já foi cadastrada pro
  professor.

O **professor** existe como entidade no sistema (tabela `professor`,
tem disponibilidade, tem vínculo com disciplina) mas ainda não é um tipo de
usuário que loga no sistema. Ou seja, hoje quem cadastra a disponibilidade
do professor é o ADM ou o coordenador, não o próprio professor. Isso pode
mudar depois , mas no
estado atual do código não existe esse perfil.

O backend segue arquitetura em camadas:

```
controller -> service/usecase -> repository -> database
```

Os pacotes principais (pacote raiz `com.fatec.gini`):

* `web.controller`: os endpoints REST
* `domain.services`: regras de negócio e casos de uso, dividido em
  `usecase.read` e `usecase.write`
* `domain.entities`: as entidades JPA (o mapeamento do banco)
* `infrastructure.repositories`: os repositórios Spring Data JPA
* `infrastructure.mappers`: conversão entre DTO e entidade
* `dto`: os DTOs, separados por área funcional
* `web.config`: configuração geral (ex: segurança)
* `web.exception`: tratamento global de exceção

## Outros arquivos

| Arquivo | Descrição |
|---|---|
| [Sistema](sistema.md) | Fluxo, ordem de cadastro e modelo de dados |

### Padrões de commits

Os padrões de commits podem ser encontrados [aqui](https://github.com/iuricode/padroes-de-commits).

## Protótipos

| Protótipo | Link |
|---|---|
| Original (2° ano) | [Figma](https://www.figma.com/design/TSrCi2JJjrBASg4cOP8gPC/Prot%C3%B3tipo-PI---2026?node-id=903-893&t=D39AJKF2GEE95oO9-1) |
| Mobile | [Figma](https://www.figma.com/design/QczdQzOlfUyhrT4cHl0oUm/APP-Hor%C3%A1rios---Fatec?node-id=0-1&t=gYre5mf4L9wIoYL2-1) |
| Disponibilidade | [Figma](https://www.figma.com/design/KgoiXCCLcJuvHXEIiAqXhA/gini-schedule-availability?node-id=4371-1037) |
| Web | [Figma](https://www.figma.com/design/pxpye92JRAD5Ah1ZEOyaS6/Prot%C3%B3tipo-do-Site-Gerenciador-de-Hor%C3%A1rios-Fatec?node-id=0-1&t=cVGnHTJoDPk1ustt-1) |


## Documentação Mobile

O aplicativo Mobile é destinado à consulta e organização das informações acadêmicas por alunos e professores, utilizando os dados disponibilizados pelo GINI.

A documentação do frontend Mobile está organizada na pasta `docs-FrontEnd-Expo` e contempla a visão geral, regras de negócio, requisitos, protótipos, arquitetura, integração com a API e planejamento.

- [Acessar a documentação Mobile](./docs-FrontEnd-Expo/README.md)
- [Repositório FrontEnd-Expo-Horario](https://github.com/FATEC-AMS-PI-2026/FrontEnd-Expo-Horario)
