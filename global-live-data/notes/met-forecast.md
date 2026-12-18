---
tipo: "conceito"
projeto: "global-live-data"
resumo: "Previsao MET condicionada a identificacao publica autorizada."
tags: ["global-live-data", "conceito"]
atualizado: "2026-12-18"
---

# Previsao MET Norway

Confirmado: endpoint Locationforecast compact, coordenadas da cidade curada com ate quatro casas decimais, consultas somente no servidor. Sem MET_USER_AGENT valido deve haver zero chamadas upstream.

Representa previsao de modelo, nao observacao ou alerta. Unidades: Celsius, m/s no contrato, umidade percentual e mm. Totais de 6/12h ficam separados da chuva da proxima hora. Tempos posteriores podem ter intervalos maiores.

Codigo honra Expires, Last-Modified/If-Modified-Since, Retry-After, timeout e limites de resposta. A politica de licenca/atribuicao e limite agregado do fornecedor esta registrada em docs/DATA-SOURCES.md; revalidar termos antes do lancamento.

Confirmado por historico direto do proprietario: contato autorizado em 2026-10-15. Valor somente em .env.local. Presenca verificada sem revelar valor. Sondagem local anterior foi ready; naquela data, a fonte ainda nao havia sido validada em hospedagem.

## Cidade do Mexico publicada em 19/10/2026

A previa local inicial 3ad3bf7 foi autorizada para publicacao por [[2026-10-19-publish-mexico-weather]]; PR16/main e Production verificadas em [[release-status]]. Contrato atual em docs/WEATHER-MEXICO.md; o antigo WEATHER-MEXICO-PREVIEW.md pertence apenas ao commit historico. Publico /[lang]/weather/mexico-city EN/PT/ES; canonical/hreflang/sitemap e links portal/natureza. A rota lab continua exigindo opt-in local, rejeita Vercel e redireciona para a pagina publica apenas localmente.

Sete datas no fuso America/Mexico_City, com pontos recebidos e tabela de temperatura/chuva/vento/umidade. Faixa de temperatura representa pontos exibidos, nao extremos diarios. Chuva 1/6/12h permanece no intervalo recebido, sem somar sobreposicoes ou inventar probabilidades. Zero distinto de ausencia. Relogio local envelhece estado e descarta dados apos 24h de idade de fonte.

Request-time SSR via connection/getWeatherSnapshot compartilha o servico MET/cache existente, sem consulta USGS na pagina. Selecao de dia local; refresh manual reexecuta renderizacao pelo mesmo servico. Links de entrada/idioma com prefetch desativado. Nenhuma nova cidade/chave de cache geograficamente distinta, auto-polling ou coleta persistente; nao equivale a rate limiter global ou economia medida. Avaliar bursts/instancias antes de ampliar/promover.

Observacao publicada: fonte 2026-10-19T13:20:47.000Z, consulta 13:34:00.000Z e validade 13:58:39.000Z, estado ready, sete datas 19-25/10. Refresh manteve dia selecionado e timestamps; linguas preservaram cidade. Observacao local anterior stale apos validade foi explicitamente marcada, nao escondida. Checks/provas em [[validation-workflow]] e [[release-status]], sem promessa de disponibilidade continua.

Revisao primaria anterior confirmou modelo/intervalos e termos/atribuicao existentes. Docs MET divergem nove dias no endpoint e dez no modelo; exibir apenas pontos recebidos evita garantia falsa. Monclova permanece candidata; unica cidade mexicana registrada e Ciudad de Mexico. FIRMS exige revisao propria, nenhuma chave/coleta implementada. Demanda do relatorio nao foi medida novamente.

## Sondagem de Lisboa, 18 dezembro 11:47 UTC

Durante a verificacao da PR105, /api/data?city=lisbon reportou weather stale em 11:46:55Z e na unica rechecagem em 2026-12-18T11:47:50.480Z. CheckedAt permaneceu 11:01:59Z, fonte 09:17:22Z e expiresAt 11:33:33Z. Recuperacao nao observada; causa nao estabelecida. Preservar estado explicito, identidade do operador e caches. Proxima investigacao: mesmo seletor, metadados de transporte/cache e aviso publico, respeitando prazo do provedor; nao atualizar cidades em massa. [[validation-workflow]].

## Recuperacao pontual de Lisboa observada em 18 dezembro 14:31 UTC

Na unica sondagem da PR106, 2026-12-18T14:31:40.135Z, weather Lisboa retornou ready: checkedAt 2026-12-18T14:31:01.000Z, fonte 2026-12-18T13:16:51.000Z, expiresAt 2026-12-18T15:01:52.000Z. A observacao anterior 11:47 UTC era stale. Nao houve reparo ou nova identidade/configuracao; causa e disponibilidade continua nao demonstradas. [[validation-workflow]].

## Conexoes
- [[2026-12-18-fuji-editorial-release]] - Guia Fuji publicado; verificacao e pendencia USD registradas.

- [[2026-12-18-bbl-editorial-release]] - Guia BBL publicado e sondagem de dados registrada.

- [[environment]] - Configuracao por nomes e comandos verificados, sem valores privados.
- [[index]] - Mapa de conhecimento e entrada do projeto.
- [[nature-portal]] - Produto implementado, idiomas e limites de informacao.
- [[provider-cache]] - Cache do framework, cache por processo e timestamps diferentes.
- [[public-contact]] - Contato publico separado do identificador MET e lacunas de privacidade.
- [[repo-data-sources-original]] - Copia da fonte docs/DATA-SOURCES.md.
- [[api-data-adequacy]] - Auditoria transversal de adequacao dos dados.
- [[2026-10-19-mexico-weather-first]] - Escopo local selecionado pelo proprietario.
- [[2026-10-19-mexico-weather-preview]] - Handoff da previa mexicana.
- [[current]] - Estado atual.
- [[2026-10-19-publish-mexico-weather]] - Autorizacao publica.
- [[2026-10-19-mexico-weather-release]] - Handoff da entrega.
- [[release-status]] - Recibos de publicacao.
- [[validation-workflow]] - Gates e verificacao.
