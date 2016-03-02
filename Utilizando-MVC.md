Vou ensinar o básico pra usar MVC neste projeto.

## Introdução
Primeiramente, devemos entender como funciona o MVC.

Ele consiste em:
- Controller

Nela está guardada toda a lógica que lida com as requisições do usuário, e seta variáveis para a VIEW
- View

Nela será renderizado o Template (HTML)
- Model

Nela, serão feitas as pesquisas no banco de dados

Toda vez que o site for acessado, um DISPATCHER lidará com a requisição e executará a função requisitada da Controller, e após executar a função, irá incluir o Template na página.

Então funciona da seguinte forma:
1. Usuário acessa localhost/index.php?Area=Noticias&action=detalhes&id=1
2. O Dispatcher.php lê a variável $_GET e identifica que a área acessada foi ***Notícias***, requisitando a ação da Controller ***detalhes***
3. O Dispatcher.php procura a Controller com o nome Noticias, instancia a classe dela numa variável, e chama a função detalhes() da classe Noticias
4. A funçao da classe Noticias é executada com toda sua lógica (setando ou não as variáveis que vão para o template)
5. O Dispatcher.php, após executar a função detalhes() da classe Noticias, inclui o template utilizando a classe da View

### Continuação
Quando chegarmos no nível de MVC, discutimos como transformar seu sistema em MVC