## Projeto arquitetural

O sistema segue uma arquitetura cliente-servidor, dividida em três partes:

- **Front-end:** feito em Vue 3, roda no navegador e cuida das telas.
- **Back-end:** uma API em Django REST Framework, que recebe os pedidos do front-end, aplica as regras do sistema e grava os dados.
- **Banco de dados:** SQLite.

O front-end e o back-end conversam por HTTP, trocando dados em JSON. Para acessar o sistema, o usuário faz login e recebe um token (JWT), que o front-end envia em todos os pedidos seguintes.

<p align="center"><em>Figura 1. Arquitetura do sistema.</em></p>

```mermaid
flowchart LR
    U(["Usuário"]) --> FE["Front-end<br/>Vue 3<br/>(navegador)"]
    FE -- "HTTP + JSON<br/>com token JWT" --> BE["Back-end<br/>Django REST Framework<br/>(API)"]
    BE --> DB[("Banco de dados<br/>SQLite")]
```

## Projeto de componentes

### Componentes

O back-end é dividido em três módulos (apps do Django), cada um responsável por uma parte do sistema. O front-end tem uma tela para cada funcionalidade, e cada tela usa o módulo correspondente da API.

<p align="center"><em>Figura 2. Diagrama de componentes.</em></p>

```mermaid
flowchart LR
    subgraph FE["Front-end (telas)"]
        direction TB
        T1["Login e cadastro"]
        T2["Lista, cadastro e<br/>detalhes de objetos"]
        T3["Notificações"]
        T4["Conversas e chat"]
    end

    subgraph BE["Back-end (módulos da API)"]
        direction TB
        M1["accounts<br/>usuários e login"]
        M2["items<br/>objetos, categorias<br/>e notificações"]
        M3["chat<br/>conversas e mensagens"]
    end

    T1 --> M1
    T2 --> M2
    T3 --> M2
    T4 --> M3
```

- **accounts:** cadastro com e-mail UFU e login.
- **items:** cadastro e lista de objetos, filtro por categoria, marcação de devolvido e notificações de objeto parecido.
- **chat:** conversa entre quem cadastrou o objeto e quem se interessou por ele.

### Classes

O diagrama mostra as principais classes do sistema, que correspondem às tabelas do banco de dados.

<p align="center"><em>Figura 3. Diagrama de classes.</em></p>

```mermaid
classDiagram
    class User {
        email
        name
    }
    class Category {
        name
    }
    class Item {
        type: perdido ou encontrado
        title
        description
        location
        date_occurred
        photo
        status: em aberto ou devolvido
    }
    class Notification {
        read_at
    }
    class Chat
    class Message {
        text
    }

    User "1" --> "*" Item : cadastra
    Category "1" --> "*" Item : classifica
    Item "1" --> "*" Chat : é assunto de
    Chat "1" --> "*" Message : contém
    User "1" --> "*" Message : envia
    Notification --> Item : objeto perdido
    Notification --> Item : objeto encontrado
    Notification --> User : avisa
```

`Item` é a classe central e guarda tanto os objetos perdidos quanto os encontrados, diferenciados pelo campo `type`. Uma `Notification` liga um objeto perdido a um objeto encontrado parecido e avisa quem perdeu. Um `Chat` reúne as mensagens trocadas sobre um objeto.
