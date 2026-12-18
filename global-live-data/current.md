---
tipo: estado
projeto: global-live-data
resumo: "TSE bloqueado por PE/1; dados preservados, última publicação Steam válida."
tags: [global-live-data, estado, eleicoes, retencao, editorial]
atualizado: "2026-12-18"
---

# Estado atual

Último handoff: [[2026-12-18-tse-pe-retention-blocked]], rodada TSE de 18 dezembro 01:35 UTC.

- Captura única --apply saiu 1/blocked: deputado federal/estadual PE no turno 1 ausentes ou inconsistentes. Causa externa não determinada; diagnóstico/recibos em [[brazil-election-comparison]]. Não é changed=false.
- Dados publicados 2026/2022 iguais aos canônicos, 170/176 recortes e 1996/2217 agregados; ambos turnos, PE e RO preservados. Sete JSON e catálogo editorial mantiveram bytes/mtime; lock ausente e staging antigo intacto.
- Main/origin 7dfbecb43af954a17edf75c4bf9562dc3da4f07d limpas; branch temporária vazia removida. Nenhum commit/PR/deploy do produto. Passaram 11 testes de importação e 3 de retenção; check/E2E/UI/CI/Ready não repetidos nesta falha sem alteração.
- Próxima rodada TSE: uma captura, mesmos gates, sem retries na rodada. Falha PE idêntica sem novidade pode ser silenciosa. Publicação apenas após mudança válida e fluxo completo de [[refresh-tse-elections]].
- Última publicação permanece Steam, artigo 80 PT/EN/ES, PR103. CI/Production Ready/SHA/páginas foram verificados na rodada anterior; [[release-status]], [[editorial-publishing]] e [[validation-workflow]]. Esta captura não revalida esses recibos de deploy.
- Editorial segue separado: uma pesquisa dos seis mercados, no máximo uma pauta útil e distinta entre 80 artigos; pular se insuficiente/duplicada/sensível. Cadência preservada.
- Limite do aplicativo: conversa tem 100 anexos, PR não pôde ser anexada na última publicação. Informar link, não declarar anexada, remover anexos antigos ou criar automação para contornar.
- Nenhuma mudança de serviço, conta, credencial, gasto, anúncio, analytics, CI, automação ou escopo. Domínio/NBA permanecem em [[launch-readiness]], [[brand-name-testing]] e [[brasileirao-nba-feeds]].

## Conexoes
- [[2026-12-18-tse-pe-retention-blocked]] - Bloqueio PE/1, preservação pública e próximo passo.

- [[2026-12-17-steam-editorial-release]] - Steam: formatos de acesso gratuito, publicação e validação.

- [[2026-12-17-libertadores-editorial-release]] - Libertadores E/C/G: publicação e validação.

- [[2026-12-17-doomsday-editorial-release]] - Doomsday: cinema e especial, publicação verificada.

- [[2026-12-17-onmatsuri-editorial-release]] - On-matsuri: avisos datados e publicação verificada.

- [[2026-12-16-world-darts-editorial-release]] - Guia de sets e desempate do Mundial de Dardos publicado.

- [[2026-12-16-ipl-auction-editorial-release]] - Guia do leilão IPL publicado e verificado.

- [[2026-12-16-futsal-editorial-release]] - Guia de relógio e tempos do futsal publicado e validado.

- [[2026-12-16-oscars-editorial-release]] - Guia Oscar publicado e validado.

- [[2026-12-16-tse-revision-release]] - Revisão TSE publicada e verificada.
- [[2026-12-15-tse-rr-retention-blocked]] - Retenção RR bloqueou a captura; preservação e testes conferidos.
- [[2026-11-25-tse-timeout-blocked]] - Timeout da captura com dados publicados preservados.
- [[2026-11-23-focus-editorial]] - Focus: PR94 integrada, público validado e Ready confirmado em 16 dezembro.

- [[2026-11-19-rsm-editorial-release]] - RSM Classic: par, total acumulado e empates no corte publicados e verificados.
- [[2026-11-19-davis-editorial-release]] - Copa Davis: confrontos, duplas e horários publicados e verificados.
- [[2026-11-19-thanksgiving-editorial-release]] - Thanksgiving: horários de bolsas e câmbio publicados e verificados.
- [[2026-11-19-voyager-editorial-release]] - Guia Voyager publicado com fontes, testes e limites.
- [[2026-11-18-snooker-editorial-release]] - Guia de snooker publicado com evidências e limites.
- [[2026-11-18-gta-vi-editorial-release]] - Guia GTA VI publicado com CI, Production e páginas verificados.
- [[2026-11-18-darts-editorial-release]] - Guia de dardos publicado com CI, Production e páginas verificados.
- [[2026-11-18-editorial-dates-triage]] - Pesquisa concluída; datas divergentes impediram nova pauta.
- [[2026-11-17-las-vegas-security-release]] - Guia Las Vegas e patch Next publicados com CI e Production verificados.
- [[2026-11-17-tse-ap-retention-blocked]] - Retenção AP bloqueou a captura; dados publicados preservados.
- [[2026-11-11-nascar-flags-editorial-release]] - Guia NASCAR publicado com CI e Production verificados.
- [[2026-11-11-enso-outlook-editorial-release]] - Guia ENSO publicado, CI e Production verificados.
- [[2026-11-11-ncaa-rankings-editorial-release]] - Guia NCAA publicado, CI e Production verificados.
- [[2026-11-10-womens-champions-editorial-release]] - Caminho às quartas da Champions feminina publicado.
- [[2026-11-10-valencia-ballot-editorial-release]] - Guia de prazos de Valência publicado e verificado.
- [[2026-11-10-wind-gusts-editorial-release]] - Guia de vento e rajadas publicado e verificado.
- [[2026-11-10-nations-editorial-release]] - Retomada e verificação da PR79.
- [[2026-11-09-nations-editorial-ci-blocked]] - Retomar publicação pendente da PR79.
- [[2026-11-06-paris-draw-release]] - Publicação do guia de siglas do Paris Masters.
- [[2026-11-06-us-jobs-release]] - Publicação do guia de emprego nos EUA.
- [[2026-11-06-polar-vortex-release]] - Publicação do guia de vórtice polar.
- [[2026-11-06-ravens-calendar-release]] - Publicação do guia dos Ravens.
- [[2026-11-05-ccxp-guide-release]] - Publicação do guia da CCXP.
- [[2026-11-05-atp-finals-release]] - Publicação do guia das ATP Finals.
- [[2026-11-05-zimbabwe-afghanistan-release]] - Publicação do guia de Tests.
- [[2026-11-05-unrivaled-rosters-release]] - Publicação da Unrivaled.
- [[2026-11-04-taurid-observing-release]] - Publicação das Táuridas.
- [[2026-11-04-eicma-visitors-release]] - Publicação da EICMA e correção de navegação.
- [[2026-11-04-lions-cricket-release]] - Publicação da série de críquete.
- [[2026-10-30-mexico-gp-editorial-release]] - Edicao Mexico GP e recibos finais.
- [[2026-10-30-native-safari-fix]] - Safari nativo, correcao e recibos finais.
- [[2026-10-22-hunters-moon-editorial-release]] - Publicacao editorial anterior.
- [[2026-10-22-editorial-cricket-triage]] - Handoff anterior editorial.
- [[2026-10-22-tse-pb-retention-recheck]] - Ultima rodada TSE.
- [[2026-10-22-editorial-research-deferred]] - Handoff anterior editorial.
- [[2026-10-22-tse-pb-refresh-blocked]] - Handoff anterior TSE.
- [[2026-10-21-champions-editorial-release]] - Handoff anterior.
- [[2026-10-21-brand-name-test-preparation]] - Handoff anterior.
- [[brand-name-testing]] - Pesquisa preparada.
- [[2026-10-21-wawrinka-editorial-release]] - Handoff anterior.
- [[2026-10-21-uk-cpi-editorial-release]] - Handoff anterior.
- [[2026-10-21-orionids-editorial-release]] - Handoff anterior.
- [[2026-10-20-league-pass-editorial-release]] - Handoff anterior.
- [[index]] - Entrada.
- [[2026-10-20-brasileirao-release]] - Handoff.
- [[2026-10-20-publish-brasileirao-prepare-nba]] - Autorizacao.
- [[brasileirao-nba-feeds]] - Contrato.
- [[release-status]] - Recibos.
- [[validation-workflow]] - Gates.
- [[environment]] - Nomes de configuracao.
- [[sports-demand-priorities]] - Demanda datada.
- [[historical-editions]] - Retencao.
- [[editorial-publishing]] - Rotina editorial.
- [[refresh-tse-elections]] - Rotina TSE.
- [[launch-readiness]] - Dominio e Google.
- [[2026-10-16-publish-sports-fx-depth]] - Contexto relacionado.
- [[2026-10-16-publish-consolidation]] - Contexto relacionado.
- [[2026-10-15-publish-portal]] - Contexto relacionado.
- [[2026-10-15-football-fx-first]] - Contexto relacionado.
- [[2026-10-15-authorize-publication]] - Contexto relacionado.
- [[2026-10-16-consolidate-first]] - Contexto relacionado.
- [[2026-10-15-global-review-before-release]] - Contexto relacionado.
- [[2026-10-19-mobile-load-and-domain-research]] - Contexto relacionado.
- [[2026-10-19-publish-mexico-weather]] - Contexto relacionado.
- [[2026-10-19-repair-usgs-refresh]] - Contexto relacionado.
- [[2026-10-19-mexico-weather-first]] - Contexto relacionado.
- [[2026-10-16-auto-tse]] - Contexto relacionado.
- [[2026-10-15-publish-discovery]] - Contexto relacionado.
- [[2026-10-16-publish-sports-elections]] - Contexto relacionado.
- [[2026-10-19-repair-usd-fx-refresh]] - Contexto relacionado.
- [[2026-10-16-auto-editorial]] - Contexto relacionado.
- [[2026-10-19-sports-demand-research]] - Contexto relacionado.
- [[2026-10-15-discovery-release]] - Contexto relacionado.
- [[2026-10-15-init]] - Contexto relacionado.
- [[2026-10-16-sports-fx-depth-release]] - Contexto relacionado.
- [[2026-10-15-production-launch]] - Contexto relacionado.
- [[2026-10-16-consolidation-audit]] - Contexto relacionado.
- [[2026-10-19-getafe-editorial-release]] - Contexto relacionado.
- [[2026-10-16-sports-election-release]] - Contexto relacionado.
- [[2026-10-16-history-release]] - Contexto relacionado.
- [[2026-10-19-mobile-load-launch]] - Contexto relacionado.
- [[2026-10-19-wnba-editorial-release]] - Contexto relacionado.
- [[2026-10-16-consolidation-release]] - Contexto relacionado.
- [[2026-10-19-usgs-refresh-release]] - Contexto relacionado.
- [[2026-10-19-mexico-weather-release]] - Contexto relacionado.
- [[2026-10-16-tse-refresh-release]] - Contexto relacionado.
- [[2026-10-19-mexico-weather-preview]] - Contexto relacionado.
- [[2026-10-19-asian-para-editorial-release]] - Contexto relacionado.
- [[2026-10-19-tse-ro-release]] - Contexto relacionado.
- [[2026-10-20-spain-clock-editorial-release]] - Contexto relacionado.
- [[2026-10-16-api-data-audit]] - Contexto relacionado.
- [[2026-10-16-editorial-release]] - Contexto relacionado.
- [[2026-10-15-mobile-category-lab]] - Contexto relacionado.
- [[2026-10-19-usd-fx-refresh-release]] - Contexto relacionado.
- [[2026-10-15-football-fx-pilot]] - Contexto relacionado.
- [[2026-10-15-portal-release]] - Contexto relacionado.
- [[2026-10-20-cricket-editorial-release]] - Contexto relacionado.
- [[2026-10-16-brazil-comparison-release]] - Contexto relacionado.
- [[2026-10-16-tour-editorial-release]] - Contexto relacionado.
- [[usgs-earthquakes]] - Contexto relacionado.
- [[api-data-adequacy]] - Contexto relacionado.
- [[category-research]] - Contexto relacionado.
- [[sports-fx-depth]] - Contexto relacionado.
- [[provider-cache]] - Contexto relacionado.
- [[met-forecast]] - Contexto relacionado.
- [[brazil-election-comparison]] - Contexto relacionado.
- [[football-fx-pilot]] - Contexto relacionado.
- [[consolidation-audit]] - Contexto relacionado.
- [[trends-tv-discovery]] - Contexto relacionado.
- [[sports-election-feeds]] - Contexto relacionado.
- [[2026-10-22-earthquake-editorial-release]] - Handoff do guia sismico.
- [[2026-10-23-tse-vote-classification-release]] - Handoff TSE atual.
- [[2026-10-23-nba-box-score-editorial-release]] - Handoff editorial atual.
- [[2026-10-23-ballon-dor-editorial-release]] - Handoff editorial atual.
- [[2026-10-23-clasico-editorial-release]] - Handoff editorial atual.
- [[2026-10-23-editorial-usd-date-incident]] - Handoff da pesquisa e incidente USD.
- [[2026-10-24-tse-ro-retention-blocked]] - Handoff da falha de retencao RO.
- [[2026-10-24-rainfall-editorial-release]] - Handoff editorial atual.
- [[2026-10-24-tse-ro-retention-recheck]] - Rechecagem do bloqueio RO sem alterar a publicacao.
- [[2026-10-24-cricket-overs-editorial-release]] - Handoff editorial atual.
- [[2026-10-24-tse-reconciliation-recovered]] - Handoff TSE atual.
- [[2026-10-24-premier-games-in-hand-editorial-release]] - Handoff editorial atual.
- [[2026-10-24-u17-women-editorial-release]] - Handoff editorial atual.
- [[2026-10-25-nhl-shootout-editorial-release]] - Handoff editorial atual.
- [[2026-10-25-pakistan-england-editorial-release]] - Handoff editorial atual.
- [[2026-10-25-us-gp-grid-editorial-release]] - Handoff editorial atual.
- [[2026-10-25-tse-rn-retention-blocked]] - Handoff TSE atual.
- [[2026-10-25-apple-tv-editorial-release]] - Handoff editorial atual.
- [[2026-10-26-tse-rn-pe-revision-release]] - Estado da revisao TSE.
- [[2026-10-26-nfl-scoring-editorial-release]] - Estado editorial.
- [[2026-10-26-snow-probability-editorial-release]] - Estado editorial.
- [[2026-10-26-tennis-tiebreak-editorial-release]] - Estado editorial.
- [[2026-10-26-nfl-deadline-editorial-release]] - Estado editorial.
- [[2026-10-27-baseball-rhe-editorial-release]] - Handoff da edicao de beisebol.
- [[2026-10-27-black-friday-editorial-release]] - Handoff da edicao Black Friday.
- [[2026-10-27-cricket-nrr-editorial-release]] - Handoff da edicao cricket NRR.
- [[2026-10-27-tse-party-grain-blocked]] - Handoff do bloqueio de granularidade TSE.
- [[2026-10-27-football-time-editorial-release]] - Handoff da edicao de futebol.
- [[2026-10-28-tse-party-grain-recheck]] - Handoff da rechecagem TSE.
- [[2026-10-28-world-series-editorial-release]] - Handoff da agenda World Series.
- [[2026-10-28-tse-second-round-release]] - Publicacao atual.
- [[2026-10-28-king-tides-editorial-release]] - Handoff do guia de mares.
- [[2026-10-28-fomc-editorial-release]] - Handoff FOMC e pendencia Ready.
- [[2026-10-28-fog-editorial-release]] - Handoff atual.
- [[2026-10-29-mls-editorial-release]] - Handoff atual.
- [[2026-10-29-editorial-research-deferred]] - Handoff atual.
- [[2026-10-29-gdp-editorial-release]] - Handoff atual.
- [[2026-10-29-chess-ratings-editorial-release]] - Handoff atual.
- [[2026-10-30-brasileirao-editorial-release]] - Handoff atual.
- [[2026-10-30-dexter-editorial-release]] - Handoff atual.
- [[2026-10-30-rugby-editorial-release]] - Handoff atual.
- [[2026-10-30-mobile-load-validation]] - Handoff mobile/carga.
