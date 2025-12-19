# Segurança — Boas práticas e disclosure

Boas práticas
- Nunca commitar credenciais (AWS keys, senhas). Use `.env.example` para variáveis necessárias e secrets manager em produção.
- Variáveis sensíveis em CI: use secret store do provedor (GitHub Actions Secrets, AWS Secrets Manager).
- Roles IAM com menor privilégio: limite permissões S3 / RDS / SQS.

Gerenciamento de dependências
- Rodar scans de vulnerabilidade (dependabot, Snyk, pip-audit/npm audit)
- Atualizar dependências críticas com prioridade

Responsible Disclosure
- Abra uma issue marcada `security` privadamente (usar GitHub's private security advisories) ou contate o mantenedor via e-mail se preferir privacidade:
  - Maintainer: Ricardo (https://github.com/RicardoVitamedic)

Resposta a incidentes
1. Isolar serviço afetado (ex: rotas / tasks)
2. Recolher logs, timeline e origem
3. Notificar stakeholders e, se aplicável, clientes
4. Remediar (revert, patch) e aplicar post-mortem

Checklist para release seguro
- Secrets rotacionados e configurados via secrets manager
- Scans de dependências executados e analisados
- TLS válido configurado (CloudFront/ALB)
- Políticas CORS revisadas (não usar "*” em produção sem razões)