Ao longo de quatro sprints, a equipe entregou as dez histórias planejadas no backlog. O sistema permite cadastrar objetos perdidos e encontrados, filtrar a lista por categoria, conversar com quem fez o cadastro, receber avisos de objetos parecidos e marcar um objeto como devolvido. Além do sistema em si, o projeto colocou em prática o ciclo completo de desenvolvimento, do planejamento no Jira até a entrega de cada sprint.

## Lições aprendidas

**Quebrar as histórias em subtarefas.** Uma história como "quero cadastrar um objeto que perdi" parece uma tarefa só, mas envolve criar a tabela no banco, a rota da API, a tela e a ligação entre elas. Dividir cada história em quatro ou cinco subtarefas deixou claro o que precisava ser feito, facilitou repartir o trabalho e mostrou a cada momento quanto faltava para fechar a sprint.

**Separar o front-end do back-end.** Com a API separada das telas, cada parte pôde ser desenvolvida e testada por conta própria. Em compensação, foi preciso combinar antes o formato dos dados trocados entre as duas. Quando os dois lados usavam nomes diferentes para a mesma informação, como aconteceu entre duas sprints, a tela deixava de funcionar até os nomes serem alinhados.

**Usar o banco de dados por meio do ORM.** No Django, as tabelas são escritas como classes, e o próprio framework cria e altera o banco por meio das migrations. Isso evitou escrever SQL à mão e manteve o banco de todos os integrantes igual. Também ficou claro como uma boa modelagem economiza trabalho: uma única tabela de objetos atende tanto os perdidos quanto os encontrados.

**Garantir a segurança no servidor.** A validação feita na tela melhora a experiência do usuário, mas não protege o sistema, porque qualquer pessoa pode enviar dados direto para a API. Por isso, as regras importantes foram colocadas no back-end: só e-mails da UFU podem se cadastrar, o dono do objeto é sempre o usuário logado e somente quem cadastrou o objeto pode marcá-lo como devolvido.

## Dificuldades encontradas

**Chat em tempo real.** A ideia inicial era que as mensagens aparecessem na hora para as duas pessoas, mas isso exige uma tecnologia própria, mais complexa de configurar. A solução foi a tela do chat perguntar ao servidor a cada 5 segundos se chegou mensagem nova. Não é instantâneo, mas atende bem a uma conversa sobre a devolução de um objeto.

**Definir quando dois objetos são parecidos.** Para avisar alguém sobre um objeto encontrado, o sistema precisa decidir sozinho se ele se parece com o que a pessoa perdeu, e "parecido" é uma ideia vaga. A equipe transformou essa ideia em regras simples: os dois objetos precisam ser da mesma categoria, o objeto deve ter sido encontrado na mesma data da perda ou depois dela, e os textos precisam ter palavras em comum.

**Ambiente diferente em cada computador.** Cada integrante tinha versões e configurações diferentes no próprio computador, e o projeto que funcionava em uma máquina às vezes não rodava em outra. A solução foi deixar no README um passo a passo para instalar e rodar o projeto e listar as versões das bibliotecas em arquivos do próprio projeto. O README também avisa que é preciso atualizar o banco e as bibliotecas sempre que se baixa uma versão nova do código.
