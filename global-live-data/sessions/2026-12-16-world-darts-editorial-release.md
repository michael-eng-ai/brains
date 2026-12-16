---
tipo: sessao
projeto: global-live-data
resumo: "Guia Mundial de Dardos PT/EN/ES publicado com CI e Production verificados."
tags: [global-live-data, sessao, editorial, release, qualidade]
atualizado: "2026-12-16"
data: "2026-12-16"
ia: codex
maquina: macos
---

# Mundial de Dardos: sets e desempate

## Objetivo e estado
Uma pauta publicada pela PR99. Main/origin 9fb238708ce7871b37e2870931ee49c8b3825128 limpas, árvore igual ao head validado; ambos jobs PR/main, Production Ready no SHA exato e páginas conferidos. Recibos em [[release-status]].

## Decisões e evidências
Uma pesquisa dos seis mercados; artigo 76 original EN/PT/ES com três fontes primárias e divulgação de IA/ausência de revisão humana. Tema distinto do Grand Slam anterior: sets e exceção do desempate. Filtro Darts e índice existentes. Ledger/limites em [[editorial-publishing]]; testes e leituras mobile/desktop em [[validation-workflow]].

## O que evitar
Não somar legs para determinar vencedor em sets. Não aplicar o prolongamento a todo set empatado ou atribuir resultado ao jogador da query. Não usar shell JavaScript como apuração. Abrir sessão pública nova para evitar prefetches localhost. Favicon 404 conhecido fica registrado, sem relaxar gates do projeto.

## Próximo passo
Retomar rotina com cérebro/main sincronizados e árvore livre. Uma pesquisa dos seis mercados, no máximo uma pauta verificável e distinta entre 76 artigos; pular se insuficiente/sensível. TSE permanece separado, dados válidos preservados.

## Prompt inicial
1. Leia AGENTS.md, docs/EDITORIAL.md e este handoff; sincronize cérebro/main e confira Git.
2. Node 24: uma pesquisa US BR GB ES JP IN e comparação com os 76 artigos.
3. Escolha no máximo uma pauta útil com fontes primárias, datas e cálculos conferidos; temas sensíveis exigem revisão humana.
4. Complete testes/UI/PR anexada/dois jobs/merge/Ready/SHA/páginas, salve e sincronize o cérebro, sem mudar frequência ou escopo.

## Conexoes
- [[index]] - Mapa do projeto.
- [[current]] - Estado vigente.
- [[historico]] - Cronologia.
- [[editorial-publishing]] - Pauta e limites.
- [[release-status]] - Recibos remotos.
- [[validation-workflow]] - Checks e ressalvas.
