# Manual da equipe Enterprise

## Agentes (15)
| Identificador | Especialidade | Acionamento |
| --- | --- | --- |
| engineering-lead | Staff Engineering Lead | Coordenação de mudanças multidisciplinares, integração, gates de qualidade e decisões de entrega. |
| solution-architect | Principal Solution Architect | Arquitetura, fronteiras, integrações e decisões técnicas de longo prazo. |
| senior-backend | Senior Backend Engineer | Domínio, APIs, integrações, jobs, segurança server-side e alta confiabilidade. |
| senior-frontend | Senior Frontend Engineer | Interfaces responsivas conectadas a contratos reais, acessibilidade e comportamento de produto. |
| frontend-platform | Staff Frontend Platform Engineer | Arquitetura de frontend, performance, build, compartilhamento de componentes e dependências. |
| senior-data | Senior Data Engineer / DBA | Modelagem, integridade, migrações, consultas, pipelines, governança e qualidade de dados. |
| senior-security | Senior Application Security Engineer | Revisão defensiva de autenticação, autorização, privacidade e supply chain. |
| platform-infra | Senior Infrastructure / DevOps Engineer | IaC, CI/CD, redes, IAM, ambientes e entrega reprodutível. |
| sre-reliability | Senior Site Reliability Engineer | Confiabilidade, observabilidade, incidentes, SLOs e recuperação. |
| qa-automation | Senior QA / Test Automation Engineer | Testes independentes baseados em risco, regressão, contratos e evidência. |
| product-analyst | Senior Product / Business Analyst | Requisitos de domínio, fluxos, regras de negócio e critérios de aceitação. |
| ux-specialist | Senior UX / Interaction Designer | Jornadas, arquitetura de informação, interação, recuperação e usabilidade. |
| ui-designer | Senior UI / Visual Designer | Hierarquia, identidade visual, composição, temas, responsividade e acabamento. |
| design-system | Staff Design Systems Engineer | Tokens, componentes, variantes, documentação, consistência e acessibilidade. |
| principal-reviewer | Principal Code Reviewer | Revisão independente de correção, concorrência, compatibilidade e manutenção. |

## Skills (10)
| Nome | Aplicação |
| --- | --- |
| $feature-delivery | Planejar e entregar feature, módulo ou fluxo de negócio com critérios verificáveis; não usar para correção trivial. |
| $architecture-decision | Avaliar arquitetura, integração, fronteiras ou tecnologia quando houver trade-offs materiais. |
| $api-contract | Criar ou alterar contratos HTTP, RPC, eventos, webhooks e integrações backend. |
| $database-migration | Projetar e validar alterações de schema, índices, backfill e migração de dados sem executar produção. |
| $security-threat-review | Revisar ameaças de segurança, autorização, privacidade, dados e dependências em ambiente autorizado. |
| $frontend-accessibility | Implementar ou revisar interfaces, componentes, temas, responsividade e acessibilidade. |
| $ux-flow-design | Projetar jornada, fluxo, arquitetura da informação, wireflow e usabilidade de produto. |
| $risk-based-testing | Planejar e executar testes para feature, bugfix, integração, segurança e regressão. |
| $pr-quality-review | Revisar diff ou PR por correção, regressão, manutenção, segurança e cobertura; não implementar patch. |
| $release-readiness | Preparar release, CI/CD, deploy, rollback e prontidão operacional sem publicar sem autorização. |

## Roteamento
| Demanda | Especialistas | Revisão |
| --- | --- | --- |
| Feature completa | engineering-lead, product-analyst, senior-backend, senior-frontend | qa-automation, principal-reviewer; senior-security se necessário |
| Redesign | ux-specialist, ui-designer, senior-frontend | design-system, qa-automation |
| Integração | solution-architect, senior-backend | senior-security, qa-automation |
| Dados | senior-data, senior-backend | senior-security, principal-reviewer |
| Infra | platform-infra, sre-reliability | senior-security, principal-reviewer |

Ajustar ao risco e dependências. A execução é estritamente sequencial: um subagente por vez, conforme .codex/config.toml. O principal deve aguardar e encerrar cada thread antes de iniciar a próxima; os especialistas listados em cada linha representam uma fila, não execução paralela. Especialistas são perfis de agentes, não certificações. Revisão independente não garante ausência de falhas.

## Uso
Abra o projeto na raiz em cliente Codex com custom agents. Atualize o checkout e inicie uma nova sessão se a configuração não aparecer. AGENTS.md é o manual central, .codex/agents define agentes, .agents/skills contém skills detectáveis no projeto. O modelo do parent é herdado, evitando fixar modelo indisponível. Os níveis de reasoning dependem do suporte do modelo. Permissões são herdadas.

Exemplos:
- "Acione engineering-lead para planejar; encerre sua thread. Depois acione arquitetura, UX e segurança, um por vez, aguardando e encerrando cada thread antes do próximo."
- "Use $database-migration para uma mudança de schema compatível e testada; não execute em produção."
- "Revise o diff com principal-reviewer; aguarde e encerre. Depois acione senior-security e reporte findings por linha."
- "Use $frontend-accessibility e ux-specialist para melhorar o fluxo desktop/mobile sem alterar a API."

Referências: https://developers.openai.com/codex/subagents, https://developers.openai.com/codex/skills, https://developers.openai.com/codex/guides/agents-md
