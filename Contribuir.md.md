# Contribuir — Guia para Colaboradores

Obrigado por contribuir! Siga estas diretrizes para agilizar code review e manutenção da qualidade.

Fluxo recomendado
1. Fork → branch feature/{descrição} → commit frequente → PR para `main`
2. PRs pequenos e focados; inclua descrição, screenshots (se UI) e checklist

Padrões de código
- Backend: Python 3.11, typing, PEP8, use black/isort/ruff
- Frontend: TypeScript, ESLint + Prettier, use React hooks com boas práticas
- Commits: Conventional Commits (feat/fix/chore/docs)

Testes
- Adicione testes unitários para lógica crítica
- Para tasks Celery, prefira coverage de integração em CI

Revisão de PR
- Mantenha CI verde (linters e testes)
- Link para issue correspondente (se houver)
- Documente breaking changes

Templates úteis
- Veja "Templates" nesta Wiki para issues e PRs prontos.

Contato e suporte
- Abra uma issue no repositório e marque com os labels apropriados
- Para mudanças grandes, abra uma RFC (issue com `rfc` no título) antes de implementar

Referências
- README principal: [README.md](https://github.com/RicardoVitamedic/catalogo-agil/blob/master/README.md)