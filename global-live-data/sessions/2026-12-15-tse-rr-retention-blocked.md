---
tipo: sessao
projeto: global-live-data
resumo: "TSE mudou para bloqueio RR/1; publicação preservada e testes aprovados."
tags: [global-live-data, sessao, eleicoes, qualidade, retencao]
atualizado: "2026-12-16"
data: "2026-12-15"
ia: codex
maquina: macos
---

# Retenção de Roraima bloqueia a captura TSE

## Objetivo e estado
Uma captura oficial autorizada, sem sobrepor trabalho. Node v24.22.1/Python 3.12.4; comando --apply executado uma vez. Saída 1, blocked às 13:27:35.869 UTC. Main/origin 6a7a03d60717f3cb2b1db7226851aba6de5c70e3 limpas; branch codex/tse-refresh-20261215-1326 removida por não conter mudanças.

## Mudança material e evidências
A mensagem mudou de AP federal/estadual para RR governador, senador, deputado federal e estadual, todos no turno 1. O relatório não distingue linhas elegíveis ausentes de exclusão por soma divergente; causa externa não estabelecida. Detalhes e recibos em [[brazil-election-comparison]].
Sete JSON/datas e candidato antigo intactos por hashes/mtimes; lock liberado e staging preexistente preservado. Às 13:28:21 UTC, exports 2026/2022 HTTP200 integralmente iguais aos canônicos; ambos turnos, RO e todos os dados anteriores mantidos.

## Validação e limites
Passaram 11 testes Python de importação e 3 testes TypeScript de refresh, offline. npm run check, e2e, UI mobile/desktop, CI e Ready não executados porque não houve mudança válida. Nenhum commit/PR/deploy do produto. Dados preservados não equivalem a uma captura atual aprovada.

## Decisões e o que evitar
Preservar a edição publicada e todos os gates. Não baixar novamente nesta rodada, retirar recortes válidos, preencher ausências com zero, inventar IDs/resultados ou atribuir causa eleitoral. Não chamar blocked de changed=false nem o candidato antigo de nova captura. AP ausente da mensagem não é declaração de release recuperado. Editorial permanece separado.

## Próximo passo
Na próxima rodada prevista, sincronizar cérebro/main, conferir árvore livre, criar branch codex/ e executar uma única vez npm run history:refresh:tse -- --apply. Falha RR idêntica sem novidade pode ficar silenciosa; recuperação ou alteração material deve ser registrada. Mudança válida exige diff/proveniência, test:history-import, check, e2e, UI mobile/desktop, PR com ambos jobs, merge, Production Ready/SHA exato e JSON/locales públicos.

## Prompt inicial
1. Leia AGENTS.md, docs/TSE-REFRESH.md e este handoff; sincronize cérebro/main.
2. Com árvore livre, Node 24/Python 3.11+, use branch codex/ e uma captura --apply.
3. Compare o relatório atual com o bloqueio RR/1; preserve tudo em caso de falha e não relaxe gates.
4. Publique somente mudanças válidas com todos os gates; salve e sincronize o resultado sem alterar cadências.

## Rechecagem de 15 dezembro, 19:24 UTC
Captura única às 19:25 UTC, saída 1/blocked pelo mesmo motivo RR/1 (governador, senador, deputado federal e estadual) da rodada 13:26 UTC. Não é changed=false nem atualização válida. Sete JSON/datas e candidato antigo intactos; lock ausente e staging preexistente preservado. Exports 2026/2022 iguais aos canônicos até 19:26:12 UTC, incluindo proveniência/datas, ambos turnos, RR e RO. Main/origin limpas 6a7a03d60717f3cb2b1db7226851aba6de5c70e3; branch vazia removida. Sem download adicional, commit/PR/deploy do produto ou suites/UI/CI/Ready repetidos. Os 11 testes de importação e 3 de refresh passaram na rodada anterior. Próxima captura somente na cadência existente, com os mesmos gates; nenhuma nova ação necessária. Recibos e diagnóstico em [[brazil-election-comparison]].

## Atualização em 16 dezembro
A captura posterior reconciliou todos os recortes, publicou uma revisão material em PR95 e preservou os demais dados. Este bloqueio é histórico; o diagnóstico não estabeleceu causa. Estado vigente e próximo passo em [[2026-12-16-tse-revision-release]].

## Conexoes
- [[2026-12-16-tse-revision-release]] - Recuperação posterior verificada, sem inferir a causa anterior.
- [[index]] - Mapa do projeto.
- [[current]] - Estado vigente.
- [[historico]] - Cronologia.
- [[brazil-election-comparison]] - Diagnóstico, validação e recibos.
