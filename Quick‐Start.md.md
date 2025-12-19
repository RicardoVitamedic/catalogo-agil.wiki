# Quick Start — Desenvolvimento Local

Objetivo: rodar rapidamente o monorepo (frontend, backend, worker, DB) usando Docker Compose.

Pré-requisitos
- Docker & Docker Compose
- (Opcional) Node.js para rodar frontend sem Docker
- (Opcional) Python 3.11 para backend/worker sem Docker

Passos rápidos (recomendado)
1. Clone
   git clone https://github.com/RicardoVitamedic/catalogo-agil.git
   cd catalogo-agil

2. Copie variáveis de ambiente
   cp .env.example .env
   - Configure ao menos `DB_PASSWORD` e `S3_BUCKET` (ou deixe local)

3. Build & Up
   docker-compose up --build

Serviços disponíveis
- Frontend Next.js: http://localhost:3000
- Backend FastAPI: http://localhost:8000 (docs em /docs)
- Postgres: 5432
- Redis: 6379
- Worker (Celery)

Comandos úteis
- Ver logs do backend:
  docker-compose logs -f backend
- Executar migrações/seed (se existirem):
  docker-compose exec backend bash
  # dentro do container: python manage.py migrate (exemplo)

Rodando sem Docker (opcional)
- Backend:
  python -m venv .venv
  source .venv/bin/activate
  pip install -r backend/requirements.txt
  uvicorn app.main:app --reload --port 8000

- Frontend:
  cd frontend
  npm install
  npm run dev

Upload de exemplo via curl
curl -X POST "http://localhost:8000/api/v1/catalogs" \
 -F "name=Meu Catalogo" \
 -F "pdf_file=@/caminho/para/catalogo.pdf"

Referências no repositório
- [docker-compose.yml](https://github.com/RicardoVitamedic/catalogo-agil/blob/master/docker-compose.yml)
- [README.md](https://github.com/RicardoVitamedic/catalogo-agil/blob/master/README.md)