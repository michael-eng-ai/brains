---
tipo: sessao
projeto: global-live-data
resumo: "TSE bloqueado por PE federal/estadual; edição publicada preservada."
tags: [global-live-data, sessao, eleicoes, qualidade, retencao]
atualizado: "2026-12-18"
data: "2026-12-18"
ia: codex
maquina: macos
---

# Retenção de Pernambuco bloqueia a captura TSE

## Objetivo e estado
Uma captura oficial --apply autorizada, Node 24/Python 3.12.4. Saída 1/blocked em 2026-12-18T01:36:47.321Z. Main/origin 7dfbecb43af954a17edf75c4bf9562dc3da4f07d limpas; branch temporária sem mudanças removida. Nenhum commit/PR/deploy do produto.

## Diagnóstico e decisão
Deputado federal e estadual de PE, turno 1, falharam na retenção. O relatório não distingue ausência de registros elegíveis de exclusão por soma divergente; não há causa externa comprovada. Preserve a última edição e todos os gates. Detalhes/recibos em [[brazil-election-comparison]].

## Validação
2026/2022 públicos iguais aos canônicos, inclusive proveniência, ambos turnos, PE e RO. Sete JSON e catálogo editorial preservados em bytes/mtime. Candidato ignorado é anterior; lock ausente, staging antigo intacto. 11 testes Python e 3 TypeScript passaram. Check/E2E/UI/CI/Ready não repetidos sem alteração do produto.

## O que evitar
Não chamar blocked de changed=false, usar o candidato antigo como novo, inventar totais/IDs, preencher ausências com zero, retirar recortes publicados ou repetir o download nesta rodada. Não alterar rotina editorial, cadência ou escopo.

## Próximo passo e prompt inicial
1. Sincronize cérebro/main e leia AGENTS.md, docs/TSE-REFRESH.md e este handoff; confira árvore/processos livres.
2. Na próxima rodada prevista, branch codex/, Node24/Python3.11+, uma única execução npm run history:refresh:tse -- --apply.
3. Compare exit/relatório atual com o bloqueio PE/1; falha idêntica sem novidade fica silenciosa. Preserve arquivos e não enfraqueça gates.
4. Mudança válida exige diff/proveniência, testes completos, UI mobile/desktop, PR/dois jobs/merge, Ready/SHA e JSON/locales públicos. Registre e sincronize resultado significativo. O limite de 100 anexos desta conversa já impede anexar PR; informe link se persistir.

## Rechecagem 07:50 UTC
Captura única voltou a sair 1/blocked às 07:52:33Z com o mesmo impedimento PE/1. Canonical/editorial/candidato anterior e público 2026/2022 preservados; main/origin 10de922c30db9ed2989bd08c5873fe49aa665869 limpas, branch vazia removida. Sem testes repetidos ou nova publicação. Diagnóstico/recibos atualizados em [[brazil-election-comparison]]; sem novidade acionável, silêncio nesta rodada.

## Rechecagem 13:49 UTC
Uma captura saiu 1/blocked em 2026-12-18T13:52:44.282Z com o mesmo impedimento PE/1. Canônicos/editorial/candidato anterior e exports públicos 2026/2022 preservados; main/origin ced9d86a2c23ba02d58699de6f163fbc5f37de09 limpas, branch vazia removida. Sem novo teste, publicação ou aviso; diagnóstico e recibos em [[brazil-election-comparison]]. BBL/PR105 e pendências operacionais anteriores preservados.

## Conexoes
- [[index]] - Mapa do projeto.
- [[current]] - Estado vigente.
- [[historico]] - Cronologia.
- [[brazil-election-comparison]] - Diagnóstico, preservação e evidências.
- [[2026-12-18-carabao-editorial-release]] - Carabao Cup: confrontos, semanas e publicação verificada.
- [[2026-12-18-bbl-editorial-release]] - Guia BBL publicado e sondagem de dados registrada.
- [[2026-12-18-fuji-editorial-release]] - Guia Fuji publicado; verificacao e pendencia USD registradas.
- [[2026-12-18-tse-mg-retention-blocked]] - Bloqueio MG/1 e preservacao da edicao publicada.
