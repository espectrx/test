```mermaid
classDiagram
    direction LR

    %% ------------------ Produtos (Product) ------------------
    class Document{
        <<abstract>>
        +open()
        +save()
    }
    class TextDocument{
        +open()
        +save()
    }
    class SpreadsheetDocument{
        +open()
        +save()
    }

    Document <|-- TextDocument
    Document <|-- SpreadsheetDocument

    %% ------------------ Criadores (Creator) ------------------
    class Application{
        <<abstract>>
        +create_document() Document
        +new_document() Document
    }
    class TextApplication{
        +create_document() TextDocument
    }
    class SpreadsheetApplication{
        +create_document() SpreadsheetDocument
    }

    Application <|-- TextApplication
    Application <|-- SpreadsheetApplication

    %% ------------------ Relação de Criação ------------------
    %% Application.create_document() retorna um Document
    Application o.. Document : <<cria>>

    %% TextApplication.create_document() retorna um TextDocument
    TextApplication ..> TextDocument : <<cria>>

    %% SpreadsheetApplication.create_document() retorna um SpreadsheetDocument
    SpreadsheetApplication ..> SpreadsheetDocument : <<cria>>

    %% ------------------ Notas de Padrão (Opcional) ------------------
    note for Document "Interface/Product\n(Produto Abstrato)"
    note for Application "Classe Abstrata/Creator\n(Com Factory Method)"
