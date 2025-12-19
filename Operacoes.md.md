# Operações — Runbook e Monitoramento

Runbook rápido (incidentes comuns)

1. Backend indisponível
   - Verificar logs: docker-compose logs -f backend OR CloudWatch / container logs
   - Checar health endpoint: GET /health
   - Checar conexões com DB (variável DATABASE_URL) e Redis (REDIS_URL)

2. Worker com backlog
   - Verificar Redis: número de mensagens em filas (INFO, monitoramento)
   - Logs do worker (Celery): erros em tarefas de OCR / YOLO (dependências nativas)
   - Reiniciar tasks com retry; avaliar escala de workers

3. Erros de processamento (PDF → tiles)
   - Verificar permissões S3 (upload)
   - Checar presença de dependências nativas (libvips, pdftoppm, tesseract)
   - Validar arquivos de entrada (PDF corrompido)

Monitoramento essencial
- Uptime / Health checks: backend /health
- Latência de API: percentis P50/P95/P99
- Taxa de erro 5xx
- Fila Redis: tamanho e tempo médio de processamento
- Utilização de workers (CPU/GPU, memória)

Alertas sugeridos
- Backend 5xx rate > 1% por 5min
- Worker queue > 1000 jobs
- Failed jobs > X em 10min
- Disk usage S3 bucket storage acima do esperado

Backups & Retenção
- Postgres: snapshots diários + retenção de 7-30 dias (conforme política)
- S3: lifecycle para remover tiles antigos (ex: 90 dias) e arquivar (Glacier) se necessário

Procedimentos operacionais
- Deploys com migrações: aplicar migrations em janela de manutenção ou usar migrações que suportem rolling deploy.
- Manutenção de modelos ML: versionar e documentar rollback para modelos; testes A/B ao implantar novo modelo.

Segurança operational
- Rotacionar chaves AWS regularmente e usar roles temporárias (STS).
- Habilitar logging em CloudTrail para auditoria.