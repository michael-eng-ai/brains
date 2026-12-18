---
tipo: sessao
projeto: global-live-data
resumo: "Carabao Cup publicado em três idiomas, com CI/Ready/páginas verificados."
tags: [global-live-data, sessao, editorial, release, qualidade]
atualizado: "2026-12-18"
data: "2026-12-18"
ia: codex
maquina: macos
---

# Carabao Cup: confrontos e semanas

## Objetivo e estado
Uma pauta publicada, artigo 81, PR104. Main/origin 10de922c30db9ed2989bd08c5873fe49aa665869 limpas; ambos jobs PR/main, Production Ready e páginas conferidos. [[release-status]].

## Decisões
Quatro referências primárias suportam confrontos e semanas, sem inventar horários. EFL forneceu corpo no HTML público; handbook disponível é antigo e não suporta regras atuais. Ledger em [[editorial-publishing]], verificações em [[validation-workflow]].

## Impedimentos e limites
Conector Vercel 403: painel autenticado verificou Ready. Anexo PR104 recusado pelo limite de 100 anexos; informar link, não remover anexos. Não transformar data inicial da semana em dia de cada jogo. TSE PE/1 bloqueado continua separado, sem nova tentativa; [[2026-12-18-tse-pe-retention-blocked]].

## Próximo passo
Sincronizar cérebro/main e conferir árvore livre. Uma pesquisa de seis mercados, no máximo uma pauta nova entre 81 artigos; pular quando duplicada, sensível ou insuficiente. TSE mantém gates de retenção. Não mudar cadência/escopo.

## Prompt inicial
1. Leia AGENTS.md, docs/EDITORIAL.md e este handoff; sincronize cérebro/main e confira estado/processos.
2. Node24: pesquise US BR GB ES JP IN uma vez e compare 81 artigos.
3. Apure no máximo uma pauta útil com fontes primárias; conclua testes/UI/PR/dois jobs/merge/Ready/SHA/público.
4. Salve/sincronize cérebro e avise apenas publicação, falha relevante ou ação necessária.

## Conexoes
- [[index]] - Mapa.
- [[current]] - Estado.
- [[historico]] - Cronologia.
- [[editorial-publishing]] - Pauta.
- [[release-status]] - Recibos.
- [[validation-workflow]] - Checks.
- [[2026-12-18-tse-pe-retention-blocked]] - Impedimento TSE separado.
