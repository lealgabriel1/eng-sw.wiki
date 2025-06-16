# Tabelas principais:

**usuarios**  
- id (PK)
- nome
- email
- endereco

**oportunidades**  
- id (PK)
- titulo
- descricao
- local

**inscricoes**  
- id (PK)
- usuario_id (FK)
- oportunidade_id (FK)
- data_inscricao

Relacionamentos:
- Um usuário pode ter várias inscrições.
- Uma oportunidade pode receber inscrições de vários usuários.
