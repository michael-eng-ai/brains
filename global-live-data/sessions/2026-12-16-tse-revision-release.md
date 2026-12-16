---
tipo: sessao
projeto: global-live-data
resumo: "Onze recortes TSE revisados e publicados; CI, Ready e export canônico conferidos."
tags: [global-live-data, sessao, eleicoes, release, qualidade]
atualizado: "2026-12-16"
data: "2026-12-16"
ia: codex
maquina: macos
---

# Revisão TSE publicada

## Objetivo e estado
Uma captura oficial autorizada, sem sobrepor trabalho. --apply executado uma vez em Node24.22.1/Python3.12.4, exit0/changed/applied true. PR95 integrada; main/origin b4cb4a6acd22887bd54447076531141d2f8198fb limpas. Ambos jobs CI PR/main e Production Ready/SHA exato verificados. Recibos duráveis na PR e [[release-status]].

## Decisões e evidências
Onze recortes do turno1 revisados; 170 seleções e 1.996 agregados. 159 seleções, turno2 inteiro, RO, 2022 e esportes preservados. Totais reconciliados e proveniência retida; ledger em docs/TSE-REFRESH.md e [[brazil-election-comparison]]. Causa do bloqueio RR anterior continua desconhecida. Nenhuma ausência preenchida com zero ou gate relaxado.
Exports públicos 2026/2022 integralmente iguais aos canônicos; seis páginas EN/PT/ES correspondem ao deployment dpl_63JxjrHdT4PwMMXUQAStyxuyQRtA. Checks locais, CI, UI mobile/desktop e ops representativo aprovados; limites em [[validation-workflow]].

## Opções em aberto e o que evitar
Nenhum impedimento desta entrega. MCP Vercel 403 persistiu, mas Chrome autenticado permitiu comprovar produção. Não solicitar novas credenciais nem repetir login/CLI; usar painel existente quando disponível. Não confundir Preview com Production ou checks com monitoramento contínuo.
A lacuna Focus/PR94 também foi encerrada por observação direta de seu próprio deploy anterior. Próxima rotina editorial pode continuar como autorizada, sem pauta nova ou alteração de frequência nesta tarefa.

## Próximo passo
Na próxima rodada TSE, sincronizar cérebro/main, conferir árvore livre e usar branch codex/ com uma única captura --apply. changed=false preserva captura e não gera commit/PR/deploy. Falha preserva publicação e exige diagnóstico sem baixar novamente ou relaxar gates. Mudança válida exige todo o fluxo observado nesta entrega.

## Prompt inicial
1. Leia AGENTS.md, docs/TSE-REFRESH.md e este handoff; sincronize cérebro/main.
2. Com árvore livre e Node24/Python3.11+, crie branch codex/ e execute uma única vez npm run history:refresh:tse -- --apply.
3. Compare com a revisão válida PR95; preserve 2022, turno2, RO e todos os recortes válidos.
4. Publique somente mudanças consistentes após testes, CI, merge, Ready/SHA e JSON/locales; salve/sincronize cérebro sem alterar cadências.

## Conexoes
- [[index]] - Mapa do projeto.
- [[current]] - Estado vigente.
- [[historico]] - Cronologia.
- [[brazil-election-comparison]] - Alterações e retenção.
- [[release-status]] - Commit, CI e Production.
- [[validation-workflow]] - Checks e limites.
- [[editorial-publishing]] - Retomada após Ready confirmado.
- [[2026-12-15-tse-rr-retention-blocked]] - Bloqueio anterior, causa não estabelecida.
- [[2026-11-23-focus-editorial]] - Pendência de Ready encerrada.
