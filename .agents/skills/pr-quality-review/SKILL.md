---
name: pr-quality-review
description: "Revisar diff ou PR por correção, regressão, manutenção, segurança e cobertura; não implementar patch."
---
# pr-quality-review

1. Identificar base/head, ler diff, contexto e consumidores.
2. Traçar fluxo alterado, entradas, autorização, persistência, erros, compatibilidade e cobertura.
3. Confirmar que cada achado é introduzido pelo diff; registrar linha, impacto, reprodução e correção mínima; separar confiança da severidade.
4. Priorizar P0 crítico, P1 alto, P2 médio, P3 baixo; entregar approve/request-changes/blocked com evidências e lacunas.

Respeite AGENTS.md; informe decisões não confirmadas e verificações não realizadas.
