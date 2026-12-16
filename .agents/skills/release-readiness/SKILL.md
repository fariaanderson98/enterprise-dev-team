---
name: release-readiness
description: "Preparar release, CI/CD, deploy, rollback e prontidão operacional sem publicar sem autorização."
---
# release-readiness

1. Identificar versão/commit, artefatos, ambientes, dependências, contratos e migrações.
2. Coletar resultados reais de build, lint, types, testes, scans e revisão; marcar checks ausentes.
3. Definir rollout progressivo, smoke tests, SLIs, thresholds acordados, owners, monitoramento, rollback/forward recovery e backup.
4. Emitir go/no-go: bloquear risco crítico/alto não aceito, quebra de contrato, teste crítico falho ou recuperação inviável; registrar autorização pendente.

Respeite AGENTS.md; informe decisões não confirmadas e verificações não realizadas.

Use o modelo em `references/release-gate.md` para estruturar a entrega.
