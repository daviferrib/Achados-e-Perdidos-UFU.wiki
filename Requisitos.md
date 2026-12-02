Esta página apresenta as histórias de usuário do projeto, os requisitos não funcionais e a situação de entrega de cada história. As histórias e subtarefas foram registradas no Jira com a chave `SCRUM-n`. O texto de cada história é o mesmo cadastrado no Jira, e as subtarefas aparecem logo abaixo da história a que pertencem.

## Histórias do projeto

### SCRUM-5: Ajustes iniciais do projeto
História da Sprint 1, dedicada a preparar o projeto antes do desenvolvimento das funcionalidades.

- SCRUM-6: criação do repositório no GitHub
- SCRUM-7: definição da linguagem e das tecnologias (banco de dados, frameworks)
- SCRUM-8: definição final do sistema
- SCRUM-9: escrita e organização das histórias no backlog

### SCRUM-10: Cadastro e login com e-mail UFU
"Como usuário comum, quero me cadastrar e fazer login com meu e-mail UFU."

- SCRUM-19: inicializar Vue.js, Vue Router e Axios
- SCRUM-20: inicializar Django, DRF e configurar o CORS
- SCRUM-21: criar modelo customizado de Usuário e endpoint de registro (POST) com a regra de validação (@ufu.br)
- SCRUM-22: desenvolver o componente visual do formulário de cadastro, com validação local de e-mail e integração com o endpoint do Django

O cadastro aceita somente e-mails do domínio `ufu.br`, incluindo subdomínios como `discente.ufu.br`. Após o login, o usuário recebe um token de acesso, renovado automaticamente enquanto ele usa o sistema.

### SCRUM-11: Cadastrar objeto encontrado
"Como usuário comum, quero cadastrar um objeto sem dono que encontrei."

- SCRUM-27: ajustar o modelo Item para permitir objetos achados (sem dono)
- SCRUM-28: adaptar o endpoint de cadastro
- SCRUM-29: criar a interface do formulário "Achei um objeto", com os campos correspondentes ao banco
- SCRUM-30: conectar o formulário à API e tratar erros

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

- SCRUM-43: instalar e configurar o pacote django-filter e ajustar o endpoint `GET /api/items/` para aceitar parâmetros de busca na URL
- SCRUM-44: buscar as categorias (`GET /api/categories/`) ao carregar a tela, para preencher as opções do filtro
- SCRUM-45: desenvolver o componente visual de filtros na página inicial
- SCRUM-46: refatorar a chamada de listagem para observar os filtros e buscar a lista de novo quando o usuário mudar a opção

A página inicial tem um seletor de categoria, e a API aceita o filtro `GET /api/items/?category=<id>`. Quando a categoria escolhida não tem objetos, o sistema mostra uma mensagem própria com um atalho para ver todas as categorias. Na implementação, o filtro foi feito direto na view do Django, sem o pacote django-filter previsto na SCRUM-43, porque havia apenas um parâmetro de busca.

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

- SCRUM-47: criar o endpoint que altera a situação do objeto para `RESOLVED`, com permissão apenas para quem o cadastrou
- SCRUM-48: ajustar a listagem (`GET /api/items/`) para que os objetos devolvidos não poluam a tela inicial
- SCRUM-49: botão "Marcar como devolvido", exibido apenas quando o usuário logado é quem cadastrou o objeto
- SCRUM-50: integração do botão com o endpoint via Axios; em caso de sucesso, o botão some e a etiqueta de devolvido aparece

O botão "Marcar como devolvido" aparece apenas para quem cadastrou o objeto e enquanto ele estiver em aberto. A ação pede confirmação, não pode ser desfeita e exibe o selo "Devolvido" no cartão. Os objetos devolvidos continuam na lista, identificados pelo selo, em vez de serem escondidos como previa a SCRUM-48.

### SCRUM-18: Receber notificação de objeto parecido
"Como usuário comum, quero receber uma notificação se um objeto parecido com o que perdi for encontrado."

- SCRUM-51: modelar e criar a tabela `Notification` no SQLite, com o usuário notificado e o objeto relacionado
- SCRUM-52: criar a notificação para o dono de um objeto perdido quando for cadastrado um objeto encontrado parecido
- SCRUM-53: serializer e endpoints no DRF, com `GET /api/notifications/` listando apenas as notificações do usuário logado, das mais recentes para as mais antigas
- SCRUM-54: ícone de sino na barra de navegação com o contador de notificações não lidas
- SCRUM-55: integração da interface com os endpoints via Axios, buscando as notificações quando o usuário está autenticado

Dois objetos são considerados parecidos quando estão em aberto, pertencem à mesma categoria, foram cadastrados por usuários diferentes, o objeto foi encontrado na mesma data da perda ou depois dela, e os textos têm palavras em comum (pelo menos uma no título ou duas somando título e descrição). Os avisos aparecem no sino do cabeçalho e na tela de Notificações.

## Regras de negócio

- **RN01.** Só pessoas com e-mail da UFU (ufu.br, incluindo subdomínios como discente.ufu.br) podem criar conta.
- **RN02.** O objeto fica registrado no nome de quem o cadastrou e começa sempre "em aberto".
- **RN03.** A data em que o objeto foi perdido ou encontrado não pode ser futura.
- **RN04.** Só quem cadastrou o objeto pode marcá-lo como devolvido. Essa ação não pode ser desfeita.
- **RN05.** Um aviso de objeto parecido só é gerado entre um perdido e um encontrado em aberto, da mesma categoria, de pessoas diferentes, com o encontro na data da perda ou depois, e com palavras em comum nos textos. Cada par gera no máximo um aviso, enviado a quem perdeu.
- **RN06.** Cada usuário vê apenas os próprios avisos.
- **RN07.** Ninguém pode abrir chat sobre o próprio objeto. Existe um único chat por objeto e por pessoa interessada, sempre com quem cadastrou o objeto.
- **RN08.** Só os dois participantes de um chat podem ler e enviar mensagens nele.

## Requisitos não funcionais

**Segurança e privacidade**
- A senha deve ter pelo menos 8 caracteres, com letra maiúscula, letra minúscula e número.
- A autenticação usa JWT, com renovação automática do token de acesso. Todas as rotas da API, exceto cadastro, login e renovação do token, exigem usuário autenticado.
- O e-mail dos usuários não é exibido no chat nem na lista de objetos.
- As regras de negócio são verificadas no servidor, e não só nas telas.

**Validação de dados**
- Título com até 120 caracteres, local com até 150 e descrição com até 1000.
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
