# Arquitetura Técnica — Resumo Estratégico

Objetivo: explicar de forma clara o desenho arquitetural, responsabilidades dos componentes e decisões de tecnologia.

Visão geral
- Frontend: Next.js 14 (SSR) — SEO com JSON-LD e páginas de catálogo server-rendered.
- Backend: FastAPI (Python 3.11) — API REST, gestão de catálogo, endpoints de metadata e orders.
- Worker: Celery + Redis — pipeline de processamento (pdftoppm → libvips → OCR → YOLO).
- Storage: AWS S3 (assets) + CloudFront (CDN).
- Banco: PostgreSQL (RDS/Neon).
- Cache / Filas: Redis / ElastiCache.
- Infra: Containers (ECS/Fargate) ou Vercel (frontend SSR) + Terraform para infraestrutura.

Diagrama (resumo)
- Clientes (Browser / Mobile / WhatsApp) → CloudFront → Frontend (Next.js) / Backend (FastAPI)
- Backend ↔ PostgreSQL, Redis, S3
- Worker (Celery) consome filas Redis, processa PDFs, grava tiles em S3 e metadata no DB

Decisões técnicas e justificativas
- SSR (Next.js) para SEO e performance organica (JSON-LD + ItemList).
- Libvips + tiles multiresolução para streaming de imagens em grandes catálogos (economia de banda).
- YOLOv8 + Tesseract OCR para automação de hotspots — reduz custo manual.
- FastAPI para velocidades de dev, tipagem e ASGI (compatível com uvicorn/gunicorn).

Pontos de atenção operacionais
- Workers podem exigir GPU para desempenho ideal do YOLO; considerar cluster com instâncias GPU.
- Versionar / taguear modelos ML e manter reprodutibilidade (S3 ou registry).
- TTL e sharding de tiles no S3 para facilitar limpeza.

Links úteis
- Arquitetura textual e diagrama ASCII no README/index: [index.html (diagrama)](https://github.com/RicardoVitamedic/catalogo-agil/blob/master/index.html)
- Estrutura do código: seção "Estrutura do Repositório" no README: [README.md](https://github.com/RicardoVitamedic/catalogo-agil/blob/master/README.md)

Recomendações de evolução
- Separar serviços em microservices pequenos (catalog metadata, orders, analytics) quando houver necessidade de escala independente.
- Avaliar uso de edge-caching para viewer (CDN + cache-control adequado).