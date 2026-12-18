---
tipo: sessao
projeto: global-live-data
resumo: "Guia Fuji publicado; USD error, Lisboa e Brasileirao ready na amostra."
tags: [global-live-data, sessao, editorial, release, qualidade]
atualizado: "2026-12-18"
data: "2026-12-18"
ia: codex
maquina: macos
---

# Guia Fuji publicado

## Objetivo e estado
Uma pauta, artigo 83, PR106. Main/origin e46aaf8eed87ba2a50fc83be8b3094d8079dfb7d limpas. Dois jobs PR/main, Production Ready/SHA exato e seis paginas publicas verificados em [[release-status]].

## Decisoes e limites
Quatro fontes primarias organizador/RUNNET, tres idiomas, exemplos ficticios verificados. Ledger e rejeicoes em [[editorial-publishing]]. Testes/UI e preservacao historica em [[validation-workflow]]. Sem resultados individuais ou promessa de certificado final. Sem alteracao da cadencia ou produto.

## Impedimentos e operacao
Vercel API 403 contornada pelo painel existente. PR nao anexada por limite 100; link fornecido. Sondagem unica: USD error com backoff ate 15:31:08.814Z; oito outros feeds ready, incluindo recuperacoes pontuais de Lisboa/Brasileirao. Causa nao estabelecida, sem retry ou bypass. TSE PE/1 continua separado, ultima captura 13:49 UTC; nenhuma aquisicao editorial.

## Proximo passo
Uma pesquisa nova de seis mercados em arvore livre, comparando 83 artigos; pular pauta duplicada/sensivel/insuficiente. USD: observar o mesmo seletor e metadados apos o backoff, sem presumir causa. TSE segue seus gates.

## Prompt inicial
1. Sincronize cerebro/main, leia AGENTS.md, docs/EDITORIAL.md e este handoff; confira arvore/processos.
2. Node 24: uma pesquisa US BR GB ES JP IN; no maximo uma pauta nova com fontes primarias atuais.
3. Conclua testes/UI/PR/dois jobs/merge/Ready/SHA/paginas; preserve historicos e estados degradados.
4. Salve/sincronize cerebro; avise publicacao, falha relevante ou acao necessaria.

## Conexoes
- [[index]] - Mapa.
- [[current]] - Estado.
- [[historico]] - Cronologia.
- [[editorial-publishing]] - Pauta e ledger.
- [[release-status]] - Recibos.
- [[validation-workflow]] - Checks e sondagem.
- [[football-fx-pilot]] - USD error e backoff.
- [[met-forecast]] - Lisboa ready na amostra.
- [[brasileirao-nba-feeds]] - Brasileirao ready na amostra.
- [[2026-12-18-tse-pe-retention-blocked]] - Impedimento TSE separado.
