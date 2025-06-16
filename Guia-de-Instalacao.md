# Para rodar localmente a aplicação

**Pré-requisitos:**
- Docker e Docker Compose
- Node.js 18+
- Python 3.10+

**Passos para rodar localmente:**

1. Clone o repositório:
   ```sh
   git clone https://github.com/lealgabriel1/eng-sw.git
   cd eng-sw
   ```

2. Configure as variáveis de ambiente:
   ```sh
   cp .env.example .env
   # edite e inclua as senhas
   ```

3. Instale dependências do frontend:
   ```sh
   cd frontend
   npm install
   ```

4. Instale dependências do backend:
   ```sh
   cd ../backend
   pip install -r requirements.txt
   ```

5. Suba os serviços:
   ```sh
   docker-compose up --build -d
   ```

**Acesso:**
- Frontend: http://localhost:3001
- API/Swagger: http://localhost:8000/docs

**Deploy em produção:**
- Siga os mesmos passos em uma VM (EC2) e use domínio configurado.