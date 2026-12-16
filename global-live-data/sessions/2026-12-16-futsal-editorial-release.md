---
tipo: sessao
projeto: global-live-data
resumo: "Guia futsal PT/EN/ES publicado; CI, Ready e leitura pública conferidos."
tags: [global-live-data, sessao, editorial, release, qualidade]
atualizado: "2026-12-16"
data: "2026-12-16"
ia: codex
maquina: macos
---

# Guia futsal publicado

## Objetivo e estado
Uma pauta nova e verificável a partir da pesquisa atual. Artigo 74 publicado pela PR97; main/origin d71628779e5e22e55656a80e7641a58a01a0c7d6 limpas. CI PR/main, Production Ready no SHA exato e páginas públicas verificados. Recibos na PR e [[release-status]].

## Decisões e evidências
Uma pesquisa exit0/seis mercados. Lead espanhol, quatro fontes e limites em [[editorial-publishing]] e docs/editorial/2026-12-16-futsal-clock.md. Futsal é filtro de leitura, sem placar ou novo serviço. Texto original PT/EN/ES com IA/ausência de revisão humana divulgadas.
Checks, inspeção mobile/desktop local/pública, no-JS e preservação histórica em [[validation-workflow]]. Sem aquisição TSE; a revisão PR95 continua válida.

## O que evitar
Não transportar a redação abreviada da UEFA sobre pedidos de tempo sem as condições da regra FIFA. Não reproduzir a referência histórica inconsistente da prévia RFEF nem inferir resultado/causa da tendência. O mapa de ícones deve acompanhar o novo filtro; o typecheck detectou e a correção passou.

## Próximo passo
Retomar a rotina normal, sem mudar cadência: cérebro/main sincronizados e árvore livre; uma pesquisa dos mercados e no máximo uma pauta útil não duplicada entre 74 artigos. Pular se insuficiente ou sensível. TSE segue a rotina separada.

## Prompt inicial
1. Leia AGENTS.md, docs/EDITORIAL.md e este handoff; sincronize cérebro/main e confira Git.
2. Use Node 24 para pesquisar US BR GB ES JP IN uma vez e comparar com 74 artigos.
3. Selecione no máximo uma pauta verificável com fontes primárias; temas sensíveis exigem revisão humana.
4. Siga testes/UI/PR anexada/dois jobs/merge/Production Ready/SHA/páginas; salve/sincronize cérebro sem mudar frequência ou escopo.

## Conexoes
- [[index]] - Mapa do projeto.
- [[current]] - Estado vigente.
- [[historico]] - Cronologia.
- [[editorial-publishing]] - Pauta, fontes e limites.
- [[release-status]] - Commits, CI e Production.
- [[validation-workflow]] - Checks e limites.
