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

A equipe teve seis integrantes:

| Integrante | Papel | Responsabilidades |
|---|---|---|
| Davi Ferreira | Product Owner (PO) | Representar as necessidades do produto e priorizar o backlog |
| Hugo Vieira | Documentação e apresentações | Gravação dos vídeos de planning e review de cada sprint, organização do repositório no GitHub, relatório na wiki e apresentação final |
| Giovanni Pereira | Desenvolvedor | Desenvolvimento das histórias das sprints |
| Leonardo Henrique | Desenvolvedor | Desenvolvimento das histórias das sprints |
| Marco Túlio | Desenvolvedor | Desenvolvimento das histórias das sprints |
| Maycon Fernandes | Desenvolvedor | Desenvolvimento das histórias das sprints |

## Números do projeto

| Item | Valor |
|---|---|
| Kick-off (workshop de requisitos) | 26/10 |
| Total de sprints | 4 |
| Histórias no backlog | 10 |
| Subtarefas | 41 |
| Pontos entregues | 74 (11 na Sprint 2, 29 na Sprint 3 e 34 na Sprint 4) |

| Sprint | Período | Planning | Review |
|---|---|---|---|
| Sprint 1 | 28/10 a 02/11 | — | — |
| Sprint 2 | 04/11 a 11/11 | 03/11 | 12/11 |
| Sprint 3 | 14/11 a 22/11 | 13/11 | 23/11 |
| Sprint 4 | 25/11 a 29/11 | 24/11 | 30/11 |

**Cerimônias.** O projeto começou com o workshop de requisitos, que serviu de kick-off. A partir da Sprint 2, cada sprint teve uma reunião de planning, em que a equipe escolheu as histórias, quebrou cada uma em subtarefas e estimou os pontos, e uma review no fim, em que o sistema foi mostrado funcionando com as histórias entregues. Cada planning e cada review foi registrada em vídeo.

### Gráficos de burndown

Os gráficos mostram, dia a dia, quantas histórias ainda faltavam concluir na sprint (linha vermelha), comparadas ao ritmo ideal (linha cinza).

![Burndown da Sprint 1](images/burndown-sprint-1.jpg)
<p align="center"><em>Figura 1. Burndown da Sprint 1.</em></p>

A Sprint 1 foi de preparação do projeto e teve um problema de registro no Jira, por isso o gráfico não mostra a evolução das tarefas.

![Burndown da Sprint 2](images/burndown-sprint-2.jpg)
<p align="center"><em>Figura 2. Burndown da Sprint 2.</em></p>

Na Sprint 2, a primeira história foi concluída em 09/11 e as outras duas no dia da review.

![Burndown da Sprint 3](images/burndown-sprint-3.jpg)
<p align="center"><em>Figura 3. Burndown da Sprint 3.</em></p>

Na Sprint 3, as três histórias foram concluídas juntas, um dia antes do fim previsto.

![Burndown da Sprint 4](images/burndown-sprint-4.jpg)
<p align="center"><em>Figura 4. Burndown da Sprint 4.</em></p>

Na Sprint 4, as três histórias foram concluídas no dia da review.

Nas três sprints de desenvolvimento, a linha vermelha fica reta por vários dias e cai de uma vez no fim. Isso acontece porque o gráfico conta histórias, e uma história só é marcada como concluída quando todas as suas subtarefas terminam. Também mostra que a equipe tendeu a concentrar as entregas no fim de cada sprint.

### Velocidade

![Pontos planejados e entregues por sprint](images/velocidade.jpg)
<p align="center"><em>Figura 5. Pontos planejados (cinza) e entregues (verde) em cada sprint.</em></p>

Em todas as sprints, a equipe entregou exatamente os pontos que planejou. A quantidade de pontos cresceu de uma sprint para a outra (11, 29 e 34), com média de 18,5 pontos por sprint, contando a Sprint 1, que não teve pontos.

## Transbordos

Não houve transbordo de histórias: todas as histórias planejadas para uma sprint foram concluídas dentro dela, e os pontos entregues foram iguais aos planejados em todas as sprints (Figura 5). Nas Sprints 2 e 4, a conclusão no Jira ficou para o dia da review, logo depois do fim previsto, mas antes do início da sprint seguinte.

## Backlog inicial e backlog final

O backlog inicial, montado na Sprint 1, tinha nove histórias a fazer, de SCRUM-10 a SCRUM-18. A história SCRUM-5, de preparação do projeto, foi trabalhada na própria Sprint 1 e por isso não aparece na lista.

![Backlog inicial](images/backlog-inicial.jpg)
<p align="center"><em>Figura 6. Backlog inicial no Jira.</em></p>

Ao final da Sprint 4, o backlog ficou vazio: todas as histórias foram desenvolvidas e concluídas.

![Backlog final](images/backlog-final.png)
<p align="center"><em>Figura 7. Backlog final no Jira.</em></p>

O que foi planejado foi totalmente executado: nenhuma história foi cortada, adiada ou adicionada no meio do projeto. Houve apenas ajustes em duas subtarefas, que foram feitas de forma diferente da prevista sem mudar o resultado das histórias:
- **SCRUM-43:** o filtro por categoria foi feito direto na API, sem o pacote django-filter, porque havia apenas um critério de busca.
- **SCRUM-48:** os objetos devolvidos continuam aparecendo na lista, identificados pelo selo "Devolvido", em vez de serem escondidos.
