---
tipo: sessao
projeto: global-live-data
resumo: "TSE mudou para bloqueio MG federal/1; dados publicados preservados."
tags: [global-live-data, sessao, eleicoes, qualidade, retencao]
atualizado: "2026-12-18"
data: "2026-12-18"
ia: codex
maquina: macos
---

# Retencao de Minas Gerais bloqueia a captura TSE

## Objetivo e estado
Uma captura --apply autorizada, Node 24.22.1/Python 3.12.4. Exit 1/blocked em 2026-12-18T19:51:27.594Z. Main/origin e46aaf8eed87ba2a50fc83be8b3094d8079dfb7d limpas, branch vazia removida; sem commit/PR/deploy do produto.

## Diagnostico e decisao
Deputado federal MG, turno 1, nao passou na retencao; a mensagem anterior apontava dois recortes PE. Ausencia elegivel e exclusao por soma divergente nao sao distinguidas pelo relatorio. Sem causa externa comprovada ou novo candidato; preservar edicao e gates. Detalhes e recibos em [[brazil-election-comparison]].

## Verificacao e limites
2026/2022 publicos iguais integralmente aos canonicos, inclusive proveniencia, ambos turnos e RO. Sete JSON, editorial/traducoes e candidato anterior conservaram bytes/mtime; lock ausente, staging antigo intacto. Passaram 11 testes Python e 3 TypeScript offline. Check completo/E2E/UI/CI/Ready nao repetidos sem alteracao. Fuji/PR106 e pendencia USD anterior preservados, nao revalidados aqui.

## Proximo passo e prompt inicial
1. Sincronize cerebro/main; leia AGENTS.md, docs/TSE-REFRESH.md e este handoff. Confira arvore/processos livres.
2. Branch codex/, Node 24/Python 3.11+: uma unica execucao npm run history:refresh:tse -- --apply na proxima rodada prevista.
3. Confira exit/relatorio atual e compare com MG/1. Nao chamar blocked de changed=false, usar candidato anterior como novo, repetir download, inventar dados ou enfraquecer gates. Bloqueio identico sem novidade pode ficar silencioso.
4. Mudanca valida exige diff/proveniencia, testes completos, UI mobile/desktop, PR/dois jobs/merge, Ready/SHA, JSON e locales publicos; salvar/sincronizar cerebro. Limite de 100 anexos ja impede anexar PR nesta conversa; informar link se persistir.

## Conexoes
- [[index]] - Mapa.
- [[current]] - Estado.
- [[historico]] - Cronologia.
- [[brazil-election-comparison]] - Diagnostico e recibos.
- [[2026-12-18-tse-pe-retention-blocked]] - Impedimento anterior.
