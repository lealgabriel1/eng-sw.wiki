# (Principais Endpoints)

- `GET /api/vagas`  
  Lista todas as oportunidades de voluntariado  
  Exemplo de resposta:
  ```json
  [
    {
      "id": 1,
      "titulo": "Apoio em evento",
      "descricao": "Auxiliar na organização de evento para ONG X.",
      "local": "São Paulo - SP"
    }
  ]
  ```

- `GET /api/vagas/{id}`  
  Detalha uma oportunidade específica

- `POST /api/inscricao`  
  Realiza a inscrição do usuário em uma vaga  
  Exemplo de body:
  ```json
  {
    "usuario_id": 1,
    "oportunidade_id": 2
  }
  ```

- `GET /api/perfil/{usuario_id}`  
  Retorna dados do perfil do usuário

- `PUT /api/perfil/{usuario_id}`  
  Edita dados do perfil do usuário

Documentação Swagger:  
```
https://eng-sw.lealg.xyz:8000/docs
```