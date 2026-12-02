Esta página descreve como o sistema foi organizado: primeiro a arquitetura geral (projeto arquitetural) e depois os componentes que formam cada parte (projeto de componentes). Os diagramas foram feitos a partir do código da branch `main`.

## Projeto arquitetural

O sistema segue uma arquitetura cliente-servidor, com o front-end e o back-end separados em duas aplicações que se comunicam por uma API REST.

- **Front-end (cliente):** uma aplicação de página única (SPA) feita em Vue 3. Ela roda no navegador do usuário, cuida das telas e da navegação e busca os dados na API.
- **Back-end (servidor):** uma API feita em Django REST Framework. Ela recebe as requisições, aplica as regras de negócio e as validações e grava os dados no banco.
- **Banco de dados:** SQLite, acessado pelo ORM do Django.

As duas partes trocam dados em JSON por HTTP. A única exceção é o cadastro de objeto com foto, que é enviado como `multipart/form-data`. A autenticação usa JWT: no login, a API devolve um token de acesso, válido por 30 minutos, e um token de renovação, válido por 7 dias. O front-end envia o token de acesso em todas as requisições e pede um novo à API quando ele expira.

<p align="center"><em>Figura 1. Visão geral da arquitetura.</em></p>

```mermaid
flowchart LR
    U(["Usuário"]) --> B

    subgraph B["Navegador: front-end Vue 3"]
        direction TB
        V["Views e componentes"] --> S["Stores Pinia<br/>(sessão e notificações)"]
        V --> AX["Cliente Axios<br/>(token JWT)"]
        S --> AX
    end

    AX -- "HTTP + JSON<br/>Authorization: Bearer token" --> API

    subgraph SRV["Servidor: back-end Django"]
        direction TB
        API["Rotas /api/"] --> VW["Views e ViewSets (DRF)"]
        VW --> SE["Serializers<br/>(validação)"]
        VW --> MT["Regra de objeto parecido<br/>(matching.py)"]
        SE --> MD["Models (ORM)"]
        MT --> MD
    end

    MD --> DB[("SQLite")]
```

Dentro do back-end, cada requisição passa pelas mesmas camadas. As rotas encaminham a requisição para uma view; a view confere se o usuário está autenticado e tem permissão; o serializer valida os dados recebidos e monta a resposta; e o model grava ou lê o banco. A regra que compara objetos perdidos e encontrados fica separada, no módulo `matching.py`, e é chamada pela view sempre que um objeto é cadastrado.

A Figura 2 mostra esse caminho no cadastro de um objeto encontrado, incluindo a geração da notificação para quem perdeu um objeto parecido.

<p align="center"><em>Figura 2. Cadastro de um objeto encontrado e geração da notificação.</em></p>

```mermaid
sequenceDiagram
    actor M as Usuário que achou
    participant F as Front-end (Vue)
    participant A as API (ItemViewSet)
    participant S as ItemSerializer
    participant R as matching.py
    participant D as SQLite

    M->>F: Preenche o formulário "Encontrei um objeto"
    F->>A: POST /api/items/ (token JWT)
    A->>S: Valida os dados
    S-->>A: Dados válidos
    A->>D: Grava o Item (dono = usuário logado, status OPEN)
    A->>R: create_match_notifications(item)
    R->>D: Busca objetos perdidos em aberto da mesma categoria
    R->>D: Grava uma Notification para cada objeto parecido
    A-->>F: 201 Created com o objeto
    F-->>M: Mostra o objeto no topo da lista
```

### Implantação

O projeto roda hoje em ambiente de desenvolvimento, com dois servidores na mesma máquina: o servidor do Vite, que entrega o front-end, e o servidor do Django, que atende a API e o painel administrativo. O navegador baixa o front-end do Vite e, a partir daí, conversa direto com a API. O CORS do Django libera as requisições vindas do endereço do front-end.

<p align="center"><em>Figura 3. Diagrama de implantação.</em></p>

```mermaid
flowchart LR
    subgraph PC["Computador do usuário"]
        NAV["Navegador web"]
    end

    subgraph SRV["Servidor (ambiente de desenvolvimento)"]
        VITE["Servidor Vite<br/>porta 5173<br/>front-end Vue"]
        DJ["Servidor Django<br/>porta 8000<br/>/api/ e /admin/"]
        DB[("db.sqlite3")]
        DJ --> DB
    end

    NAV -- "HTTP: baixa a aplicação" --> VITE
    NAV -- "HTTP: requisições à API (JSON)" --> DJ
```

## Projeto de componentes

### Pacotes

O código está dividido em duas pastas principais, `backend/` e `frontend/`. No back-end, cada parte do domínio é um app do Django, com seus próprios models, serializers, views, rotas e testes. No front-end, os arquivos são separados pelo papel que têm na aplicação.

<p align="center"><em>Figura 4. Diagrama de pacotes.</em></p>

```mermaid
flowchart TB
    subgraph BE["backend/"]
        direction LR
        CONFIG["config<br/>settings e rotas principais"]
        ACC["accounts<br/>usuário, cadastro e login"]
        ITEMS["items<br/>categorias, objetos e notificações"]
        CHAT["chat<br/>chats e mensagens"]
        CONFIG --> ACC
        CONFIG --> ITEMS
        CONFIG --> CHAT
        CHAT --> ITEMS
        ITEMS --> ACC
        CHAT --> ACC
    end

    subgraph FE["frontend/src/"]
        direction LR
        ROUTER["router"] --> VIEWS["views"]
        VIEWS --> COMP["components"]
        VIEWS --> STORES["stores"]
        VIEWS --> SERV["services"]
        COMP --> SERV
        COMP --> STORES
        STORES --> SERV
        VIEWS --> UTILS["utils"]
        COMP --> UTILS
    end

    SERV -. "HTTP / JSON" .-> CONFIG
```

| Pacote | Responsabilidade |
|---|---|
| `backend/config` | Configurações do Django (apps instalados, JWT, CORS, limites como o tamanho da foto) e rotas principais |
| `backend/accounts` | Usuário com login por e-mail, cadastro com validação do domínio UFU, login e dados do usuário logado |
| `backend/items` | Categorias, objetos perdidos e encontrados, marcação de devolvido, notificações e regra de objeto parecido |
| `backend/chat` | Chat entre quem cadastrou o objeto e o interessado, e as mensagens |
| `frontend/src/router` | Rotas das telas; as que exigem login redirecionam para `/login` |
| `frontend/src/views` | Telas: login, cadastro, página inicial, detalhes do objeto, conversas, sala de chat e notificações |
| `frontend/src/components` | Partes reutilizadas pelas telas: cartão de objeto, formulário de cadastro, sininho e layout de acesso |
| `frontend/src/stores` | Estado compartilhado (Pinia): sessão do usuário e quantidade de notificações não lidas |
| `frontend/src/services` | Cliente Axios, que envia o token JWT e o renova quando expira |
| `frontend/src/utils` | Funções auxiliares: mensagens de erro da API e formatação de datas |

### Componentes

A Figura 5 mostra os componentes do front-end, os componentes do back-end e como eles se ligam. Cada tela do front-end usa um ou mais recursos da API; no back-end, cada recurso é atendido por uma view.

<p align="center"><em>Figura 5. Diagrama de componentes.</em></p>

```mermaid
flowchart LR
    subgraph FE["Front-end (Vue)"]
        direction TB
        LOGIN["LoginView / RegisterView"]
        HOME["HomeView"]
        CARD["ItemCard"]
        MODAL["ItemCreateModal"]
        DET["ItemDetailView"]
        MYC["MyChatsView"]
        ROOM["ChatRoom"]
        NOTV["NotificationsView"]
        BELL["NotificationBell"]
        AUTHS["store auth"]
        NOTS["store notifications"]
        HOME --> CARD
        HOME --> MODAL
        LOGIN --> AUTHS
        BELL --> NOTS
        NOTV --> NOTS
        HOME --> NOTS
    end

    subgraph BE["Back-end (Django REST Framework)"]
        direction TB
        AUTHAPI["RegisterView / LoginView / MeView<br/>/api/auth/"]
        CATAPI["CategoryViewSet<br/>/api/categories/"]
        ITEMAPI["ItemViewSet<br/>/api/items/"]
        NOTAPI["NotificationViewSet<br/>/api/notifications/"]
        CHATAPI["ChatViewSet<br/>/api/chats/"]
        MATCH["matching.py"]
        ITEMAPI --> MATCH
    end

    AUTHS --> AUTHAPI
    HOME --> ITEMAPI
    HOME --> CATAPI
    MODAL --> ITEMAPI
    MODAL --> CATAPI
    DET --> ITEMAPI
    DET --> CHATAPI
    MYC --> CHATAPI
    ROOM --> CHATAPI
    NOTS --> NOTAPI
    NOTV --> NOTAPI
```

| Componente | O que faz |
|---|---|
| `RegisterView`, `LoginView`, `MeView` | Cadastro com validação do e-mail UFU e da senha, login com emissão dos tokens JWT e dados do usuário logado |
| `CategoryViewSet` | Lista as categorias usadas no cadastro e no filtro |
| `ItemViewSet` | Lista os objetos (com filtro por categoria), cadastra, mostra os detalhes e marca como devolvido (`POST /api/items/<id>/resolve/`, só para quem cadastrou) |
| `NotificationViewSet` | Lista os avisos do usuário, conta os não lidos e marca um ou todos como lidos |
| `ChatViewSet` | Cria ou reabre o chat sobre um objeto, lista os chats do usuário e lista e envia mensagens, apenas para os dois participantes |
| `matching.py` | Compara o objeto recém-cadastrado com os objetos em aberto e cria as notificações |
| Cliente Axios (`services/api.js`) | Envia o token em cada requisição e, se ele expirar, renova o token e repete a requisição |

### Classes

O diagrama de classes mostra os models do Django, que correspondem às tabelas do banco. `Item` é a classe central: guarda tanto objetos perdidos quanto encontrados, diferenciados pelo campo `type`. `Chat` liga um objeto a duas pessoas, quem o cadastrou e o interessado, e `Notification` liga um objeto perdido a um objeto encontrado parecido.

<p align="center"><em>Figura 6. Diagrama de classes.</em></p>

```mermaid
classDiagram
    direction LR

    class User {
        +email : EmailField (único)
        +name : CharField(150)
        +is_active : bool
        +is_staff : bool
        +date_joined : DateTime
    }

    class Category {
        +name : CharField(60) (único)
    }

    class Item {
        +type : LOST | FOUND
        +title : CharField(120)
        +description : TextField(1000)
        +location : CharField(150)
        +date_occurred : Date
        +photo : ImageField (opcional)
        +status : OPEN | RESOLVED
        +resolved_at : DateTime (opcional)
        +created_at : DateTime
    }

    class Notification {
        +read_at : DateTime (opcional)
        +created_at : DateTime
    }

    class Chat {
        +created_at : DateTime
        +updated_at : DateTime
    }

    class Message {
        +text : TextField(1000)
        +created_at : DateTime
    }

    User "1" --> "0..*" Item : owner
    Category "1" --> "0..*" Item : category
    User "1" --> "0..*" Notification : user
    Item "1" --> "0..*" Notification : lost_item
    Item "1" --> "0..*" Notification : found_item
    Item "1" --> "0..*" Chat : item
    User "1" --> "0..*" Chat : owner
    User "1" --> "0..*" Chat : interested
    Chat "1" *-- "0..*" Message : messages
    User "1" --> "0..*" Message : sender
```

Algumas regras ficam garantidas no próprio banco, por restrições de unicidade:

- **Usuário:** o e-mail de cada usuário é único.
- **Categoria:** o nome de cada categoria é único.
- **Chat:** só existe um chat por objeto e por interessado. Clicar de novo em "Falar com o Dono" reabre a conversa que já existe.
- **Notificação:** cada par de objeto perdido e objeto encontrado gera no máximo uma notificação.
