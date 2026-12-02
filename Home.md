<p align="center">
  <img src="images/logo.svg" alt="Logo do Achados e Perdidos UFU" width="140">
</p>

<h1 align="center">Achados e Perdidos UFU</h1>

<p align="center">
  Relatório final do projeto da disciplina de Processo de Desenvolvimento de Software (PDS), do Bacharelado em Sistemas de Informação da UFU
</p>

## Descrição do sistema

O Achados e Perdidos UFU é uma aplicação web para a comunidade da Universidade Federal de Uberlândia (UFU) registrar objetos perdidos e encontrados nos campi. O acesso é restrito a quem possui e-mail institucional da UFU.

O usuário que perdeu um objeto faz o cadastro informando título, categoria, local, data e descrição, com a opção de anexar uma foto. Quem encontrou um objeto usa o mesmo formulário, marcando-o como encontrado. Todos os registros ficam reunidos em uma lista única, ordenada do mais recente para o mais antigo e com filtro por categoria.

Ao reconhecer um objeto, o usuário pode abrir uma conversa com a pessoa que fez o cadastro por meio de um chat interno, sem que o e-mail de nenhuma das partes seja exibido. O sistema também compara os cadastros automaticamente: quando um objeto encontrado é parecido com um objeto perdido, quem perdeu recebe uma notificação. Depois da devolução, o autor do cadastro marca o objeto como devolvido.

## Motivação

Entre os estudantes dos cursos de Computação da UFU, a forma mais comum de procurar um objeto perdido hoje é o grupo de achados e perdidos no WhatsApp, mantido pelo DACOMP. Na prática, esse canal resolve poucos casos. Os avisos se misturam às demais mensagens do grupo e muitas vezes ficam sem nenhuma resposta.

A maioria dos integrantes da equipe já perdeu objetos no campus, como fones de ouvido, blusas e chaves. O grupo do WhatsApp chega a resolver alguns casos, mas as chances de recuperar um objeto por ele ainda são baixas. Sem um registro organizado, as informações ficam dispersas e boa parte dos objetos não volta para o dono.

O sistema foi proposto para concentrar essas informações em um único lugar. O cadastro reúne os dados que ajudam a identificar o objeto (o que é, onde e quando foi perdido ou encontrado), a lista permite a busca por categoria, o chat coloca quem perdeu em contato direto com quem encontrou e as notificações avisam o usuário quando surge um objeto parecido com o seu. Com isso, a devolução deixa de depender apenas do acaso.

## Telas do sistema

As figuras a seguir mostram as principais telas da aplicação. Os nomes e objetos que aparecem nelas são dados de exemplo, criados para a demonstração.

![Tela de login](images/01-login.png)
<p align="center"><em>Figura 1. Tela de login.</em></p>

![Tela de cadastro com a validação do e-mail UFU](images/02-cadastro.png)
<p align="center"><em>Figura 2. Cadastro de conta. O sistema aceita apenas e-mails da UFU e mostra os requisitos da senha (8 caracteres, letra maiúscula, letra minúscula e número) à medida que são atendidos.</em></p>

![Página inicial com a lista de objetos](images/03-inicio.png)
<p align="center"><em>Figura 3. Página inicial. Cada objeto aparece em um cartão com a etiqueta "Perdido" ou "Encontrado". O botão "Marcar como devolvido" aparece apenas para quem cadastrou o objeto.</em></p>

![Lista filtrada pela categoria Eletrônicos](images/04-filtro-categoria.png)
<p align="center"><em>Figura 4. Lista filtrada pela categoria "Eletrônicos".</em></p>

![Formulário de cadastro de objeto perdido](images/05-cadastrar-objeto.png)
<p align="center"><em>Figura 5. Formulário de cadastro de objeto. O mesmo formulário é usado para objetos perdidos e encontrados.</em></p>

![Detalhes de um objeto encontrado](images/06-detalhes-objeto.png)
<p align="center"><em>Figura 6. Detalhes de um objeto. A partir desta tela o usuário inicia a conversa com quem fez o cadastro ("Falar com o Dono" ou "Falar com quem achou").</em></p>

![Sala de chat entre quem perdeu e quem achou](images/07-chat.png)
<p align="center"><em>Figura 7. Chat entre quem perdeu e quem encontrou o objeto. As mensagens novas são carregadas a cada 5 segundos.</em></p>

![Lista de conversas do usuário](images/08-minhas-conversas.png)
<p align="center"><em>Figura 8. Lista de conversas do usuário.</em></p>

![Tela de notificações com um objeto parecido](images/09-notificacoes.png)
<p align="center"><em>Figura 9. Notificações. O aviso é gerado quando alguém cadastra um objeto encontrado parecido com um objeto perdido.</em></p>

<p align="center">
  <img src="images/10-celular-inicio.png" alt="Página inicial no celular" width="300">
</p>
<p align="center"><em>Figura 10. Página inicial em um celular.</em></p>

## Tecnologias utilizadas

O front-end foi desenvolvido em Vue 3, com Vite, Vue Router e Pinia. O back-end usa Django REST Framework, com autenticação por JWT e banco de dados SQLite. O código-fonte e as instruções de execução estão no [README do repositório](https://github.com/Alfacc/Achados-e-Perdidos-UFU).

## Estrutura do relatório

1. **Introdução** (esta página)
2. [[Requisitos]]
3. [[Gestão do Projeto|Gestão-do-Projeto]]
4. [[Análise e Projeto do Software|Análise-e-Projeto-do-Software]]
5. [[Conclusão]]
