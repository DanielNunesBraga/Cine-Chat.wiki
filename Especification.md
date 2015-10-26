## Pretende-se uma plataforma web para utilizadores que permita:

1. Que estes se autentiquem no sistema (Através de registo, facebook, google+);
Necessário Login para aceder às listas de filmes e poder entrar em canais de chat criados por utilizadores; 
O canal “Geral” será disponibilizado para utilizadores não autenticados assim como canais dos vários géneros que não necessitem de idade superior a 16 anos;
Pode ser feita a pesquisa de filmes sem autenticação mas os resultados ficam limitados a um “rate” menor de 16 anos;

2. Os utilizadores podem criar uma lista de filmes do seu interesse divididos pelos vários géneros: (Comédia, ação, animação, etc.)
Existência de um sistema que permita procurar um filme pelo seu titulo e adiciona-lo a lista automaticamente no género a que este pertence;
Não permitir a procura de filmes com um “rate” superior à idade do utilizador;
No caso do filme ainda não ter saído, será apresentado um contador e avisa o cliente logo que este esteja disponível no cinema;
O utilizador pode marcar o filme como “visto” ou “não visto”;
Na listagem dos filmes, estes estão divididos pelos diversos géneros. Só estará disponível um género para o qual o utilizador adicionar pelo menos um filme;
O utilizador pode recomendar o filme a outro utilizador;
Dos filmes guardados em listas de utilizadores, pode se dar uma classificação (likes/unlikes);
Poder verificar as estatísticas dos filmes mais escolhidos;


3. Esteja disponível um chat para que os vários utilizadores possam conversar:

Este chat vai estar dividido em vários géneros de filmes, deverá ser semelhante a:
- Geral:
- Aventura;
- Comédia;
- Ação;
- Terror (maiores de 16 anos);
- Animação;
- Drama;
- Crime (maiores de 16 anos);
- Desporto;
- XXX (Utilizadores autenticados e maiores de 18);
- etc.

Dentro destas categorias o utilizador pode criar outros canais relacionados com os filmes 	desse género;
Os canais criados pelos utilizadores podem ser privados ou públicos;
Os canais privados é necessário uma password ou um convite do administrador 

No chat deverá ser possível enviar imagens (através de url ou ficheiro se este for menor que 2MB);
Será possível procurar canais de chat (ex. Procurar pelo nome de um filme, se houver um canal com o mesmo nome, este é apresentado nos resultados);
Será possível listar a árvore de todos os canais de chat;
Um utilizador só pode criar/entrar (n)um total de 3 canais;
Após uma inatividade de 3 horas do utilizador na plataforma, é terminada a sessão em todos os canais que este tenha entrado;
Um canal criado pelos utilizadores que se encontre vazio, é fechado;
Se o Administrador sair do canal, automaticamente é atribuída a administração ao utilizador que se encontra ativo à mais tempo;
Um administrador pode forçar um utilizador a sair do canal;
Um administrador pode fechar o canal;
Um administrador pode colocar outro utilizador do seu canal como administrador abdicando do encargo. Neste caso se o antigo administrador sair do canal, não será atribuído automaticamente o encargo a menos que o administrador selecionado abandone também o canal;
Dentro de um canal, o utilizador pode enviar mensagem privada a outro;
Um utilizador pode notificar o administrador que outro utilizador se encontra com uma atitude incorreta;
É permitido a utilização de emoticons;

4. Se for possível, se existir um filme de interesse comum entre utilizadores e for criado um canal de chat para esse filme, se o canal for público, os utilizadores recebem um aviso da existência desse canal. No caso de canal privado, o utilizador administrador do canal recebe sugestões de utilizadores que gostem do mesmo filme para o qual o canal que foi criado. 

## Funcionalidades

### Catalogo Online de Filmes:
   **Sub-funcionalidades**

   - Registar filmes na base de dados
   - Editar informação dos filmes
   - Criar “a minha” lista de filmes
	
### Chat Online:
    **Sub-funcionalidades**

  -  Pesquisar chat (publico/privado)
  -  Criar chat (publico/privado)
  -  Entrar num chat (publico/privado)
  -  Enviar imagens
  -  Enviar emotions
  -  Convidar utilizador para chat (publico/privado)

![Diagrama de Actividades Login](<iframe src="https://drive.google.com/file/d/0B6LCjycGXWpzbWg2eW9odHgwY1k/preview" width="640" height="480"></iframe>)

![Diagrama Usecase](blob:https%3A//drive.google.com/18f64a2c-50be-4895-8673-08752d38062b)

![Diagrama de Classes](blob:https%3A//drive.google.com/00a66f13-daf5-4123-bd85-f163257364fa)