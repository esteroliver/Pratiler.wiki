# Requisitos Funcionais
| Código | Nome | Descrição | Prioridade | Autor(es) |
|-|-|-|-|-|
| RF01 | Cadastrar leitor | Deve ser possível que o sistema permita o cadastro de novos leitores para que possam acessar o sistema, desde que o e-mail do usuário que estiver se cadastrando não tenha sido previamente cadastrado no sistema | <kbd>Alta</kbd> | Visitante |
| RF02 | Autenticar usuário | Deve ser possível que usuários cadastrados no sistema possam realizar autenticação para acessar as demais funcionalidades da aplicação | <kbd>Alta</kbd> | Leitor |
| RF03 | Adicionar livro à estante | Deve ser possível que o leitor possa adicionar livros às suas estantes, para que ele possa organizar suas leituras | <kbd>Alta</kbd> | Leitor |
| RF04 | Estantes do leitor | Deve ser possível que o leitor tenha 4 tipos de estantes às quais ele possa adicionar livros, sendo elas: lendo, desejo ler, lidos e pausados | <kbd>Alta</kbd> | Leitor |
| RF05 | Estante "desejo ler" | Deve ser possível que na estante "desejo ler" haja apenas livros nos quais o leitor ainda não teve nenhum progresso | <kbd>Média</kbd> | Leitor |
| RF06 | Estante "lendo" | Deve ser possível que na estante "lendo" haja apenas livros nos quais o leitor ainda não teve nenhum progresso e livros nos quais o leitor iniciou a leitura, mas que ainda não foram finalizados | <kbd>Média</kbd> | Leitor |
| RF07 | Estante "lidos" | Deve ser possível que na estante "lidos" haja apenas livros que tenham sido finalizados pelo leitor e livros que, além de terem sido finalizados, também possuam avaliação do leitor | <kbd>Média</kbd> | Leitor |
| RF08 | Estante "pausados" | Deve ser possível que na estante "pausados" estejam livros nos quais o leitor iniciou algum progresso, mas decidiu por marcá-lo como pausado em algum momento. O livro pausado só sairá dessa estante para a estante "lendo" caso o leitor decida reiniciar a leitura, o que ele decide no detalhamento do livro | <kbd>Média</kbd> | Leitor |
| RF09 | Remover livro da estante | Deve ser possível que, em qualquer estante, o leitor possa remover os livros que desejar. Essa ação apaga o progresso do leitor com o livro | <kbd>Média</kbd> | Leitor |
| RF10 | Adicionar livro à estante | Deve ser possível que, em qualquer estante (com exceção da estante "pausados"), o leitor possa adicionar os livros que desejar. Para o caso da estante lidos, o progresso da leitura irá para 100%, tendo a possibilidade de o leitor realizar a avaliação do livro | <kbd>Alta</kbd> | Leitor |
| RF11 | Detalhamento do livro | Deve ser possível que o sistema detalhe as informações de um livro e da leitura realizada, exibindo os dados do livro, se ele está em alguma estante e em qual estante ele está, e o progresso que o leitor teve com esse livro, se existir |<kbd>Alta</kbd> | Leitor |
| RF12 | Adicionar progresso | Deve ser possível que o leitor possa adicionar progresso aos livros que estão na estante "lendo" ou "desejo ler". No progresso, o leitor põe o número da página em que ele parou a leitura, precisando ser maior que 0 e maior que a página final do último progresso criado, e um comentário (opcional) no qual ele diz o que está achando da leitura | <kbd>Alta</kbd> | Leitor |
| RF13 | Editar progresso | Deve ser possível que o leitor possa editar o progresso cadastrado. Caso ele deseje editar o número de páginas lidas, isso só poderá ser feito no progresso mais recente; nos demais, será possível editar apenas o comentário | <kbd>Baixa</kbd> | Leitor |
| RF | Realizar avaliação | | | |
| RF | Apagar avaliação | | | |
| RF | Pesquisar livro | | | |
| RF | Registrar Jornada Literária | | | |
| RF | Editar perfil | | | |
| RF | Deletar perfil | | | |
