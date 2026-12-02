Esta página apresenta as histórias de usuário do projeto, os requisitos não funcionais e a situação de entrega de cada história. As histórias e subtarefas foram registradas no Jira com a chave `SCRUM-n`. O texto de cada história é o mesmo cadastrado no Jira, e as subtarefas aparecem logo abaixo da história a que pertencem.

## Histórias do projeto

### SCRUM-5: Ajustes iniciais do projeto
História da Sprint 1, dedicada a preparar o projeto: criação do repositório, escolha das tecnologias e configuração inicial do front-end e do back-end.

- SCRUM-19: inicializar Vue.js, Vue Router e Axios
- SCRUM-20: inicializar Django, DRF e configurar o CORS

### SCRUM-10: Cadastro e login com e-mail UFU
"Como usuário comum, quero me cadastrar e fazer login com meu e-mail UFU."

- SCRUM-21: criar modelo customizado de Usuário e endpoint de registro (POST) com a regra de validação (@ufu.br)
- SCRUM-22: desenvolver o componente visual do formulário de cadastro, com validação local de e-mail e integração com o endpoint do Django

O cadastro aceita somente e-mails do domínio `ufu.br`, incluindo subdomínios como `discente.ufu.br`. Após o login, o usuário recebe um token de acesso, renovado automaticamente enquanto ele usa o sistema.

### SCRUM-11: Cadastrar objeto encontrado
"Como usuário comum, quero cadastrar um objeto sem dono que encontrei."

- SCRUM-27 a SCRUM-30: subtarefas da história.

O cadastro usa o mesmo formulário do objeto perdido, aberto pelo botão "Encontrei um objeto".

### SCRUM-12: Cadastrar objeto perdido
"Como usuário comum, quero cadastrar um objeto que perdi."

- SCRUM-23: modelar e criar a tabela de Item no banco SQLite
- SCRUM-24: serializer e endpoint (POST) do objeto perdido
- SCRUM-25: interface do formulário "Perdi um objeto"
- SCRUM-26: conexão do formulário com a API via Axios e tratamento de erros

### SCRUM-13: Ver uma lista de objetos cadastrados
"Como usuário comum, quero ver uma lista de objetos cadastrados."

- SCRUM-31: componente `ItemCard` com foto, título, data, local e etiqueta de perdido/encontrado
- SCRUM-32: lista da página inicial (`GET /api/items/`) exibida com `ItemCard`
- SCRUM-33: indicador de carregamento e aviso "Nenhum objeto encontrado"
- SCRUM-34: listagem ordenada do mais recente para o mais antigo

### SCRUM-14: Filtrar objetos por categoria
"Como usuário comum, quero filtrar objetos por categoria."

A página inicial tem um seletor de categoria, e a API aceita o filtro `GET /api/items/?category=<id>`. Quando a categoria escolhida não tem objetos, o sistema mostra uma mensagem própria com um atalho para ver todas as categorias.

### SCRUM-15: Comunicar-se com o dono de um objeto que encontrei
"Como usuário comum, quero me comunicar com o dono de um objeto que encontrei."

- SCRUM-35: tabelas `Chat` (objeto, dono e interessado) e `Message` (chat, remetente e texto)
- SCRUM-36: endpoints para criar o chat e para listar e enviar mensagens
- SCRUM-37: página de detalhes do objeto com o botão "Falar com o Dono"
- SCRUM-38: sala de chat com balões de mensagem e atualização a cada 5 segundos

### SCRUM-16: Comunicar-se com quem achou meu objeto
"Como usuário comum, quero me comunicar com quem achou meu objeto."

- SCRUM-39: endpoint com os chats do usuário, os dados do objeto e a última mensagem
- SCRUM-40: tela "Minhas conversas"
- SCRUM-41: integração da tela com o endpoint; cada conversa abre a sala de chat
- SCRUM-42: botão "Falar com quem achou" no objeto encontrado

As histórias SCRUM-15 e SCRUM-16 usam o mesmo chat: há um chat por objeto e por pessoa interessada, sempre com quem cadastrou o objeto.

### SCRUM-17: Marcar um objeto como devolvido
"Como usuário comum, quero marcar um cadastro de objeto que perdi ou encontrei como devolvido."

- SCRUM-50: integração do botão com o endpoint via Axios; em caso de sucesso, o botão some e a etiqueta de devolvido aparece

O botão "Marcar como devolvido" aparece apenas para quem cadastrou o objeto e enquanto ele estiver em aberto. A ação pede confirmação, não pode ser desfeita e exibe o selo "Devolvido" no cartão.

### SCRUM-18: Receber notificação de objeto parecido
"Como usuário comum, quero receber uma notificação se um objeto parecido com o que perdi for encontrado."

- SCRUM-51: modelar e criar a tabela `Notification` no SQLite, com o usuário notificado e o objeto relacionado
- SCRUM-52: criar a notificação para o dono de um objeto perdido quando for cadastrado um objeto encontrado parecido
- SCRUM-53: serializer e endpoints no DRF, com `GET /api/notifications/` listando apenas as notificações do usuário logado, das mais recentes para as mais antigas

Dois objetos são considerados parecidos quando estão em aberto, pertencem à mesma categoria, foram cadastrados por usuários diferentes, o objeto foi encontrado na mesma data da perda ou depois dela, e os textos têm palavras em comum (pelo menos uma no título ou duas somando título e descrição). Os avisos aparecem no sino do cabeçalho e na tela de Notificações.

## Requisitos não funcionais

**Segurança e privacidade**
- Apenas e-mails da UFU são aceitos no cadastro.
- A senha deve ter pelo menos 8 caracteres, com letra maiúscula, letra minúscula e número.
- A autenticação usa JWT, com renovação automática do token de acesso. Todas as rotas da API, exceto cadastro, login e renovação do token, exigem usuário autenticado.
- O e-mail dos usuários não é exibido no chat nem na lista de objetos.
- Somente quem cadastrou um objeto pode marcá-lo como devolvido, e somente os dois participantes de um chat podem ler e enviar mensagens nele.
- O dono do objeto e a situação (em aberto ou devolvido) são definidos pelo servidor, e não pelo formulário enviado pelo usuário.

**Validação de dados**
- Título com até 120 caracteres, local com até 150 e descrição com até 1000.
- A data em que o objeto foi perdido ou encontrado não pode estar no futuro.
- A foto é opcional, deve ser uma imagem e ter no máximo 5 MB.
- As mensagens do chat não podem ser vazias e têm no máximo 1000 caracteres.

**Usabilidade**
- Interface em português, adaptada para computador e celular.
- As telas mostram indicador de carregamento, mensagens de erro e avisos quando uma lista está vazia.
- O formulário de cadastro de objeto tem um contador de caracteres na descrição, e o cadastro de conta indica quais requisitos da senha já foram atendidos.

**Tecnologia e desempenho**
- Aplicação web acessada pelo navegador, com front-end em Vue 3 e API em Django REST Framework.
- Banco de dados SQLite.
- O chat busca mensagens novas a cada 5 segundos, sem uso de WebSocket.
- O back-end tem testes automatizados para cadastro, objetos, filtro, devolução, notificações e chat.

## Situação de cada história

| História | Descrição | Sprint | Situação |
|---|---|---|---|
| SCRUM-5 | Ajustes iniciais do projeto | Sprint 1 | Entregue |
| SCRUM-10 | Cadastro e login com e-mail UFU | Sprint 2 | Entregue |
| SCRUM-11 | Cadastrar objeto encontrado | Sprint 2 | Entregue |
| SCRUM-12 | Cadastrar objeto perdido | Sprint 2 | Entregue |
| SCRUM-13 | Ver uma lista de objetos cadastrados | Sprint 3 | Entregue |
| SCRUM-15 | Comunicar-se com o dono de um objeto que encontrei | Sprint 3 | Entregue |
| SCRUM-16 | Comunicar-se com quem achou meu objeto | Sprint 3 | Entregue |
| SCRUM-14 | Filtrar objetos por categoria | Sprint 4 | Entregue |
| SCRUM-17 | Marcar um objeto como devolvido | Sprint 4 | Entregue |
| SCRUM-18 | Receber notificação de objeto parecido | Sprint 4 | Entregue |

As dez histórias foram entregues até a Sprint 4. A Sprint 1 foi dedicada à preparação do projeto (SCRUM-5): criação do repositório, escolha das tecnologias, definição do sistema e montagem do backlog.
