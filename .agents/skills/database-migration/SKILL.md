---
name: database-migration
description: "Projetar e validar alterações de schema, índices, backfill e migração de dados sem executar produção."
---
# database-migration

1. Identificar motor, schema, leitores, escritores, cardinalidade, integridade e volume conhecido.
2. Classificar risco de perda, lock, downtime e inconsistência; planejar expansão compatível, backfill em lotes e reconciliação antes do cutover.
3. Testar em DB descartável com nulos, duplicatas, interrupção, reexecução e query plan pertinente.
4. Entregar migração, verificação antes/depois, plano de recuperação, critério de abortar e aprovação pendente.

Respeite AGENTS.md; informe decisões não confirmadas e verificações não realizadas.

Use o modelo em `references/migration-plan.md` para estruturar a entrega.
