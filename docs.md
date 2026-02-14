### Notas
cadastro
login
crud de notas

## Banco
User
- password: String
- email: String
- name: String
- id: integer

Notes
- created at: datetime
- summary: text
- vibe: String
- wrote by: integer (referência ao usuário)

Frameworks que usam MVC

browser (rota) -> processador -> UI
rota -> controller (notes) -> Model -> controller -> view

