
```mermaid
classDiagram
    class Autor{
        -Long id
        -String nome
    }
    class Livro{
        -Long id
        -String titulo
        -String isbn
        -String sinopse
    }
    class Leitor{
        -Long id 
        -String nome 
        -String biografia
    }
    class Usuario{
        -Long id 
        -String email
        -String senha
        -PapelUsuario papel
    }
    class Leitura{
        -Long id
        -StatusLeitura statusLeitura
    }
    class Progresso{
        -Long id
        -Integer paginaFinal
        -DateTime dataHora
        -String comentario
    }
    class Avaliacao{
        -Long id
        -Integer nota
        -String comentario
    }
    class PapelUsuario{
        ADMINISTRADOR
        LEITOR
    }
    class StatusLeitura{
        LENDO
        DESEJO_LER
        LIDO
        PAUSADO
    }
    Autor "1" -- "*" Livro
    Leitor "1" -- "0..1" Usuario
    Leitura "1" -- "0..*" Leitor
    Leitura "1" -- "0..*" Livro
    Progresso "0..*" -- "1" Leitura
    Avaliacao "0..1" -- "1" Leitura
```