# Deploy — Produção (Guia Estratégico)

Objetivo: orientar um deploy seguro, escalável e com custo otimizado.

Opções recomendadas
- Frontend: Vercel (SSR) para Next.js 14 — implantações integradas e CDN.
- Backend: ECS/Fargate (ECR containers) ou AWS Lambda (via API Gateway + ASGI adapter) para zero-management.
- Worker: ECS com tasks (possibilidade de instâncias EC2/GPU) ou cluster Kubernetes se preferir.
- Storage e CDN: S3 + CloudFront.

Checklist de pré-deploy
- [ ] Variáveis de ambiente definidas em Secrets Manager / Parameter Store
- [ ] Bucket S3 com política correta (bloquear public write), lifecycle rules para tiles antigos
- [ ] DB com backups automáticos e snapshots (RDS / Neon)
- [ ] Redis em ElastiCache com segurança de VPC
- [ ] TLS/HTTPS em todas as camadas (ALB / API Gateway / CloudFront)
- [ ] Monitoramento configurado (CloudWatch / Prometheus + Grafana)
- [ ] WAF / DDoS mitigation (opcional: AWS Shield)

Exemplo de pipeline (alto nível)
1. CI: build container images para backend/worker e push para ECR; build frontend e deploy para Vercel.
2. Infra as Code: terraform apply para provisionar RDS, S3, CloudFront, roles, etc.
3. Migrations: executar migrations do DB como step em pipeline controlado.
4. Smoke tests: endpoints health + página principal.
5. Promover traffic e monitorar.

Healthchecks importantes
- / (root) do backend retorna status e timestamp
- /health para checagem de DB/Redis/S3
- Worker: monitorar fila Redis e tasks pendentes

Rollback
- Tags imutáveis nas imagens; em caso de erro, reverter para tag anterior e redeploy.

Segurança operacional
- Não colocar credenciais no código. Use secrets manager e roles IAM com princípio do menor privilégio.

Links e recursos
- Exemplo Terraform (pasta infra/terraform): [infra/terraform/](https://github.com/RicardoVitamedic/catalogo-agil/tree/master/infra/terraform)
- Docker Compose para testes locais: [docker-compose.yml](https://github.com/RicardoVitamedic/catalogo-agil/blob/master/docker-compose.yml)