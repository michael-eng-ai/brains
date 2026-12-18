---
tipo: "conceito"
projeto: "global-live-data"
resumo: "Checks locais e CI sem confundir fixtures com dados reais."
tags: ["global-live-data", "conceito"]
atualizado: "2026-12-18"
---

# Validacao

Confirmado nesta sessao sobre 1e93c1f: npm run check passou lint, typecheck, 30 testes unitarios, build e smoke HTTP de nove rotas. npm run test:e2e passou quatro casos Chromium sobre build de producao.

Cobertura browser: magnitude/cidade/idioma/voltar, viewport mobile 390x844, Escape/foco do picker, fontes/privacidade localizadas, vazio versus falha e limites da API. Desktop 1280x720. Screenshots sinteticos inspecionados; sem overlay de framework e com mapa/controles responsivos. Assercoes de erros de hidratacao/CSP passaram.

Operador/MET zerados, GLD_LIVE_SMOKE=0. Sem nova consulta real. Browser plugin ausente; suite Playwright existente usada com Chromium compativel. Warnings de terminal apenas de precedencia NO_COLOR/FORCE_COLOR.

CI em .github/workflows/ci.yml: dois jobs, Node 24, actions oficiais fixadas por SHA, permissoes de leitura, sem segredos ou deploy. Artefatos de fixtures retidos sete dias.

Nao executar builds paralelos na mesma .next; browser suite faz seu proprio build. Problemas de IPC do ambiente antigo sao historicos e nao bloquearam esta execucao local.

## Validacao posterior: mobile publicado e lab (2026-10-15)

No commit local 5726aad, npm run check passou lint/tipos/33 unidades/build/HTTP smoke; quatro casos Chromium passaram novamente. Testes rotineiros offline, MET/contact vazios e GLD_LIVE_SMOKE=0. Sem dependencias alteradas.

Produção observada em Chromium: 320x740 EN, 390x844 PT, 430x932 ES, larguras reais conferidas no DOM. Dashboard, busca Lisboa/Tokyo, magnitude M6.0+ vazio e reset, idioma preservando cidade, Escape/foco e seis paginas fontes/privacidade a 320px passaram. Sem overflow horizontal ou erro de aplicacao; erros de extensao foram distinguidos. Nenhum defeito mobile exigiu patch. O override falho da sessao anterior nao e bloqueio atual.

Previa: categorias, pais JP preservado ao alternar categorias, idiomas, disclosures, layouts 320/390/1280px sem overflow/erros. HTTP confirmou 404 por padrao e na Vercel, 200/noindex nos tres idiomas habilitados e estado indisponivel sem snapshot. Capturas reais sao pesquisa manual separada dos fixtures.

Screenshots temporarios fora do Git: /tmp/global-live-data-review/mobile-production-430.jpg, preview-mobile-390.jpg e preview-desktop.jpg. Emulacao nao comprova dispositivos fisicos, Safari, teclado virtual ou rede lenta; estes nao foram testados.

## Piloto real de futebol e cambio (2026-10-15)

Commit b16718c: npm run check passou lint sem warning, tipos, 43 unidades, build e smoke; quatro e2e Chromium passaram. Probes reais separados verificaram ambas as competicoes e taxas diarias. Gates pagina/API retornam 404 por padrao e na Vercel; cinco queries invalidas retornaram 400; respostas habilitadas noindex/no-store. Cache preservou timestamps em repeticao.

QA interativo 1280px desktop e 390/320px mobile, EN/PT/ES: filtro/competicao, resultados mais recentes, expandir 36 e recolher, bases USD/EUR/BRL, alvos USD/JPY, zero/campo vazio, conversao decimal e consulta manual. Sem erro de aplicacao, overlay ou overflow final. Arredondamento observado 279.92 foi corrigido e verificado como 279.93. Evidencias temporarias /tmp/global-live-data-review/pilot-fx-desktop.jpg e pilot-football-mobile.jpg. Nao houve teste de partida em andamento, dispositivo fisico, Safari ou carga.

## Portal publicado (2026-10-15)

Revisao final b51dda9, integrada como 84aab6e02c244818e76e0f3622af354855a37c0d: lint/tipos, 45 unidades, build, smoke com 18 paginas e sete e2e Chromium passaram. Os testes cobrem cards de dados, ativacao por teclado, paginas internas, fontes sem links externos nos resultados novos, lingua, cidade antiga redirecionada, zero/ausencia/falha e conversor decimal. Ajustes de locators e contagem de paineis apos a separacao foram corrigidos; nenhum check final falhou.

CI da PR 38825723767 e main 38825941909 passaram ambos os jobs. Probes reais locais e hospedados sao separados dos fixtures; resultados em [[release-status]]. Screenshot inicial portal-before.jpg e evidencias publicadas portal-published-desktop.jpg / portal-published-fx-mobile.jpg em /tmp/global-live-data-review, fora do Git. Nenhum screenshot de conta/contato ou corpo bruto de fornecedor foi incluido aqui.

Limites: Safari, dispositivos fisicos, partidas em andamento e carga distribuida nao testados; auditoria de dependencias nao repetida. Logs do navegador da aplicacao nao mostraram erro relevante. Conector Vercel retornou 403 no escopo correto; sem CLI instalada, dashboard autenticado confirmou o deploy. Nao repetir o mesmo conector sem mudanca de acesso.

## Trends e TV publicados (2026-10-15 local)

Revisao 1c1e134 integrada como 95613fb: Node 24.22.0/npm 11.21.1; npm run check passou lint/tipos, 53 unidades, build e smoke de 24 paginas. Nove testes Chromium passaram, com keyboard/cards, filtros, expansao, zero/ausencia/erro e viewports 320/390/820/1280px. Fixtures permanecem offline; nenhum fornecedor consultado pela CI. Ambos os jobs PR/main passaram; recibos em [[release-status]].

Probes reais locais e hospedados verificaram seis paises Trends e seis combinacoes TV, timestamps e entradas invalidas. Primeiro e2e precisou nomes acessiveis explicitos nos selects; corrigido, suite final passou. Ajuste de normalizacao de cabecalho no script temporario de probe nao foi falha do app. Primeiro start via npm exec aninhado falhou; comando direto node node_modules/next/dist/bin/next start funcionou. Navegacao IAB pode retornar snapshot antes do commit da rota; esperar estado atual antes de reutilizar indice AX.

Browser real confirmou filtros de canal, expansao de episodio, proximo dia e navegação interna em desktop/mobile. Nenhum erro final pendente nos checks executados. Nao testados Safari/aparelho fisico/carga/quota distribuida; auditoria de dependencias nao repetida, sem dependencias alteradas.

## Esportes e eleicoes (2026-10-16)

Head 503c54e, merge 8b40a43: npm run check e npm run test:e2e finais passaram com Node 24.22.0/npm 11.21.1: lint, tipos, 61 unidades offline, build, 33 rotas HTTP e 12 casos Chromium. CI PR/main passou; provas remotas em [[release-status]]. Nenhuma dependencia mudou.

Probes reais locais e hospedados verificaram os sete seletores, dados e cache. Primeiro probe revelou URL de last-change sem rodada (404), corrigida e coberta por regressao; fixture nao comprova contrato remoto. Labels de select ficaram explicitos e expectativa de data do teste passou a usar a localizacao inglesa real. Script temporario hospedado inicialmente assumiu ordem de atributos html; corrigido para aceitar data-dpl-id antes de lang, sem mudanca no app. Nenhuma falha final pendente.

Browser real: 1280/390/320px local, 390px hospedado; cards, teclado, ligas/estado/busca, selecao eleitoral e expansao de jogos. Zero overflow/erros de aplicacao observados. Captura publicada em [[release-status]]. Nao testados aparelhos fisicos, Safari, carga, quota distribuida nem custos reais; nenhum monitor foi criado.

## Artigos editoriais (2026-10-16)

Node 24/npm 11: check final passou lint/tipos/63 unidades/build/39 rotas e sitemap/robots/404. Treze e2e Chromium passaram, incluindo busca/filtro/reset/teclado/fontes/idioma, canonical/JSON-LD, sem JS e larguras 320/820/1280. Portal deixou de requisitar Trends. Pesquisa real separada retornou dez pautas por US/BR/GB com status ready. QA IAB 1280/390px, navegacao interna, mobile e troca de idioma passaram. Recibos hospedados em [[release-status]].

Sem falha final de teste. Python urllib local teve erro de CA; Node fetch com TLS normal resolveu. Locator Playwright do IAB falhou para select visivel; AX setValue funcionou e fixtures Chromium passaram. Nao testados Safari/aparelhos fisicos/carga, indexacao, views ou execucao futura do heartbeat.

## Arquivo historico validado

69 unidades Node + 3 testes Python separados; 15 Chromium; 54 rotas HTTP. TSE real reconciliado separadamente, SQLite reaberto somente leitura, rollback/duplicatas/SQL bound/retencao testados. E2E cobre seis cargos, ZZ, idioma/filtros, paginacao, vazio e sem JS. IAB local 1280/390 e hosted 1280/390 sem overflow/erro. Planos reais usam indices; fixtures minimas podem escolher scan. Recibo em [[release-status]].

## Comparacao eleitoral 2026/2022

Node 24.22.0/npm 11.21.1: check final passou lint/tipos/71 unidades/build/60 paginas HTTP; 5 testes Python separados e 17 Chromium passaram. Casos novos verificam duas escolhas Senado versus pessoas, ausencia versus zero, sigla/numero sem fusoes, quarentena/reconciliacao, cobertura presidencial completa, exportacao v1/v2, todos os cargos, idiomas, turno2 ausente, 320/390/820/1280 e leitura sem JavaScript. Traces de comparison/elections/history/API incluem SQLite. Captura oficial separada dos testes offline. Datas de captura visiveis no topo. Evidencias remotas em [[release-status]].

A primeira importacao falhou por divergencia real nos recortes RO e levou a quarentena explicita, nao ao relaxamento geral da reconciliacao. Chamadas npx dentro de npx --call deram EUSAGE antes de executar checks; usar node node_modules/prettier/bin/prettier.cjs no ambiente Node24 selecionado. Checks finais completos passaram. Parar servidor proprio antes de rebuild para nao misturar chunks.

## Atualizacao TSE automatizada

PR #10: 74 testes Node, 11 Python, 17 Chromium, lint/tipos/build e 60 rotas HTTP passaram. CI inclui Python offline, sem download TSE ou permissoes de escrita. Gates sinteticos cobrem perda de cobertura, RO resolvido, ID/data/tipo, turno 2 parcial, transporte e integridade do par arquivo/manifest. Exportacao hospedada comparada integralmente ao canonico; testes UI aceitam futuras atualizacoes validas.

CA Python macOS ausente foi resolvido usando bundle do sistema, mantendo TLS verificado. Caminho Prettier .ts para componente .tsx corrigido antes dos checks. Nenhuma falha final pendente. Probes reais e recibos em [[release-status]].

## Primeiro heartbeat editorial

PR #11: Node 24/npm 11, lint/tipos, 74 unidades, build e 63 paginas HTTP passaram; 18 casos Chromium passaram. Novo caso exercita filtro Ciclismo, teclado, PT/ES/EN, referencias/disclosure e 320/390/1280px. Testes existentes de leitura sem JavaScript, ausencia de chamadas Trends e metadados preservados. Python sem alteracao nao foi rerodado localmente; ambos os jobs CI PR/main, incluindo Python, passaram. Nenhuma falha final de aplicacao.

Fontes atuais lidas separadamente; conversoes do instante anunciado conferidas com Intl/zonas IANA. IAB local e hospedado mostrou leitura e anchors sem overflow/console errors. Probes anonimos e revisoes exatas em [[release-status]]. Safari/aparelhos fisicos, carga, indexacao e crescimento de audiencia nao testados. Scan inicial do cerebro sinalizou pontuacao apos hashes/IDs e nomes ZIP/transcricoes; classificacao revisada confirmou falsos positivos, nenhum segredo encontrado.

## Consolidacao 16 outubro

PR #12, head ee85956439d502f810531fa7dbd86822d7c5cbc7. Check local passou lint/tipos/unidades/build/60 rotas HTTP; rerun final de lint/tipos/unidades passou 79 testes. Python 11 e Chromium 20 passaram. A correcao do comando CLI foi coberta por execucao real e regressao offline; os dois jobs CI finais da PR e da main passaram, conforme [[release-status]]. Nenhum fixture virou dado publicado.

Manual IAB 390/1280px: layout, navegacao, privacidade PT/ES, retorno e console sem erro. Safari nativo macOS: portal-natureza, filtro 6h, idioma PT/EN, renderizacao visual. Dados locais velhos exibiram stale/indisponivel corretamente; consulta limitada posterior confirmou recuperacao MET, sem ocultar USGS stale. Chromium cobre leitura EN/PT/ES com resposta de dados atrasada, nao banda/CPU completa. Telefone fisico/Safari mobile, carga/multirregiao, indice Google e audiencia continuam nao verificados.

Publico: Nove paginas home/privacy/nature EN/PT/ES responderam HTTP200 com CSP e deployment ID exato em 2026-10-16T21:10:19Z. As tres paginas de privacidade identificam operador/host e removem o aviso de pre-lancamento. ops:check as 21:10:06Z retornou exit0: oito feeds representativos ready naquele instante. Navegacao mobile portal-natureza-retorno e desktop publicos sem overflow/erro de aplicacao; USGS posteriormente stale permaneceu sinalizado, sem novo timestamp. Capturas /tmp/gld-consolidation/published-mobile.png e published-desktop.png. Servidor local de QA encerrado; viewport restaurado.. Sem reproduzir contatos publicos, tokens ou logs de visitantes em artefatos.

## Validacao de esportes e FX, 16 outubro

PR13: check87 unit + lint/types/build/HTTP, Python11 e Chromium25 passaram. Cinco novos fluxos browser incluem temporadas/rodadas, time/idioma, falha isolada da tabela, lacunas FX e respostas tardias; seletor de moeda segue funcional sem taxa recente. QA real local/publico390/1280 confirmou conteudo, identidade, ausencia de overlay/overflow/erros e interacoes. Mobile320 coberto em Chromium. O plugin Browser separado nao estava listado; CUA nativo fez UI manual e a suite existente Playwright foi executada conforme contrato do repo. Nao usou automacaoUI por shell. Evidencia de producao e ops stale em [[release-status]].

## Heartbeat TSE de 19 outubro

PR14: Node 24.22.0/npm 11.21.1, Python 3.12.4. test:history-import (11 testes), check (87 unidades)/lint/tipos/build/smoke e 25 testes Chromium passaram. Regressao browser agora confere ambos os cargos de RO com totais retidos e estados pendentes separados. Primeiro e2e falhou por seletor novo apontar apenas h2; corrigido para a regiao de resultados, lint e suite completa repetidos com sucesso. Nenhuma falha final pendente.

O plugin Browser separado nao esta listado; suite Playwright existente conforme AGENTS e CUA para UI manual. Fluxo local/publico: selecionar cargo e RO, ler 2026/2022, alternar idioma mantendo a query. Mudar cargo reinicia estado para SP; QA precisa escolher RO novamente (comportamento existente, sem mudanca nesta entrega). Local 390/1280 PT/ES e publico 390/1280 PT/EN sem overlay/overflow/erros no console; screenshots inspecionados no navegador. Dispositivos fisicos/Safari mobile/carga nao testados. Fonte real adquirida uma vez, separada dos fixtures offline. Probes publicos/CI em [[release-status]].

## Edicao editorial de 19 outubro

PR15: check passou 87 testes Node, lint/tipos/build/HTTP; importacao offline passou 11 testes Python; suite final passou 25 testes Chromium. Expectativas existentes atualizadas para a quarta leitura e destaque do portal. Nenhuma falha final pendente; verificacao factual corrigiu a referencia a 10 outubro para data de atualizacao, conforme Nagoya. Os gates foram repetidos apos essa edicao. Nao foi adicionada suite redundante para o texto.

Inspecao manual local 390px PT: filtro Paradesporto, leitura, indice e ancora de fonte; desktop1280 ES e troca para EN preservaram artigo/retorno interno. Sem overflow ou console erro. A interrupcao do turno encerrou servidor/abas temporarios; reiniciados para concluir QA, sem falha de produto. Seletores CUA devem usar papel/nome; getByRole nao suporta level nessa ponte, embora Playwright do repositorio suporte. Provas publicas/CI em [[release-status]]. Nao realizados: telefone fisico, Safari mobile, carga distribuida, indexacao/trafego e revisao editorial humana.

## Previsao mexicana publicada, 19 outubro

PR16: Node 24.22.0/npm 11.21.1; check passou 90 unidades/lint/tipos/build/HTTP, importacao offline 11 Python e suite Chromium 27 casos. Novos casos cobrem portal por teclado, EN/PT/ES, refresh/ausencia de fixture em producao, retorno natureza/cidade, 320/1280px, SSR sem JavaScript, metadata/sitemap e rejeicao de labs/cidades nao aprovadas. CI PR/main passou ambos os jobs; [[release-status]].

UI local e publica com dados reais separada dos fixtures: mobile/desktop, selecao de dia/Enter, tabela com rolagem por teclado, refresh mantendo selecao/timestamps, idiomas e retorno. Sem overflow/console warnings/errors. Stale local apos expiry foi preservado; producao recebeu forecast atualizado ready, sem falsificar datas. Nao testados telefone fisico/mobileSafari, carga, quota distribuida ou indexacao. ops:check teve USGS stale; demais sete feeds ready, registrado separadamente do deploy. Artefatos temporarios publicos, sem contatos ou logs de visitantes.

## Correcao USGS, 19 outubro

PR17: check completo92 testes Node/lint/tipos/build/HTTP, Python11 e Chromium29 passaram. Dois novos cenarios de servidor falharam antes da correcao: SWR apos18min/20visitantes e latencia adiando a proxima rodada. Fixtures tambem preservam corpo realmente expirado/stale, falha/retencao, Retry-After e MET condicional/zero request sem identidade. Novos fluxos Chromium provam minuto portal/natureza, cinco minutos futebol/FX e pausa/resume em aba oculta.

Primeira suite browser28/29: seletor de texto exato nao incluia sufixo acessivel do evento. Nome semantico na regiao de terremotos corrigiu teste, sem remover conteudo para leitor de tela. Check/Python/browser completos repetidos apos ultimo ajuste de cache e passaram. Dados reais separados dos fixtures; duas observacoes locais65s apartadas e duas publicas registraram fontes mais novas. UI mobile/desktop PT/EN/ES sem overflow/console errors, filtros/refresh e navegacao conferidos. Nao testados aparelho fisico/Safari mobile/carga distribuida ou disponibilidade sustentada.

## WebKit/carga, 19 outubro

PR18 adiciona npm run test:e2e:webkit com descriptor iPhone13; Chromium continua padrao/CI. Node24.22.0/npm11.21.1, Next16.4.1, Playwright1.64.1/WebKit27.2 revision2370, macOS27.0.1/M3Pro/18GiB. Xcode ausente e list_sims falhou por simctl indisponivel; NAO e Safari iOS nativo/aparelho fisico. Plugin Browser separado ausente; Playwright do repositorio para suite, CUA para UI manual. Binario WebKit correspondente foi obtido do provedor oficial; nenhuma dependencia/lockfile mudou.

Inicial27/29: dois cenarios geraram erros de access-control ao cancelar prefetch RSC durante navegacao. Todos os destinos esperados renderizaram, mas guards de erro falharam. Historico reproduziu o erro sem interceptacao de rede do browser. Correcao: prefetch=false em header/footer, BrazilElectionAccess e HistoryAccess. Navegacao continua NextLink; reduz requisicoes especulativas, com possivel espera ao abrir destino antes aquecido. Nao mudou CSP/headers/dependencias nem ignorou erros. Contexto primario: https://github.com/microsoft/playwright/issues/42823 e https://playwright.dev/docs/browsers ; nao atribuir todo access-control a CORS nem dizer que WebKit e Safari nativo.

Final: check92 unidades/lint/tipos/build/HTTP, Python11, Chromium29 e WebKit29 passaram; mais3 controles temporarios sem interceptacao passaram. Dois erros temporarios do controlador eram formato localizado de1000 (virgula/ponto/sem separador); ajustado seletor numerico, sem alterar produto. UI manual390/1280, governadorSP, PT/EN e navegacao interna sem overflow/warn/error; captura real de WebKit /tmp/global-live-data-webkit-mobile.png inspecionada.

Carga final local: 3.164 requests em~76s, etapas1/5/15/1 clientes, think100ms, limite2000/etapa. P95 respectivamente46.56/42.59/39.52/47.94ms, pico127.47req/s na etapa15, zero erro; cold144.90ms. Dez URLs: HTML localizado, comparacao SQL, exportbr2022 e APIdata. USGS fixture1000eventos/transporte100ms, MET desativado; fetch externo bloqueado. Durante carga, apenas2 fetches simulados USGS, espacados60.297s; nenhum externo. Havia o mesmo host para cliente/servidor, um processo; NAO mede capacidade Vercel/CDN, usuarios reais, multirregiao, coldstarts em escala, banda/CPU limitada ou vazao real das APIs. Baseline anterior1591requests tambem passou. Scripts/relatorios temporarios /tmp/gld-load-final*; nao incorporar fixtures ao runtime publicado.

Producao/CI remotas: [[release-status]]. Cotacao e migracao de dominio/Google: [[launch-readiness]].

## Edicao Getafe-Rayo, 19 outubro

Node 24.22.0/npm 11.21.1: check com lint/tipos, 92 testes unitarios, build e smoke HTTP; 11 testes Python; suite final Chromium 30/30. Lint/tipos repetidos depois do ajuste do teste passaram. Primeira suite 29/30: seletor novo omitiu prefixo acessivel Keep exploring; corrigido para nome completo, sem relaxar produto, CSP ou guards. Chamadas live/depth do novo fluxo sao interceptadas com erro sintetico, sem depender de APIs no CI.

CUA manual: indice PT -> filtro Futebol -> leitura -> indice/fontes internas -> ES -> leitura relacionada; larguras 390/1280, sem overflow/overlay/warn/error e paginas legiveis. Seletor manual com exact=true nao correspondia ao texto do label que inclui options; usar label sem exact, como no teste. Browser plugin ausente; Playwright do repositorio + CUA. Safari iOS nativo e carga nao foram repetidos nesta mudanca editorial. Nao inferir indexacao, views, revisao humana ou saude das APIs desses checks.

Python urllib inicial nao encontrou CA confiavel; leitura HTTPS posterior usou /etc/ssl/cert.pem com verificacao TLS preservada. Conteudo/fuso ancorados nas fontes atuais, nao no snippet isolado. Resultados remotos desta edicao em [[release-status]].

## Correcao do refresh USD, 19 outubro local

Node 24.22.0: check com 92 testes unitarios/lint/tipos/build/smoke HTTP, Python 11, Chromium 33/33 e WebKit 33/33 passaram. Regressoes: error->ready apos prazo incluindo uma resposta SWR antiga, sem tentativa antecipada, pausa em aba oculta/retomada, valor preservado, timeout de 20s e isolamento de resposta atrasada. Teste de recuperacao falhou contra o codigo original (uma requisicao em vez de duas) e passou com correcao. Primeira suite focada 2/3: fixture de visibilidade tentava preencher conversor que nao existe sem taxa; corrigida para iniciar com dado valido. Nao enfraquecidos guards.

CUA real em 390x844/1280x900: cache local antigo mostrou erro e passou automaticamente a quatro taxas USD, consultadas 00:38 UTC; conversao de 250 USD para JPY, consulta manual, 90 dias e PT/EN/ES funcionaram. Reuso preservou checkedAt/retrievedAt. Sem blank/overlay/overflow/warn/error. Browser plugin ausente; Playwright do repositorio e CUA. Safari iOS nativo e carga nao executados nesta correcao. Nao repetir equivalencia entre WebKit e iPhone fisico. Consulta do conector Vercel 403 sem acesso ao escopo; CLI ausente, dashboard autenticado confirmou Production, sem alterar acesso. Recibos remotos em [[release-status]].

## Edicao WNBA, 19 outubro local

Node24.22.0/npm11.21.1: check com lint/tipos,92 testes unitarios,build/smoke HTTP;11 Python; Chromium final33/33 passaram. Primeiro check detectou icone ausente para novo topico; CircleDot foi adicionado ao mapa tipado. Primeira suite32/33 esperava na home um artigo que saiu do recorte das duas leituras mais recentes; locator atualizado para WNBA, mantendo assercoes de navegacao/overflow/console. Suite completa repetida passou; nenhum gate relaxado.

CUA local390x844/1280x900: filtro Basquete, leituraPT/EN/ES, indice/fontes, idioma e retorno interno, sem overflow/warn/error. Publico mobile390: leitura, PT->EN e retorno ao indice confirmados sem overflow/warn/error. Nove paginas HTTP, Article JSON-LD/quatro fontes, canonical/hreflang/disclosure e sitemap75 passaram. WebKit, Safari iOS nativo e carga nao repetidos para este artigo. ServidorQA proprio e abas temporarias encerrados; viewport restaurado. Sem fixtures publicadas ou dependencias novas. Recibos e ops pontual em [[release-status]].

## Edicao Espanha, 20 outubro 2026

Node 24.22.0: check passou com lint/types, 92 testes unitarios, build e HTTP smoke; Python ingestion 11/11. Primeiro Chromium 32/33: timeout no beforeEach de depth.spec.ts:86, antes de assercao de produto. Causa nao estabelecida. Suite completa repetida sem alterar codigo, assercoes ou timeouts: 33/33 em 26,3s. Logs temporarios: /tmp/gld-clock-checks.log e /tmp/gld-clock-e2e-rerun.log; podem expirar.

CUA local 390x844/1280x900: leitura EN/PT/ES, filtro Fusos horarios, indice/fontes, idioma e retorno interno, sem overflow ou warn/error. Publico 390px: leitura PT, idioma ES e retorno/filtro mostraram uma leitura, sem overflow ou warn/error. Nove paginas anonimas passaram com deployment correto, CSP, Article JSON-LD/tres fontes, canonical/hreflang/disclosure; sitemap 78 URLs. Um ops:check em 07:59:48Z retornou oito feeds representativos ready; amostra pontual, nao garantia continua. WebKit, Safari iOS nativo e carga nao repetidos. Servidor e abas proprias encerrados; viewport restaurado. CI/recibos e verificacao direta Ready pendente em [[release-status]].

## Edicao India-Zimbabue feminino, 20 outubro 2026

Node24.22.0/npm11.21.1: check com lint/tipos,92 unitarios,build/smoke HTTP;11 Python;33 Chromium passaram na primeira execucao completa, sem falhas de teste. Contagem de catalogo atualizada para8 e locator da home para artigo Espanha ainda presente no recorte latest-two. Nenhuma assercao/timeout/error-check enfraquecida. Log temporario /tmp/gld-cricket-checks.log.

CUA local390x844/1280x900: filtro Criquete, leituraPT/EN/ES, indice/fontes, idioma e retorno interno, sem overflow ou warn/error. Publico390px: leituraPT, idiomaEN e retorno ao indice confirmados sem overflow/warn/error. Nove paginas anonimas, JSON-LD/quatro fontes, canonical/hreflang/disclosure e sitemap81 passaram. WebKit/Safari iOS nativo/carga nao repetidos para esta mudanca editorial. Servidor QA e abas proprias encerrados, viewport restaurado. Um ops:check com oito feeds prontos e ambos CI PR/main em [[release-status]].

A pendencia direta Ready da PR22 foi resolvida nesta rodada pelo dashboard Chrome autenticado; o novo deployment PR23 tambem foi inspecionado nesse canal, sem copiar credenciais ou alterar acesso.

## Brasileirao e NBA preparada - 20 outubro

Node 24.22.0: check com 101 testes unitarios, lint, tipos, build e HTTP smoke; Python 11; Chromium 35; WebKit 35. Todos passaram apos o ajuste final de sincronizacao do clube na URL. O primeiro browser falhou em uma assercao antiga de zero links externos; ela foi corrigida para verificar exatamente o credito SportScore exigido pela licenca. Todas as jornadas interceptam /api/americas para manter CI sem consultas externas.

QA real local e publica em 390/1280 px confirmou tabela com 20 clubes, filtro de resultados, idioma preservando clube e aviso de indisponibilidade do Gremio, sem overflow ou erros de console. CUA representou botoes aria-pressed como checkbox na arvore nativa; no locator Playwright usar role=button. WebKit emula iPhone 13; nao e teste em aparelho iOS. Nesta entrega nao houve teste de carga, Safari nativo ou probe autenticado NBA. Uma verificacao HTTP em Python falhou por CA local; repetida com Node e TLS validado, passou. Evidencias remotas em [[release-status]].

## Edicao League Pass, 20 outubro 2026

Node 24.22.0/npm 11.21.1: check com lint/tipos, 101 unitarios,history/Next build e smoke HTTP ; 11 Python; 35 Chromium passaram na primeira execucao completa. Contagem de catalogo mudou de 8 para 9 e locator da home segue o novo artigo no recorte latest-two. Nenhuma assercao enfraquecida. Log temporario /tmp/gld-editorial-nba-validation.log.

CUA local 390x844/1280x900: leitura PT/EN/ES, filtro Basquete, indice/fontes, idioma e retorno interno, sem overflow ou warn/error. Publico 390px: leitura PT, idioma EN, retorno ao indice e filtro Basketball com duas leituras, sem overflow/warn/error. Uma tentativa de inspecao usou capability viewport no tab e outra usou opcao level nao suportada no locator CUA; corrigidas usando capability do browser e heading por nome, sem alterar o produto. Nove paginas anonimas, deployment correto, CSP, JSON-LD/tres fontes, canonical/hreflang/disclosure e inclusao no sitemap passaram. WebKit, Safari iOS nativo e carga nao repetidos nesta mudanca editorial. Servidor QA e abas proprias encerrados; viewport restaurado. Capturas temporarias /tmp/gld-league-pass-published-mobile.png e /tmp/gld-league-pass-desktop.png. CI e amostra ops em [[release-status]].

## Edicao Orionids, 21 outubro 2026

Node 24.22.0/npm 11.21.1: check com lint/tipos, 101 unitarios, history/Next build e smoke HTTP; 11 Python; 35 Chromium aprovados. Apos ajuste final de clareza em tres frases, check e Chromium completos repetidos com sucesso. Nenhum teste falhou; catalogo ajustado de nove para dez. Logs temporarios /tmp/gld-orionids-validation.log e /tmp/gld-orionids-final-validation.log.

CUA local 390x844/1280x900: leitura PT/EN/ES, idiomas, filtro Ceu noturno com um resultado, indice/fontes, CTA Natureza e retorno, sem overflow ou warn/error. Um locator CUA por label exato e selecao por texto nao localizaram o controle; selecao pelo valor sky e leitura do DOM confirmaram o comportamento sem alterar o produto. AX nativo ficou atrasado em relacao ao filtro; o DOM confirmou um resultado. Capturas temporarias /tmp/gld-orionids-local-mobile.png e /tmp/gld-orionids-local-desktop.png. QA publico e nove paginas anonimas verificadas conforme [[release-status]]. WebKit, iOS Safari nativo e carga nao repetidos para esta mudanca editorial. Servidor local/abas proprias encerrados e viewport restaurado.

## Edicao CPI britanico, 21 outubro 2026

Node 24.22.0/npm 11.21.1: 11 testes Python; check com lint/tipos, 101 unitarios, history/Next build e smoke HTTP; 35 Chromium aprovados na primeira execucao completa. Catalogo 10 para 11 e locator da home ajustado ao artigo atual do latest-two, sem enfraquecer assertions. Log /tmp/gld-uk-cpi-validation.log. Aritmetica Decimal: 240 vezes 1.05 = 252; 252 vezes 1.02 = 257.04; (5 menos 4)/4 = 0.25.

CUA local 390x844/1280x900 confirmou leitura PT/EN/ES, idiomas, Economy com um resultado, indice/fontes, CTA FX e retorno ao indice, sem overflow ou warn/error. Uma tentativa rapida de voltar/trocar idioma permaneceu na pagina de cambio; a retomada pela URL observada restaurou o guia antes de testar idiomas. Nao foi identificado defeito de produto. Capturas /tmp/gld-uk-cpi-local-mobile.png e /tmp/gld-uk-cpi-local-desktop.png. QA publico mobile e nove paginas anonimas conforme [[release-status]]. WebKit, iOS Safari nativo e carga nao repetidos para esta edicao. Servidor QA/abas proprias encerrados e viewport restaurado.

## Edicao Wawrinka, 21 outubro 2026

Node24.22.0/npm11.21.1: 11 Python, check com lint/tipos/101 unitarios/history e Next build/smoke HTTP, 35 Chromium aprovados. Log /tmp/gld-wawrinka-validation.log. Expectativa do catalogo mudou de11 para12; nenhuma assercao enfraquecida. Dias26/27 confirmados segunda/terca por datetime.

Browser plugin ausente; Playwright do repositorio e CUA usados. QA local390x844/1280x900: leitura PT/EN/ES, Tennis com um resultado, sumario/fonteFAQ, idioma preservando slug e CTA retornando ao indice. Sem overflow/console warn/error. Locator CUA por label nao encontrou controle; combobox semantico observado funcionou sem alteracao do produto. Capturas /tmp/gld-wawrinka-local-mobile.png e /tmp/gld-wawrinka-local-desktop.png. WebKit, Safari iOS nativo e carga nao repetidos. QA publico/recibos em [[release-status]]. Servidor e abas proprias encerrados; viewport restaurado.

## Edicao Champions League, 21 outubro 2026

Node24.22.0/npm11.21.1: check com101 unitarios/lint/tipos/history e Next build/smoke HTTP,11 Python e35 Chromium aprovados. Logs /tmp/gld-ucl-final.log e /tmp/gld-ucl-python.log. Primeira suite34/35: locator CPI saiu dos dois artigos recentes. Agora teste verifica articles[0].id preservando prova de navegacao com provider atrasado. Import ausente no ajuste foi capturado pelo build intermediario e corrigido antes da suite completa. Formatter npx aninhado falhou; executado binario instalado, sem novas dependencias.

Browser plugin ausente; Playwright do repositorio usado. QA390x844/1280x900 emPT/EN/ES: identidade, leitura, duas opcoes Futebol, entrada via teclado, idioma mantendo slug, sumario/fontes, CTA Futebol e retorno indice. Sem overflow, overlay ou console warn/error. Script temporario inicialmente esperava barra antes do hash; assercao corrigida, produto intacto e percurso final aprovado. Capturas /tmp/gld-ucl-local-mobile.png e desktop.png; recibo /tmp/gld-ucl-local-qa.json. WebKit, iOS Safari nativo e carga nao repetidos. QA publico e limite Ready em [[release-status]].

## Reincidencia do teste FX na PR42

CI da PR42, run 40200350272, tentativa 1: agregado passou, Chromium34/35; falha fx-refresh.spec.ts:51, conversao sintetica 512.00 ausente. Trace tem apenas duas respostas mock e clockRunFor(59999) comeca 0.742 ms apos o segundo fulfill. Padrao semelhante ao PR38; suspeita de sincronizacao entre resposta e relogio simulado, nao causa estabelecida nem incidente real do provedor. Um unico rerun do job no mesmo SHA passou sem mudar codigo/assertions. Artefatos e analise em /tmp/gld-usgp-pr42-artifacts e /tmp/gld-usgp-ci-triage.json. Uma investigacao focada futura deve sincronizar a aplicacao da resposta antes de avancar o relogio, preservando as verificacoes de prazo, recuperacao e numero de chamadas; nao esconder a falha com retries ilimitados. Recibos em [[release-status]].

## WebKit e carga, 30 outubro

Pedido direto do proprietario apos PR63. Codigo funcional 58e83db27dd8b1535467bd3b9fb8d034a38227a2: 36/36 WebKit iPhone-profile passaram na primeira execucao, Node 24.22.1, Playwright 1.64.1/WebKit 27.2 revision 2370, macOS 27.0.1/Mac15,6/18 GiB. Plugin Browser ausente; suite do repositorio e controlador temporario usando biblioteca instalada. CLI isolado esperou revision 2368 ausente e nao iniciou; nao instalar outra dependencia nem forcar binario divergente. Biblioteca do repositorio usou revision 2370 compativel.

Publico EN/PT/ES em 390 CSS px: artigo, idiomas, sumario/fontes, filtro Rugby league, retorno e vista inicial da comparacao Brasil passaram; tres screenshots inspecionados, zero overflow/overlay/erros/avisos. Nao e Safari nativo: simctl indisponivel. iPhone fisico, teclado/browser chrome nativos, banda/CPU limitadas continuam pendentes.

Carga local isolada final 15:38:29Z: 4.805 requests em etapas 1/5/15/30/1, mais 30 concorrentes frios e 1 checagem de recuperacao =4.836 HTTP. Pausa 100 ms, teto 2.000/etapa, 64.2 s. P95 por etapa 41.89/42.53/62.75/132.20/46.38 ms; pico 169.15 req/s; P95 frio 175.01 ms. Zero falha final. Trinta cold callers compartilharam 1 operacao upstream; duas no total, 60.877 s apartadas. Somente USGS sintetico com 1.000 eventos/transporte 100 ms; MET/config privada vazios, fetch externo bloqueado, zero chamada externa.

Harness inicial exigia ready universalmente e falhou em uma resposta stale. Date HTTP tem precisao de segundos; validade 60 s pode terminar antes do retry minimo 60 s contado do inicio da operacao. Inspecao de ProviderCache/responseTiming confirmou comportamento intencional. Harness final validou expiry/status, fonte preservada, transicao menor que 1 s e recuperacao com fonte nova: uma resposta stale 394 ms apos expirar, depois ready. Nenhum guard de produto, fonte, timeout ou cache foi alterado. Sem defeito funcional; PR64 somente consolida docs/OPERATIONS.md e HANDOFF.md.

Gerador e servidor no mesmo host, um processo: nao prova capacidade Vercel/CDN, usuarios simultaneos reais, multirregiao ou vazao das APIs. Sete JSON historicos bytes/mtime preservados. Isolamento/fixtures nao foram ao Git/deploy. Scripts/metricas/capturas /tmp/gld-mobile-20261030-*; servidor 3102 e browsers encerrados. Recibos em [[release-status]].

## Safari nativo e sincronizacao FX, 30 outubro

Xcode 27.2 (27B52) e iOS 27.2 arm64 (24B8117) instalados da Apple, apos autorizacoes explicitas do contrato e da limpeza somente dos caches de download npm/pip/uv/Homebrew. Dispositivo dedicado Global Live Data - iPhone 13, 390x844 e paisagem, Safari nativo via DeviceHub. Nao e telefone fisico. O runtime adicional 24B91016s falhou no Streaming Extractor; o 24B8117 funcional dispensa retry. Disco chegou a 296 MiB livres e recuperou cerca de 2.4 GiB; verificar antes de instalar mais. Nao apagar outros arquivos por inferencia.

Defeito reproduzido em 3e0025d: input de 13 px no seletor de cidade dispara zoom de foco e corta a borda esquerda, persistindo apos fechar teclado. Correcao em app/globals.css: input/select de 16 px em tela estreita/ponteiro coarse; filtros empilhados abaixo de 360 px, pinch zoom preservado. Regressao existente verifica foco, tres fontes >=16 px, bounds 320/390/844, pesquisa Sao e Escape. Safari nativo confirmou teclado/pesquisa/selecao sem recorte local e publicado em 8200227; rechecagem do teclado/pesquisa sem recorte tambem em a5ce629. Captura final /tmp/gld-ios-native-20261030-picker-final.jpg.

Fluxos nativos amostrados: portal/Brasileirao/Flamengo; FX com teclado numerico, 250 USD, 30/90 dias e tabela; DEL rodada 1 e time interno; Mexico ES, dia 5 novembro, periodos de 6 h, scroll horizontal e rotacao; comparacao governador/RN/turno 2 com 2022 ausente; filtro Rugby league, artigo EN/PT/ES e ancora de fontes. Sao evidencias de UI, nao reconciliacao de fonte nem cobertura exaustiva.

Node 24.22.1: check com 101 unidades/lint/tipos/build/HTTP e 11 Python passaram; 36 Chromium e 36 WebKit passaram apos CSS final. CI da PR65 passou; main encontrou corrida preexistente no teste FX: contador da rota avancava antes de a resposta ser consumida. Trace registra clockRunFor 59999 antes do fim da segunda resposta, acionando timeout artificial de 20 s. Follow-up altera somente fixture/assert: checkedAt distinto e espera do texto renderizado antes de avancar; prazos/contagens/recuperacao preservados. Dez repeticoes em cada engine (20/20), check 101 e suite integral 72/72 passaram. Primeiro locator assumiu en-US, depois pontuacao Chromium; ajustado a en-GB e comma/at dos dois engines, com mesma data/hora exata. Nenhum retry/timeout do produto alterado.

Local 320/1280 visualmente inspecionado, sem overflow/erro de console. Publico EN/PT/ES preservou Sao Paulo ao trocar idioma; erro de extensao Chrome identificado fora do site, nenhum erro da aplicacao observado. Console Safari nativo, telefone fisico, banda/CPU restritos e capacidade distribuida nao medidos. Carga de 4.836 HTTP da PR64 mantida como evidencia separada, nao repetida para CSS. Logs/capturas temporarios /tmp/gld-ios-native-20261030-*; CI/Ready em [[release-status]].

Continuacao tecnica: Xcode 27 usa /Applications/Xcode.app/Contents/Applications/DeviceHub.app; Simulator.app antigo ausente. AX nativo mostra barras/teclado, nao DOM web; confirmar screenshot apos transicao antes de clicar. Para Node 24 usar binario verificado, nao confiar no symlink Homebrew node@24 (reportou 25.8.0). Python HTTPS requer bundle /etc/ssl/cert.pem neste ambiente, mantendo verificacao TLS.

## Guia Mexico GP, 30 outubro 20:12 UTC

Node24.22.1/Python3.12.4: check completo com101 unitarios, lint/types, history build, Next build e HTTPsmoke; Python11 e Chromium36 passaram. Dezesseis conversoes conferidas independentemente com zoneinfo/Intl. Seis fluxos locais EN/PT/ES em390/1280px passaram filtro Motorsport2, teclado, idiomas, sumario/fontes, metadata, CTA para previsao e retorno; espanhol legivel sem JavaScript. Capturas locais/publicas inspecionadas, sem overflow/overlay/erros/avisos finais ou fetch Trends. Browser skill indisponivel; Playwright do repo para QA, CUA para painel autenticado.

Harness temporario inicial usou label exato do select e presumiu heading traduzido; labels reais/curadoria corrigiram apenas asserts, sem patch no produto. Screenshot inicial apos click capturou antes do smooth-scroll; captura refeita com scrollIntoViewIfNeeded/toBeInViewport. Scripts temporarios nao entram no repo. WebKit, Safari iOS nativo e carga nao repetidos para esta edicao; resultados anteriores nao sao novas execucoes.

Publico20:25:10.740Z: PT390/EN1280/ES390, HTTP200,16 conversoes, quatro fontes, AI disclosure, canonical/hreflang/ArticleJSONLD, filtro/teclado/locale/ancora e sitemap passaram. CTA publico validado por href; abertura local com MET desativado nao comprova tempo real mexicano. Capturas publicas PTtopo/ENleitura inspecionadas. Extracao de marcador em query de scripts retornou vazio; verificacao do HTML bruto em20:26:19.075Z confirmou marcador exato/CSP nos tres idiomas. Recibos em [[release-status]]. Servidor proprio3102 encerrado; piloto3147 preservado. Temporarios /tmp/gld-mexico-*.

## Patch Next e rodada editorial de 17 novembro

O build com Next 16.4.1 parou com SecurityFatalError depois de 101 unitários e compilação. Auditoria de produção confirmou dois avisos moderados em um pacote: GHSA-mfr8-8qww-v76h e GHSA-vc7v-qv4w-wrv8, corrigidos em 16.4.5. Há unstable_cache no app, mas revisão não encontrou use-cache/CacheComponents/root-params exigidos nesses cenários; não inferir exploração. Atualização mínima Next+eslint-config-next16.4.5 com --ignore-scripts; lock alterou apenas família Next, sem bypass, permissões do CI ou React.

Pós-patch: auditoria de produção sem achados; auditoria completa com 15 achados de desenvolvimento (6 moderados e 9 altos), propagados de minimatch/picomatch. Não aplicar audit fix --force nem downgrade para a versão 14 no lint. Manutenção separada documentada em docs/DEPENDENCIES.md. Check completo com 101 testes unitários, 11 testes de importação, 37 testes Chromium e 37 testes WebKit com perfil iPhone passaram. WebKit é emulação, não Safari nativo. Datas foram verificadas independentemente por zoneinfo/Intl.

Harness temporário de HTML público inicialmente assumiu html-lang como primeiro atributo; Vercel inseriu data-dpl-id antes. Corrigir parser para ler lang independentemente da ordem, mantendo asserção do ID exato. Não houve erro de produto. CUA Cancel em menu nativo expirou; selecionar uma janela existente pelo menu fechou-o. Abrir perfil pode criar janela em segundo plano: escolher a nova janela antes da aba de Vercel. Nunca armazenar conteúdo de abas alheias. Resposta 403 do conector não foi contornado com mudança de acesso: painel autenticado permitido por docs/DEPLOYMENT.

## Guia de dardos, 18 novembro

Node 24.22.1/Python 3.12.4. O primeiro check detectou ausência do ícone para o novo filtro; inclusão de `darts: CircleDot` corrigiu o contrato tipado antes da rodada final. Check final passou lint/tipos, 101 testes unitários, build/history e HTTP smoke; 11 testes Python de importação e 37 Chromium passaram. `git diff --check` limpo. Nenhuma dependência, provider, permissão de CI ou automação alterada; sete JSON históricos mantiveram bytes e mtimes até depois do merge.

Seis jornadas locais EN/PT/ES em 390/1280 px concluídas em 06:42:02.711Z: filtro Darts, abertura por teclado, sete parágrafos por idioma, quatro fontes, sumário, citações, índice/Voltar, troca de idioma, canonical/Article e divulgação. Espanhol sem JavaScript legível. Três capturas locais inspecionadas; sem overflow, overlay ou erros/avisos de aplicação/console e sem requests visitantes a Trends. Locator temporário de select com label exato não casava o nome acessível; ajuste apenas no harness. Um screenshot após âncora capturou a transição suave, portanto não comprova visual do painel de fontes.

Produção: três jornadas PT390/EN1280/ES390 e espanhol sem JavaScript aprovadas às 06:51:36.234Z; duas capturas públicas de leitura inspecionadas, mesmos controles/asserts sem achados. HTTP em 06:51:22.227978Z confirmou idioma, título/Article, quatro fontes, canonical/hreflang, CSP, sitemap e ID exato. Safari nativo, WebKit e carga não repetidos nesta edição de conteúdo; revisão humana não executada. Recibos duráveis/CI em [[release-status]], temporários `/tmp/gld-darts-*`. Servidor próprio 3102 encerrado.

Conector Vercel e combined status GitHub retornaram 403. Painel autenticado existente comprovou Ready/Production/branch/SHA; gh somente leitura forneceu URL de deploy e CI main, sem ampliar acesso. Em Chrome nativo, foco e `setValue` na barra de endereço seguido de Return funcionaram; hotkeys anteriores não haviam navegado. Não tratar tentativa sem mudança visível como navegação concluída.

## Guia GTA VI, 18 novembro

Node 24.22.1/Python 3.12.4. Check passou lint/tipos, 101 unidades, build/history e HTTP smoke; 11 importações Python e 37 Chromium passaram sem falha de aplicação. Git diff --check limpo; sete JSON históricos mantiveram SHA-256 e mtimeNs até depois do merge. Sem dependências, providers, permissões de CI ou automações alteradas.

Seis jornadas locais PT/EN/ES em 390/1280 px concluídas em 12:38:11.803Z: filtro Gaming, sete parágrafos, cinco referências, abertura por teclado, sumário/citações, idioma, índice/Voltar, canonical/Article e divulgação. Espanhol sem JavaScript. Cinco capturas locais inspecionadas, incluindo corpo mobile e nota editorial. Sem overflow/overlay, erros de aplicação, warnings/errors de console ou requisições visitantes a Trends. Rolagem instantânea no harness permitiu capturar fontes e divulgação integralmente; sem alteração no comportamento do produto.

HTTP público em 12:44:16.466627 UTC: PT/EN/ES 200 com idioma, título/Article, cinco fontes, canonical/hreflang, CSP, sitemap e deployment exato. Três jornadas públicas PT390/EN1280/ES390 e espanhol sem JavaScript passaram em 12:44:32.900Z; duas capturas públicas mobile/desktop inspecionadas, sem achados nos mesmos controles. Browser plugin indisponível; Playwright do repositório foi usado. WebKit, Safari nativo, carga e revisão humana não repetidos nesta edição de conteúdo. Servidor próprio 3102 encerrado.

Vercel MCP retornou 403; painel autenticado existente confirmou Ready/Production/main e SHA completo, sem ampliar acesso. A janela Chrome ativa apontava para outra página; foi selecionada a aba do deployment existente e atualizada para o URL retornado pelo GitHub, sem editar outras abas. Recibos duráveis/CI em [[release-status]]; temporários `/tmp/gld-gta-*`.

## Guia de snooker, 18 novembro

Node 24.22.1/Python 3.12.4: check com lint/tipos/101 unidades/build/history/HTTP smoke, 11 importações e 37 Chromium passaram. Nenhuma falha de aplicação ou correção de código necessária. Sete JSON históricos preservaram bytes e mtimeNs após merge, sem executar TSE nesta rodada.

Seis jornadas locais EN/PT/ES 390/1280 px às 18:41:27.019Z: oito parágrafos, quatro fontes, filtro Snooker, teclado, canonical/Article, idioma, índice/Voltar, sumário/citações e disclosure. Espanhol sem JavaScript. Quatro capturas (topos mobile/desktop, corpo e nota editorial mobile) inspecionadas. Sem overflow/overlay, erros de aplicação/console ou request visitante a Trends.

HTTP público 2026-11-18T18:46:46.405640+00:00: três idiomas 200, ID exato do deploy, título/Article, quatro fontes, canonical/hreflang, CSP e sitemap. Três jornadas públicas e espanhol sem JavaScript passaram às 2026-11-18T18:47:05.500Z; duas capturas públicas inspecionadas. Playwright do repositório foi usado porque Browser plugin estava indisponível. WebKit, Safari nativo, carga e revisão humana não repetidos nesta edição de conteúdo. Servidor próprio 3102 encerrado.

Vercel MCP 403: inspeção no painel já autenticado, sem ampliar acesso. `setValue` na barra mudou o texto mas deixou a página antiga; clicar a barra, selecionar tudo, digitar URL e Return carregou o novo deploy. Confirmar URL do conteúdo, não somente texto da barra. Recibos CI/Production em [[release-status]].

## Guia Voyager, 19 novembro

Check com lint/tipos/101 unidades/history/build/HTTP, 11 importações e 37 Chromium passaram. Seis jornadas locais EN/PT/ES 390/1280 px às 00:40:21.398Z: oito parágrafos, quatro fontes, filtro Céu noturno, teclado, metadata, idioma, índice/Voltar e sumário/citações. Espanhol sem JavaScript. Quatro capturas inspecionadas, sem overflow, overlay, erros/avisos de console ou request visitante Trends. Sete JSON históricos preservaram bytes/mtimes; nenhum refresh TSE editorial.

HTTP público 2026-11-19T00:46:20.862448+00:00: EN/PT/ES 200, dpl exato, Article/canonical/hreflang/CSP/sitemap. Três jornadas públicas e espanhol sem JavaScript às 2026-11-19T00:46:32.651Z, duas capturas inspecionadas. Browser plugin ausente: Playwright do repositório. WebKit, Safari nativo, carga e revisão humana não repetidos nesta edição de conteúdo.

MCP Vercel voltou 403; inspeção do painel já autenticado, sem ampliar permissões. Chrome abriu seletor de perfis; perfil Pessoal existente tinha aba do deploy anterior. Usar URL do status do commit exato e verificar conteúdo, não só barra. Servidor próprio encerrado; [[release-status]].

## Guia Thanksgiving, 19 novembro

Lint/tipos/101 unidades/history/build/HTTP, 11 importações e 37 Chromium passaram. Seis jornadas locais EN/PT/ES 390/1280 px em 2026-11-19T06:45:22.645Z: oito parágrafos, quatro fontes, Economia, teclado, metadata, idioma, câmbio/Voltar e sumário/citações. Espanhol sem JavaScript. Quatro capturas inspecionadas; nenhum overflow, erro/aviso de console, overlay ou request Trends. Fixtures sintéticas somente no destino câmbio para navegação, sem afirmar validação do provedor. Sete JSON históricos preservaram bytes/mtimes; sem refresh TSE.

HTTP público 2026-11-19T06:52:16.770635+00:00 com EN/PT/ES 200, dpl exato, Article/canonical/hreflang/CSP/sitemap; três jornadas públicas e espanhol sem JS em 2026-11-19T06:52:32.436Z. Capturas públicas mobile/desktop inspecionadas. Playwright do repositório porque Browser plugin não disponível. WebKit, Safari nativo, carga e revisão humana não repetidos nesta edição de conteúdo.

Conector Vercel 403; painel já autenticado verificou ambiente, status e SHA completo. Sem alteração de credenciais/permissões. Servidor 3102 encerrado; [[release-status]].

## Guia Copa Davis, 19 novembro

Lint/tipos/101 unidades/history/build/HTTP, 11 importações e 37 Chromium passaram. Seis jornadas locais EN/PT/ES 390/1280 px em 2026-11-19T12:46:32.156Z: oito parágrafos, quatro fontes, filtro Tênis, teclado, metadata, idiomas, sumário/citações e guia de placar/Voltar. Espanhol sem JavaScript. Quatro capturas inspecionadas; nenhum overflow, overlay, aviso/erro de console ou request Trends. Jornadas adicionais não precisaram de mocks. Sete JSON históricos preservaram bytes/mtimes; sem refresh TSE.

HTTP público 2026-11-19T12:52:21.528948+00:00 com EN/PT/ES 200, dpl exato, Article/canonical/hreflang/CSP/sitemap; três jornadas públicas e espanhol sem JS em 2026-11-19T12:52:37.943Z. Capturas públicas mobile/desktop inspecionadas. Playwright do repositório porque Browser plugin não estava listado para QA. WebKit, Safari nativo, carga e revisão humana não repetidos.

Conector Vercel 403; sessão pessoal já autenticada verificou Ready/Production/main e SHA completo. Uma extensão de navegador ficou disponível durante a verificação: preferir aba CUA vinculada por ID/URL para não depender da janela nativa em primeiro plano quando o usuário alterna perfis. Nenhuma credencial/permissão alterada. Servidor 3102 encerrado; [[release-status]].

## Guia RSM Classic, 19 novembro

Lint/tipos/101 unidades/history/build/HTTP, 11 importações e 37 Chromium passaram. Seis jornadas locais EN/PT/ES 390/1280 px em 2026-11-19T18:49:17.851Z: oito parágrafos, quatro fontes, filtro Golfe, teclado, metadata, idiomas, sumário/citações e índice/Voltar. Espanhol sem JavaScript; quatro capturas inspecionadas. Nenhum overflow, overlay, aviso/erro de console, erro de aplicação ou request Trends. Leitura sem mocks. Sete JSON históricos preservaram bytes/mtimes; sem refresh TSE editorial.

HTTP público 2026-11-19T18:55:34.331478+00:00: EN/PT/ES 200, dpl exato, Article/canonical/hreflang/CSP/sitemap; três jornadas públicas e espanhol sem JS em 2026-11-19T18:55:48.072Z. Capturas públicas mobile/desktop inspecionadas. QA com Playwright do repositório. WebKit, Safari nativo, carga e revisão humana não repetidos.

MCP Vercel 403; painel existente autenticado na aba vinculada verificou Ready/Production/main e SHA completo. Nenhuma credencial/permissão modificada. Servidor próprio 3102 encerrado; [[release-status]].

## Focus: validação de 23 novembro

Head cac1fcebe836dd48fca52119dfd6a9e6c0d78eaf: check passou lint/tipos/101 unidades/history/build/HTTP; 11 importações e 37 Chromium passaram. Seis leituras EN/PT/ES em 390/1280 px e espanhol sem JavaScript verificaram oito parágrafos, quatro fontes, metadata, Economy/busca, teclado, índice/citações, idioma e câmbio/Back. Quatro capturas inspecionadas legíveis. Testes usam fixtures apenas no destino FX/depth, não como prova de fornecedor.

Roteiro temporário inicialmente falhou por seletor com dois links e 503 criado pelo próprio mock; corrigido sem alteração do produto. Rodadas finais local/pública sem erros de aplicação/console/overflow/overlays/Trends. Leitura pública terminou 12:50:14.660Z. HTTP direto usou certifi já instalado após erro de CA local do Python, mantendo TLS validado. Browser plugin indisponível; Playwright do repositório utilizado. WebKit/Safari/carga/revisão humana não repetidos nesta edição. Sete JSON históricos retêm hashes e mtimes. Recibos remotos e limite Ready em [[release-status]].

## TSE em 16 dezembro

No head 6c705b51c1a742dfc028a1dc7a6e8280281a28ee: test:history-import 11; check lint/tipos/101 unidades/history/build/HTTP; e2e 37 Chromium, todos aprovados. Sem alteração de código, testes ou gates. UI local e pública: EN/PT/ES a 390/1280 px, 36 seleções por ambiente, totais lidos do canônico, sem overflow/erros de console; espanhol também sem JavaScript. Capturas mobile/desktop inspecionadas. CI PR95 e main passaram ambos jobs; links e SHA em [[release-status]].

A checagem HTTP temporária primeiro assumiu lang como primeiro atributo de html e falhou; a página correta tinha data-dpl-id antes de lang. O verificador foi ajustado para localizar o atributo independentemente da ordem e a checagem completa passou. Não houve mudança no produto ou enfraquecimento do critério. WebKit, Safari nativo, aparelho físico e carga não repetidos nesta revisão de dados. Logs/recibos em /tmp/gld-tse-20261216-0125-*. Servidor local próprio 3102 encerrado.

## Validação do artigo Oscar, 16 dezembro

PR96: passaram npm run check (lint, tipos, 101 unidades, history/build/HTTP), 11 importações e 37 Chromium. Seis jornadas locais e seis públicas PT/EN/ES a 390/1280 px conferiram oito parágrafos, quatro fontes, metadados, índices/âncoras, idioma, filtro Cinema, teclado e navegação/Back. Espanhol sem JavaScript aprovado nos dois ambientes. Capturas locais de abertura/corpo/nota e públicas mobile/desktop foram inspecionadas sem corte ou overflow. Jornadas completas sem erros de aplicação, avisos de console ou requisições Trends; nenhuma fixture necessária nessas leituras.
O harness temporário inicial verificou URL antes da transição; espera explícita resolveu, sem alteração no produto. Ao abrir o navegador local houve 404 de favicon fora das jornadas; nenhuma falha de página editorial. Playwright CLI usado para inspeção e suíte do repositório para regressão. WebKit/Safari nativo, carga e revisão editorial humana não repetidos.
Sete JSON históricos e relatório TSE mantêm bytes/mtimes; nenhum refresh TSE nesta tarefa. Um ops:check separado às 02:21:18 UTC: nove feeds representativos ready em sete requisições, não cobertura integral ou monitoramento contínuo. CI/SHA/Ready em [[release-status]].

## Validação do guia de futsal, 16 dezembro

Node 24.22.1/Python 3.12.4. Passaram npm run check (lint, tipos, 101 unidades, history/build e HTTP smoke), 11 testes de importação e 37 Chromium. O primeiro typecheck detectou a entrada ausente de Futsal no mapa de ícones; corrigida antes da execução completa aprovada. Nenhuma dependência ou contrato de provider mudou.
Seis jornadas locais e seis públicas PT/EN/ES em 390/1280 px conferiram oito parágrafos, quatro fontes, metadados, índice/âncoras, idioma, filtro Futsal, teclado e retorno. Espanhol também sem JavaScript. Abertura/corpo/nota editorial inspecionados visualmente; sem overflow, erros de aplicação ou chamadas a Trends. O gate auxiliar de console público retornou exit1 por um único favicon.ico 404, identificado pelo log de console; o mesmo recurso já falhou na abertura local. As seis jornadas funcionais terminaram antes dessa asserção. Sem alteração do gate ou novo teste para ocultar a ressalva.
Uma execução de npm run ops:check terminou exit0 em 2026-12-16T08:22:49.397Z: sete leituras limitadas, nove feeds representativos Ready. É uma observação pontual dos seletores, não prova de cobertura integral ou saúde contínua.
Sete JSON históricos e relatório TSE preservaram bytes/mtime. Nenhuma aquisição TSE nesta rodada. Datas/fusos comparados em Python e Node. WebKit/Safari físico, carga e revisão editorial humana não executados; testes sintéticos não provam saúde contínua de providers. Recibos remotos em [[release-status]].

## Validação do guia IPL, 16 dezembro

Node 24.22.1/Python 3.12.4. Passaram npm run check (lint, tipos, 101 unidades, history/build, HTTP smoke), 11 importações e 37 Chromium. Seis jornadas locais e seis públicas PT/EN/ES em 390/1280 px conferiram oito parágrafos, quatro fontes, metadados, âncoras, idiomas, filtro Cricket, teclado e retorno. Espanhol também sem JavaScript. Quatro capturas locais e quatro públicas inspecionadas sem clipping/overflow; sem erro de aplicação ou chamada a Trends.
A abertura local registrou o favicon.ico 404 já conhecido; jornadas locais sem warnings. Na inspeção pública houve 3 aviso(s) do mesmo recurso. A primeira inspeção pública completou as seis jornadas, mas seu gate de console falhou: a aba herdou três prefetches localhost após o servidor local ter sido encerrado, além do favicon. O recibo da falha foi preservado. Repetida a mesma inspeção, sem alterar asserções, em nova sessão about:blank exclusivamente pública; passou. O recibo auxiliar separa explicitamente apenas o favicon 404, rejeitando qualquer outro erro/aviso; testes do repositório e CSP não mudaram. A asserção HTTP foi adaptada para a query desta pauta antes de rodar, sem reexecução para mascarar falha.
Uma execução de ops:check exit0 em 2026-12-16T14:23:16.309Z retornou sete probes e nove feeds representativos Ready; recibo /tmp/gld-editorial-20261216-1408-ops.log. Não comprova saúde contínua ou cobertura integral. Sete históricos JSON e relatório TSE conservaram bytes/mtime; não houve captura TSE nesta rodada. WebKit/Safari nativo, carga e revisão editorial humana não executados. Recibos de CI/Production em [[release-status]].

## Validação do Mundial de Dardos, 16 dezembro

Node 24.22.1/Python 3.12.4. Passaram npm run check (lint, tipos, 101 unidades, history/build, HTTP smoke), 11 importações e 37 Chromium. Seis jornadas locais e seis públicas PT/EN/ES em 390/1280 px conferiram oito parágrafos, três fontes, metadados, âncoras, idiomas, filtro Darts, teclado e retorno. Espanhol também sem JavaScript. Quatro capturas locais e quatro públicas inspecionadas sem clipping/overflow. Nenhum erro de aplicação ou chamada a Trends; jornadas locais sem avisos. A captura pública registrou 1 aviso(s) do favicon.ico 404 conhecido, separado de qualquer outro erro/aviso. A sessão CLI pública foi aberta nova em about:blank, após encerrar a local, evitando prefetches herdados. Gates do projeto e CSP mantidos.
Uma execução de ops:check exit0 retornou sete probes e nove feeds representativos Ready; não comprova saúde contínua nem cobertura integral. Sete JSON históricos e relatório TSE conservaram bytes/mtime, sem captura TSE editorial. WebKit/Safari nativo, carga e revisão humana não executados. CI/Production em [[release-status]].

## Validação On-matsuri, 17 dezembro

Node 24.22.1/Python 3.12.4. Passaram check (lint, tipos, 101 unidades, history/build, HTTP smoke), 11 importações e 37 Chromium. Seis jornadas locais e seis públicas PT/EN/ES a 390/1280 px conferiram oito parágrafos, quatro fontes, metadados, âncoras, idiomas, filtro Culture/Cultura, teclado e retorno. Espanhol sem JavaScript. Quatro capturas locais e quatro públicas inspecionadas sem clipping/overflow. Nenhum erro de aplicação ou chamada a Trends. Jornadas locais sem avisos; públicas registraram 1 aviso(s) do favicon.ico 404 conhecido, separados de outros avisos/erros. CSP e gates do projeto preservados.
Uma execução ops:check: 7 probes e 9 feeds; estados observados: {'ready': 9}. Observação pontual, não prova de saúde contínua ou cobertura integral. Sete JSON históricos e relatório TSE conservaram bytes/mtime; nenhuma aquisição TSE editorial. Servidor e navegador CLI próprios encerrados. WebKit/Safari nativo, carga e revisão humana não executados. CI/Production em [[release-status]].

## Validação Doomsday, 17 dezembro

Node 24.22.1/Python 3.12.4. Passaram check (lint, tipos, 101 unidades, history/build, HTTP smoke), 11 importações e 37 Chromium. Seis jornadas locais e seis públicas PT/EN/ES a 390/1280 px conferiram oito parágrafos, quatro fontes, metadados, âncoras, idiomas, filtro Cinema, teclado e retorno. Espanhol sem JavaScript. Quatro capturas locais e quatro públicas inspecionadas sem clipping/overflow. Nenhum erro de aplicação ou chamada a Trends. Jornadas locais sem avisos; públicas registraram 1 aviso(s) do favicon.ico 404 conhecido, separados de outros avisos/erros. CSP e gates preservados.
Uma execução ops:check: 7 probes e 9 feeds; estados observados: {'ready': 9}. Observação pontual, não prova de saúde contínua ou cobertura integral. Sete JSON históricos e relatório TSE conservaram bytes/mtime; nenhuma aquisição TSE editorial. Servidor e navegadores CLI próprios encerrados. WebKit/Safari nativo, carga e revisão humana não executados. CI/Production em [[release-status]].

## Validação Libertadores, 17 dezembro

Node 24.22.1/Python 3.12.4. Passaram check (lint, tipos, 101 unidades, history/build, HTTP smoke), 11 importações e 37 Chromium. Primeiro E2E: 36 passaram, contagem fixa Football esperava 11 e recebeu 12; alterada somente a expectativa legítima, rerun completo passou.
Seis jornadas locais e seis públicas PT/EN/ES a 390/1280 px conferiram oito parágrafos, três fontes, metadados, âncoras, idiomas, filtro Futebol, teclado e retorno. Espanhol sem JavaScript. Quatro capturas locais e quatro públicas inspecionadas sem clipping/overflow. Nenhum erro de aplicação ou chamada a Trends. Local teve um favicon.ico 404 conhecido; público teve 1 aviso(s) desse recurso, separado de outros erros. CSP/gates preservados.
Uma execução ops:check: 7 probes e 9 feeds; estados observados: {'ready': 9}. Observação pontual, não prova de saúde contínua. Sete JSON históricos e relatório TSE conservaram bytes/mtime; nenhuma aquisição TSE editorial. Servidor e navegadores CLI próprios encerrados. WebKit/Safari nativo, carga e revisão humana não executados. CI/Production em [[release-status]].

## Validação Steam, 17 dezembro

Node 24.22.1/Python 3.12.4. Passaram check (lint, tipos, 101 unidades, history/build, HTTP smoke), 11 importações e 37 Chromium. Suites completas aprovadas na primeira execução; nenhum teste alterado.
Seis jornadas locais e seis públicas PT/EN/ES a 390/1280 px conferiram seis parágrafos, quatro fontes, metadados, âncoras, idiomas, filtro Gaming, teclado e retorno. Espanhol sem JavaScript. Quatro capturas locais e quatro públicas inspecionadas sem clipping/overflow. Nenhum erro de aplicação ou chamada a Trends. Jornadas locais completas sem warnings; público teve 0 aviso(s) conhecido(s) de favicon 404, separado de outros erros. CSP/gates preservados.
Uma execução ops:check: 7 probes e 9 feeds; estados observados: {'ready': 9}. Observação pontual, não prova de saúde contínua. A sonda HTTP inicial com urllib encontrou CA local ausente; a conferência passou com curl do sistema e TLS verificado, sem ignorar certificados. Sete JSON históricos e relatório TSE conservaram bytes/mtime; nenhuma aquisição TSE editorial. Servidor e navegador CLI próprios encerrados. O wrapper de fechamento ficou pendente; foi interrompido e somente o daemon steam2017 e seu navegador temporário, identificados por PID/comando, receberam SIGTERM e tiveram a saída confirmada. WebKit/Safari nativo, carga e revisão humana não executados. CI/Production em [[release-status]].

## Validação Carabao Cup, 18 dezembro

Node24.22.1/Python3.12.4. Passaram check (lint, tipos, 101 unidades, history/build e HTTP smoke), 11 importações e 37 Chromium. Assertiva existente do filtro Football ajustada de 12 para 13 artigos, sem afrouxar comportamento.
Seis jornadas locais e seis públicas PT/EN/ES em 390/1280 px verificaram cinco parágrafos, quatro fontes, metadados, âncoras, idiomas, filtro Football, teclado e índice/Back. Espanhol sem JavaScript. Quatro capturas locais e quatro públicas inspecionadas sem clipping/overflow. Nenhum erro de aplicação ou chamada Trends; avisos públicos durante as seis jornadas: 0; navegação inicial separada mostrou o favicon.ico404 conhecido. Uma execução ops:check às 2026-12-18T02:27:40.246Z: 7 probes/9 feeds: {'ready': 9}, observação pontual.
Sete JSON históricos e o relatório bloqueado TSE PE conservaram bytes/mtime. Nenhuma aquisição TSE editorial. Servidor e navegador CLI próprios encerrados. WebKit/Safari nativo, carga e revisão humana não repetidos. CI/Ready em [[release-status]].

## Validacao BBL, 18 dezembro

Node24.22.1/Python3.12.4. Passaram check (lint, tipos, 101 unidades, history/build e HTTP smoke), 11 importacoes e 37 Chromium; nenhum teste enfraquecido ou assertiva alterada.
Seis jornadas locais e seis publicas PT/EN/ES em 390/1280 px conferiram quatro paragrafos, tres fontes, metadados, ancoras, idiomas, filtro Cricket, teclado e indice/Back. Espanhol sem JavaScript; quatro capturas locais e quatro publicas inspecionadas sem clipping/overflow. Jornadas sem erros de aplicacao, avisos de console ou chamadas Trends. Sete JSON historicos e relatorio TSE PE mantiveram bytes/mtime; servidor e navegador CLI proprios encerrados. WebKit/Safari nativo, carga e revisao humana nao repetidos.
Uma execucao ops:check em 2026-12-18T11:46:55.255Z, exit1, sete probes/nove feeds: cinco ready e quatro stale. Conforme docs/OPERATIONS.md, uma unica rechecagem dos quatro seletores expirados, sem bypass ou loop, em 2026-12-18T11:47:50.480Z: football e chess recuperaram ready; weather Lisbon continuou stale e brasileirao retornou error. Sem nova tentativa antes do backoff nem mudanca no produto. Metadados e proximo passo nos conceitos [[met-forecast]] e [[brasileirao-nba-feeds]]. Esses resultados nao invalidam as paginas editoriais verificadas nem provam saude geral do site.

## Validacao Fuji, 18 dezembro

Node 24.22.1/Python 3.12.4. Passaram 11 importacoes, check (lint, tipos, 101 unidades, history/build e HTTP smoke) e 37 Chromium. Seis jornadas locais e seis publicas PT/EN/ES em 390/1280 px conferiram seis paragrafos/quatro fontes, metadados, ancoras, idioma, filtro Running, teclado e indice/Back. Espanhol sem JavaScript; quatro capturas locais e quatro publicas inspecionadas sem clipping/overflow. Sem erros de aplicacao/console ou chamadas Trends. Sete JSON historicos e relatorio TSE mantiveram bytes/mtime. Servidor e navegador CLI proprios encerrados; capturas preservadas fora do checkout. WebKit/Safari nativo, carga e revisao humana nao repetidos.
Uma execucao ops:check em 2026-12-18T14:31:40.135Z, exit 2: sete seletores/nove feeds, oito ready e USD FX error. Sem rechecagem antecipada: nextRefreshAt 2026-12-18T15:31:08.814Z. Causa nao estabelecida e sem consulta upstream/cache bypass. [[football-fx-pilot]] contem metadados e proximo passo. Lisboa e Brasileirao voltaram a ready nesta amostra, conforme [[met-forecast]] e [[brasileirao-nba-feeds]]; nao e garantia de continuidade. A saude dos feeds e separada das paginas editoriais aprovadas.

## Conexoes
- [[2026-12-18-fuji-editorial-release]] - Guia Fuji publicado; verificacao e pendencia USD registradas.

- [[2026-12-18-bbl-editorial-release]] - Guia BBL publicado e sondagem de dados registrada.

- [[2026-12-18-carabao-editorial-release]] - Carabao Cup: confrontos, semanas e publicação verificada.

- [[2026-12-17-steam-editorial-release]] - Steam: formatos de acesso gratuito, publicação e validação.

- [[2026-12-17-libertadores-editorial-release]] - Libertadores E/C/G: publicação e validação.

- [[2026-12-17-doomsday-editorial-release]] - Doomsday: cinema e especial, publicação verificada.

- [[2026-12-17-onmatsuri-editorial-release]] - On-matsuri: avisos datados e publicação verificada.

- [[2026-12-16-world-darts-editorial-release]] - Guia de sets e desempate do Mundial de Dardos publicado.

- [[2026-12-16-ipl-auction-editorial-release]] - Guia do leilão IPL publicado e verificado.

- [[2026-12-16-futsal-editorial-release]] - Guia de relógio e tempos do futsal publicado e validado.

- [[2026-12-16-oscars-editorial-release]] - Guia Oscar publicado e validado.

- [[2026-12-16-tse-revision-release]] - Validação local, remota e limite da inspeção de navegador.
- [[2026-11-23-focus-editorial]] - Focus: PR94 integrada, público validado e Ready confirmado em 16 dezembro.

- [[2026-11-19-rsm-editorial-release]] - RSM Classic: par, total acumulado e empates no corte publicados e verificados.

- [[2026-11-19-davis-editorial-release]] - Copa Davis: confrontos, duplas e horários publicados e verificados.

- [[2026-11-19-thanksgiving-editorial-release]] - Thanksgiving: horários de bolsas e câmbio publicados e verificados.

- [[2026-11-19-voyager-editorial-release]] - Guia Voyager publicado com fontes, testes e limites.

- [[2026-11-18-snooker-editorial-release]] - Guia de snooker publicado com evidências e limites.

- [[2026-11-18-gta-vi-editorial-release]] - Validação do guia GTA VI.
- [[2026-11-18-darts-editorial-release]] - Guia de dardos publicado com evidências e limites.
- [[2026-11-17-las-vegas-security-release]] - Guia Las Vegas e patch Next publicados com CI e Production verificados.
- [[2026-10-30-mexico-gp-editorial-release]] - Guia Mexico GP e recibos desta rodada.
- [[2026-10-30-native-safari-fix]] - Safari nativo, correcao e recibos finais.
- [[2026-10-15-init]] - Inicializacao autorizada e nova verificacao local sem publicar.
- [[development-dependencies]] - Auditoria de dependencias e restricao de compatibilidade do lint.
- [[index]] - Mapa de conhecimento e entrada do projeto.
- [[trap-browser-production]] - Origin do HMR e restricoes antigas nao devem alterar CSP de producao.
- [[verify-release]] - Procedimento local e remoto para validar a revisao exata.
- [[2026-10-15-mobile-category-lab]] - Contexto e evidencia da revisao local.
- [[category-research]] - Contexto e evidencia da revisao local.
- [[current]] - Contexto e evidencia da revisao local.
- [[release-status]] - Estado relacionado e evidencia de verificacao.
- [[football-fx-pilot]] - Contexto e evidencia do piloto real.
- [[2026-10-15-football-fx-pilot]] - Contexto e evidencia do piloto real.
- [[2026-10-15-portal-release]] - Handoff da publicacao do portal.
- [[trends-tv-discovery]] - Escopo e limites da nova descoberta.
- [[2026-10-15-discovery-release]] - Handoff desta publicacao.
- [[sports-election-feeds]] - Fontes de esportes e resultados eleitorais.
- [[2026-10-16-sports-election-release]] - Handoff da expansao publicada.
- [[editorial-publishing]] - Protocolo editorial e recorrencia.
- [[2026-10-16-editorial-release]] - Handoff editorial.
- [[historical-editions]] - Persistencia historica, contratos e evidencia de retomada.
- [[2026-10-16-history-release]] - Handoff do historico publicado.
- [[brazil-election-comparison]] - Comparacao oficial 2026/2022 e divergencias da fonte.
- [[2026-10-16-brazil-comparison-release]] - Handoff da comparacao publicada.
- [[refresh-tse-elections]] - Atualizacao TSE autorizada e verificavel.
- [[2026-10-16-tse-refresh-release]] - Handoff, procedimento e evidencia da atualizacao TSE.
- [[2026-10-16-tour-editorial-release]] - Evidencia e handoff da primeira rodada editorial.
- [[consolidation-audit]] - Auditoria atual, evidencia e limites de consolidacao.
- [[2026-10-16-consolidation-release]] - Handoff da consolidacao publicada.
- [[sports-fx-depth]] - Contrato aprofundado de esportes/FX.
- [[2026-10-16-sports-fx-depth-release]] - Handoff da entrega.
- [[2026-10-19-tse-ro-release]] - Handoff da liberacao de Rondonia.
- [[2026-10-19-asian-para-editorial-release]] - Handoff da edicao editorial dos Jogos Para-Asiaticos.
- [[2026-10-19-mexico-weather-release]] - Handoff verificado.
- [[met-forecast]] - Contrato da previsao.
- [[2026-10-19-usgs-refresh-release]] - Handoff verificado.
- [[provider-cache]] - Politica testada.
- [[2026-10-19-mobile-load-launch]] - Handoff mobile/carga.
- [[2026-10-19-mobile-load-and-domain-research]] - Escopo autorizado.
- [[launch-readiness]] - Limites antes da promocao.
- [[2026-10-19-getafe-editorial-release]] - Verificacao editorial.
- [[2026-10-19-usd-fx-refresh-release]] - QA do refresh USD.
- [[2026-10-19-wnba-editorial-release]] - QA da sexta leitura.
- [[2026-10-20-spain-clock-editorial-release]] - Evidencia e pendencia da edicao de 20 outubro.
- [[2026-10-20-cricket-editorial-release]] - Handoff da oitava leitura e verificacao completa.

- [[brasileirao-nba-feeds]] - Contratos testados.

- [[2026-10-20-brasileirao-release]] - Handoff.
- [[2026-10-20-league-pass-editorial-release]] - Handoff da nona leitura e limite de verificacao.
- [[2026-10-21-orionids-editorial-release]] - Handoff da decima leitura e verificacao.
- [[2026-10-21-uk-cpi-editorial-release]] - Handoff da decima primeira leitura e recibos.
- [[2026-10-21-wawrinka-editorial-release]] - Handoff da decima segunda leitura.
- [[2026-10-21-champions-editorial-release]] - Handoff da decima terceira leitura.
- [[2026-10-25-us-gp-grid-editorial-release]] - Reincidencia FX na PR42.
- [[2026-10-30-mobile-load-validation]] - Rechecagem WebKit/carga e limites concretos.
