# Definição de Pronto

## 1. Introdução

A Definição de Pronto estabelece os critérios que deverão ser atendidos para que uma atividade relacionada ao frontend Mobile seja considerada concluída.

Seu objetivo é garantir a qualidade, a consistência e a rastreabilidade das entregas realizadas pela equipe.

Uma atividade somente deverá ser considerada pronta quando atender aos critérios aplicáveis à sua natureza.

## 2. Critérios gerais

- [ ] A atividade foi implementada conforme sua descrição.
- [ ] Os critérios de aceitação aplicáveis foram atendidos.
- [ ] As regras de negócio foram respeitadas.
- [ ] O código foi revisado.
- [ ] Não existem erros de compilação ou tipagem relacionados à alteração.
- [ ] As verificações de qualidade de código aplicáveis foram executadas.
- [ ] A documentação relacionada foi atualizada, quando necessário.
- [ ] As limitações e dependências foram identificadas.
- [ ] A atividade foi aprovada conforme o fluxo de revisão da equipe.

## 3. Critérios de interface

- [ ] A interface respeita o protótipo aprovado ou as alterações acordadas pela equipe.
- [ ] Os componentes reutilizáveis foram utilizados quando aplicável.
- [ ] A interface respeita o Design System.
- [ ] Os temas claro e escuro foram considerados.
- [ ] Os elementos visuais possuem consistência entre as telas.
- [ ] A interface apresenta mensagens adequadas ao usuário.
- [ ] Os elementos interativos funcionam conforme o fluxo previsto.
- [ ] Os requisitos de usabilidade e acessibilidade aplicáveis foram considerados.

## 4. Critérios de integração com a API

- [ ] O endpoint utilizado corresponde ao contrato disponibilizado.
- [ ] Os parâmetros enviados estão corretos.
- [ ] Os dados recebidos são processados adequadamente.
- [ ] As respostas de erro são tratadas.
- [ ] Os estados de carregamento são considerados.
- [ ] A ausência de resultados é tratada.
- [ ] As requisições foram verificadas em ambiente apropriado.
- [ ] A integração não modifica indevidamente os dados acadêmicos oficiais.
- [ ] As dependências externas foram identificadas.

Uma funcionalidade que depende de uma integração ainda não disponibilizada poderá ter sua interface concluída, mas não deverá ser considerada integralmente implementada.

## 5. Critérios de segurança e permissões

- [ ] As funcionalidades respeitam os perfis autorizados.
- [ ] Os dados obrigatórios são validados.
- [ ] As informações restritas não são disponibilizadas indevidamente.
- [ ] Credenciais e informações sensíveis não são incluídas no código-fonte.
- [ ] As permissões não dependem exclusivamente da ocultação de elementos da interface.
- [ ] Os dados individuais permanecem associados ao usuário correspondente.
- [ ] As validações de segurança que dependem do servidor foram verificadas, quando aplicável.

## 6. Critérios de testes

- [ ] O fluxo principal da funcionalidade foi verificado.
- [ ] Os fluxos alternativos aplicáveis foram verificados.
- [ ] Os cenários de erro aplicáveis foram verificados.
- [ ] As alterações não introduziram regressões conhecidas.
- [ ] Os testes automatizados aplicáveis foram executados.
- [ ] Os resultados das verificações foram registrados quando necessário.

## 7. Critérios de versionamento

- [ ] A alteração foi desenvolvida em uma branch apropriada.
- [ ] Os commits possuem mensagens relacionadas à atividade.
- [ ] A pull request possui descrição das alterações.
- [ ] A pull request está vinculada à issue correspondente, quando existente.
- [ ] Os conflitos de integração foram resolvidos.
- [ ] A revisão foi realizada conforme o fluxo estabelecido.
- [ ] A alteração foi integrada à branch de destino após aprovação.

## 8. Critérios de documentação

- [ ] A documentação corresponde ao comportamento atual do aplicativo.
- [ ] Os nomes de arquivos e caminhos estão corretos.
- [ ] Os diagramas correspondem à arquitetura documentada.
- [ ] As informações sobre a API correspondem às requisições consumidas.
- [ ] As funcionalidades previstas estão diferenciadas das implementadas.
- [ ] As referências e imagens estão acessíveis.
- [ ] Não existem informações desnecessariamente duplicadas.
- [ ] O conteúdo permanece dentro do escopo do frontend.

## 9. Considerações

Os critérios apresentados deverão ser aplicados conforme o tipo de atividade desenvolvida.

Atividades bloqueadas por dependências externas não deverão ser consideradas concluídas integralmente até que as condições necessárias sejam atendidas.
