---
tipo: sessao
projeto: global-live-data
resumo: "BBL publicado e verificado; Lisboa stale e Brasileirao error na sondagem."
tags: [global-live-data, sessao, editorial, release, qualidade]
atualizado: "2026-12-18"
data: "2026-12-18"
ia: codex
maquina: macos
---

# Guia BBL publicado

## Objetivo e estado
Uma pauta, artigo 82, PR105. Main/origin ced9d86a2c23ba02d58699de6f163fbc5f37de09 limpas. Dois jobs PR/main, Production Ready/SHA e seis paginas publicas verificados em [[release-status]].

## Decisoes e limites
Tres fontes primarias do mesmo organizador, apuracao datada, tres idiomas; ledger em [[editorial-publishing]]. Testes/UI passaram em [[validation-workflow]]. Sem resultado, imagem copiada ou condicoes de partidas reduzidas inferidas. Sem alteracao da cadencia ou produto.

## Impedimentos
Vercel API 403 contornado pelo painel autenticado. Anexo PR105 recusado por limite 100, link fornecido. Sondagem: Lisboa stale e Brasileirao error; causa/recuperacao nao determinadas, preservar backoff e nao forcar cache. TSE PE/1 continua bloqueado separado, ultima captura 07:50 UTC; nenhuma tentativa editorial.

## Proximo passo
Uma pesquisa nova de seis mercados em arvore livre, comparando 82 artigos. Pular duplicada/sensivel/insuficiente. Verificar estados de feeds apenas no mesmo seletor e prazo elegivel; nao transformar falha pontual em causa confirmada. TSE segue seus gates.

## Prompt inicial
1. Sincronize cerebro/main, leia AGENTS.md, docs/EDITORIAL.md e este handoff; confira arvore/processos.
2. Node24: uma pesquisa US BR GB ES JP IN; no maximo uma pauta nova com fontes primarias atuais.
3. Conclua testes/UI/PR/dois jobs/merge/Ready/SHA/paginas; mantenha dados historicos e estados degradados explicitos.
4. Salve/sincronize cerebro; avise publicacao, falha relevante ou acao necessaria.

## Conexoes
- [[index]] - Mapa.
- [[current]] - Estado.
- [[historico]] - Cronologia.
- [[editorial-publishing]] - Pauta e ledger.
- [[release-status]] - Recibos.
- [[validation-workflow]] - Checks e sondagem.
- [[met-forecast]] - Lisboa stale.
- [[brasileirao-nba-feeds]] - Brasileirao error.
- [[2026-12-18-tse-pe-retention-blocked]] - Impedimento TSE separado.
