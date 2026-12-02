> Página em construção. Por enquanto, apenas a seção Metodologia está concluída.

## Metodologia

O projeto foi desenvolvido com o Scrum, adaptado à rotina de uma equipe de estudantes. O trabalho foi dividido em quatro sprints, e a cada sprint a equipe entregou uma parte do sistema funcionando.

**Backlog e histórias de usuário.** Na Sprint 1, a equipe definiu o sistema e escreveu as histórias de usuário no backlog do Jira. Cada história descreve uma necessidade do ponto de vista de quem usa o sistema, no formato "Como usuário comum, quero...". As histórias foram priorizadas e distribuídas entre as sprints seguintes.

**Subtarefas.** No planejamento de cada sprint, as histórias escolhidas foram quebradas em subtarefas técnicas, cada uma registrada no Jira com sua própria chave. Em geral, cada história ficou com quatro ou cinco subtarefas, separadas por camada: banco de dados e API no back-end, telas no front-end e a integração entre os dois. Essa divisão facilitou repartir o trabalho entre os integrantes e acompanhar o andamento da sprint.

**Sprints.** O planejamento seguiu esta ordem:

| Sprint | Foco | Histórias |
|---|---|---|
| Sprint 1 | Preparação do projeto: repositório, tecnologias, definição do sistema e backlog | SCRUM-5 |
| Sprint 2 | Acesso ao sistema e cadastro de objetos | SCRUM-10, SCRUM-11, SCRUM-12 |
| Sprint 3 | Lista de objetos e comunicação entre usuários | SCRUM-13, SCRUM-15, SCRUM-16 |
| Sprint 4 | Filtro, devolução e notificações | SCRUM-14, SCRUM-17, SCRUM-18 |

A ordem das sprints seguiu as dependências entre as funcionalidades. Primeiro foi preciso existir o cadastro de usuários e de objetos; depois, a lista e o chat, que usam os objetos cadastrados; por último, os recursos que dependem dessa base, como o filtro, a marcação de devolvido e as notificações.

**Ferramentas.** O Jira foi usado para o backlog, o planejamento das sprints e o acompanhamento das tarefas. O código ficou em um repositório no GitHub. As mensagens de commit citam a chave da tarefa no Jira (por exemplo, `SCRUM-25 SCRUM-12: ...`), o que liga cada alteração no código à subtarefa e à história correspondentes. As funcionalidades maiores foram desenvolvidas em branches separadas antes de entrar na branch principal.

## Equipe e papéis

_Papel de cada integrante. Um deles é o Product Owner (PO)._

## Números do projeto

_Quantidade de sprints, data do kick-off, cerimônias realizadas e gráficos de burndown._

## Transbordos

_Tarefas que passaram de uma sprint para a seguinte e por quê._

## Backlog inicial e backlog final

_Comparação entre o que foi planejado e o que foi entregue._
