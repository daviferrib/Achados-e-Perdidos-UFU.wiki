As dez histórias planejadas foram entregues em quatro sprints. Abaixo estão as principais lições e dificuldades do projeto.

## Lições aprendidas

### 1. Quebrar as histórias em subtarefas
- Uma história como "quero cadastrar um objeto que perdi" parece uma tarefa só, mas envolve a tabela no banco, a rota da API, a tela e a ligação entre elas.
- Dividir cada história em quatro ou cinco subtarefas deixou claro o que precisava ser feito e facilitou repartir o trabalho.
- Também ficou fácil ver quanto faltava para fechar a sprint.

### 2. Separar o front-end do back-end
- Com a API separada das telas, cada parte pôde ser desenvolvida e testada por conta própria.
- Em compensação, os dois lados precisam combinar antes o formato dos dados.
- Quando usaram nomes diferentes para a mesma informação, como aconteceu entre duas sprints, a tela parou de funcionar até os nomes serem alinhados.

### 3. Usar o banco de dados por meio do ORM
- No Django, as tabelas são escritas como classes, e o próprio framework cria e altera o banco por meio das migrations, sem SQL escrito à mão.
- Uma boa modelagem economiza trabalho: uma única tabela de objetos atende tanto os perdidos quanto os encontrados.

### 4. Garantir a segurança no servidor
- A validação feita na tela melhora a experiência do usuário, mas não protege o sistema, porque qualquer pessoa pode enviar dados direto para a API.
- Por isso, as regras importantes ficam no back-end: só e-mails da UFU podem se cadastrar, o dono do objeto é sempre o usuário logado e somente quem cadastrou pode marcar o objeto como devolvido.

## Dificuldades encontradas

### 1. Chat em tempo real
- **Problema:** fazer as mensagens aparecerem na hora para as duas pessoas exige uma tecnologia própria, mais complexa de configurar.
- **Solução:** a tela do chat pergunta ao servidor a cada 5 segundos se chegou mensagem nova. Não é instantâneo, mas atende bem a uma conversa sobre a devolução de um objeto.

### 2. Definir quando dois objetos são parecidos
- **Problema:** para avisar alguém, o sistema precisa decidir sozinho se um objeto encontrado se parece com o que a pessoa perdeu, e "parecido" é uma ideia vaga.
- **Solução:** a ideia virou três regras simples. Os objetos precisam ser da mesma categoria, o objeto precisa ter sido encontrado na mesma data da perda ou depois, e os textos precisam ter palavras em comum.

### 3. Ambiente diferente em cada computador
- **Problema:** cada integrante tinha versões e configurações diferentes, e o projeto que funcionava em uma máquina às vezes não rodava em outra.
- **Solução:** o README ganhou um passo a passo para instalar e rodar o projeto, e as versões das bibliotecas ficaram registradas em arquivos do próprio projeto. O README também avisa que é preciso atualizar o banco e as bibliotecas sempre que se baixa uma versão nova do código.
