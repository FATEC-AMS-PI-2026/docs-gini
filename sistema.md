# Sistema GINI: fluxo e modelo de dados

Como o sistema funciona, o que precisa existir antes do quê, e o
dicionário de dados. Tudo aqui foi confirmado direto no schema da API
(`/v3/api-docs`) e na estrutura de código do backend, não é chute.

## Como funciona na prática

1. Cadastra o que é fixo: tipo de sala, tipo de recurso, bloco de horário,
   curso, professor, período letivo.
2. Cadastra o que depende disso: disciplina, sala, recurso, usuário do
   sistema, disponibilidade do professor (quais blocos e dias ele pode dar
   aula) e o vínculo professor-disciplina (quem pode dar o quê).
3. Cadastra turma (vinculada ao curso) e abre um quadro horário (vinculado
   a curso e período letivo). Dá pra criar do zero ou copiar um quadro
   anterior (`POST /quadro-horarios/{id}/copiar`).
4. Cria as alocações: cada alocação é uma aula (turma + disciplina + sala +
   professor + bloco de horário + dia da semana, dentro de um quadro
   horário). Dá pra criar uma por vez ou em lote (`POST /alocacoes/lote`).
5. Toda alteração numa alocação já existente gera um registro em
   `historico_versao_alocacao`, com o usuário que alterou, o campo, valor
   antigo, valor novo e justificativa. Isso é automático, não tem endpoint
   de criação manual pra esse histórico.

## Modelo de dados

![DER](https://raw.githubusercontent.com/PI-AMS-2025-2026/documentacao/refs/heads/main/DER.png)

Baseado no schema da API e na pasta `domain/entities` do backend, não só
no DER. Onde o DER e o código divergem, tá marcado explicitamente abaixo.

### Ordem de dependência

A ordem é ditada por dependência de FK. O que tá no nível 1 não depende de
nada, o nível 2 depende do 1, e assim por diante. Confirmado olhando o
corpo de resposta de cada endpoint no Swagger (quando um objeto vem
aninhado dentro de outro, é porque tem uma FK ali).

**Nível 1, sem FK:**

| Tabela | Campos principais |
|---|---|
| `tipo_sala` | nome |
| `tipo_recurso` | nome |
| `bloco_horario` | horaInicio, horaFim, duracao |
| `curso` | nome, periodicidade, status, duracao |
| `professor` | nome, email, cidade, status |
| `periodo_atividade_quadro` | ano, periodo, dataInicio, dataFim, status |

**Nível 2, depende do nível 1:**

| Tabela | FK para | Campos principais |
|---|---|---|
| `disciplina` | curso, tipo_sala | nome, codDisciplina, cargaHoraria, cor, modalidade, periodo, tipoDisciplina |
| `sala` | tipo_sala | codigo, capacidade |
| `recurso` | tipo_recurso | nome |
| `usuario` | curso | nome, email, senha, status, tipoUsuario (enum) |
| `disponibilidade_professor` | professor, bloco_horario | diaSemana (enum) |
| `professor_disciplina` | professor, disciplina | - |

**Nível 3:**

| Tabela | FK para | Campos principais |
|---|---|---|
| `turma` | curso | codigo, periodo, ano, numeroAlunos |
| `quadro_horario` | curso, periodo_atividade_quadro | versao, status, dataCriacao |
| `recurso_sala` | sala, recurso | quantidade |

**Nível 4:**

| Tabela | FK para | Campos principais |
|---|---|---|
| `alocacao` | turma, disciplina, sala, professor, bloco_horario, quadro_horario | diaSemana (enum) |

**Nível 5:**

| Tabela | FK para | Campos principais |
|---|---|---|
| `historico_versao_alocacao` | alocacao, usuario | dataAlteracao, justificativa, campoAlterado, valorAntigo, valorNovo |

Diagrama dessa ordem: `fluxograma.drawio`, na raiz do repo.

### Enums (não são tabelas com FK)

* `Status`: ATIVO, INATIVO (usado em curso, professor, usuário, quadro
  horário, período letivo)
* `TipoUsuario`: ADMINISTRADOR, COORDENADOR
* `DiaSemana`: DOMINGO a SABADO
* `TipoPeridoAtividadeQuadro`: os tipos de período (listados via
  `/periodo_atividade_quadro/tipos`, mas não vi o valor exato ainda)

O DER oficial desenha `TIPO_USUARIO` e `DIA_SEMANA` como tabelas separadas
com FK. No código isso não existe como tabela: `DiaSemana` tem um
`DiaSemanaConverter` em `infrastructure/converters`, que é o padrão do JPA
pra guardar um enum como coluna simples ao invés de criar tabela e FK. Na
prática, o dia da semana é armazenado direto na linha de `alocacao` ou
`disponibilidade_professor`, não como referência a outra tabela.

## O que é validado ao criar/editar uma alocação

O backend tem um conjunto de casos de uso (pacote
`domain.services.usecase.read`) que fazem essas checagens antes de salvar.
Confirmado direto no nome das classes no código:

* Referências obrigatórias existem (turma, disciplina, sala, professor,
  bloco de horário e quadro horário precisam existir de verdade)
* Coerência entre os dados (a disciplina bate com o curso da turma, por
  exemplo)
* Tipo de sala compatível com a disciplina
* Capacidade da sala é suficiente pra turma
* Professor tem vínculo com a disciplina (não dá pra alocar quem não tá
  habilitado)
* Professor tem disponibilidade cadastrada pro horário escolhido
* Sala não tá ocupada nesse bloco de horário (conflito de sala)
* Turma não tem outra aula nesse bloco de horário (conflito de turma)
* Carga horária máxima do professor não é ultrapassada
* Carga horária da disciplina é respeitada
* Não existe alocação duplicada (nem criando uma por uma, nem em lote)
* O quadro horário e o período letivo estão ativos

A ordem exata em que cada validação roda dentro do código não foi
confirmada, então não tem uma sequência interna definida aqui, só que
essas checagens todas acontecem antes de gravar.

## Excluir não é sempre livre

Tem casos de uso específicos pra impedir exclusão quando ainda existe
vínculo: não dá pra excluir disciplina, sala ou turma se ela já tiver
alocação registrada usando ela. Evita quebrar histórico.

## O que ainda não existe

* Professor não loga no sistema (não é um `tipoUsuario`), então quem
  cadastra a disponibilidade dele hoje é o ADM ou o coordenador.
* Perfis `PROFESSOR` e `VISUALIZACAO` aparecem citados no README do
  backend como perfis previstos, mas não existem no enum `TipoUsuario`
  ainda. Só `ADMINISTRADOR` e `COORDENADOR` funcionam hoje.