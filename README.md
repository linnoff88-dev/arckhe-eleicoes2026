# INEMA EleiÃ§Ãµes 2026 â€” apuraÃ§Ã£o ao vivo

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![ApuraÃ§Ã£o ao vivo](guia/assets/banner.jpg)](https://inematds.github.io/eleicoes2026/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O INEMA EleiÃ§Ãµes 2026 Ã© um painel aberto para acompanhar a apuraÃ§Ã£o do 2Âº turno para Presidente com os dados oficiais do TSE (Tribunal Superior Eleitoral). Serve para quem quer ver o resultado do Brasil e de cada estado num mapa, sem nÃºmeros inventados. Um coletor busca os arquivos pÃºblicos do TSE a cada 15 segundos, confere as contas e publica arquivos prontos; o site sÃ³ lÃª esses arquivos. Para acompanhar, basta abrir eleicoes.inema.club; para rodar o seu, vocÃª sÃ³ precisa de Python 3.

- **Painel no ar:** https://eleicoes.inema.club Â· simulaÃ§Ã£o acelerada: botÃ£o **SimulaÃ§Ã£o** no menu (ou `?sim=1`)
- **ðŸ“– Guia de uso** (landing + passo a passo): **https://inematds.github.io/eleicoes2026/guia/**

Painel independente, sem vÃ­nculo com o TSE.

Duas partes separadas, ligadas sÃ³ pelos arquivos JSON do contrato:

| Parte | Pasta | Faz |
|---|---|---|
| 1. Dados | `coleta/` | lÃª o TSE, guarda o bruto, confere, consolida e publica JSON versionado |
| Contrato | `contrato/README.md` | formato dos JSON (schema 1), regras de cada nÃºmero, bloqueios |
| 2. ApresentaÃ§Ã£o | `site/` | `index.html` (Central, padrÃ£o) e `classica.html`; nunca acessa o TSE |
| 3. MunicÃ­pios (Ã  parte) | `municipios/` | coletor, mapa e site prÃ³prios, cidade por cidade; nÃ£o toca no painel â€” ver `municipios/README.md` |

AnÃ¡lise inicial e decisÃµes: `ANALISE.md`. Falhas corrigidas: `FALHAS.md`.

## ðŸ—ï¸ Como foi construÃ­do (e por que aguenta milhÃµes)

Um Ãºnico coletor lÃª o TSE e grava arquivos versionados; os arquivos ficam na borda do Cloudflare; o navegador
sÃ³ lÃª esses arquivos. Nenhum servidor nosso fica no caminho de quem visita, entÃ£o o nÃºmero de pessoas nÃ£o muda a
carga do TSE nem da nossa mÃ¡quina. Do primeiro commit ao painel ao vivo foram cerca de 37 horas. Escala, custos,
a VPS de reserva, a troca em um comando e as tÃ©cnicas usadas:

- **PÃ¡gina:** https://inematds.github.io/eleicoes2026/guia/arquitetura/
- **Documento completo:** [`ARQUITETURA.md`](ARQUITETURA.md)

## O processo, do inÃ­cio ao fim

ðŸ§  sessÃ£o com o Nei Â· âš™ï¸ script/serviÃ§o Â· ðŸ¤– `claude -p`

> **Desde 26/10/2026 a operaÃ§Ã£o roda sÃ³ na VPS4** (`root@62.238.25.84`, `/opt/eleicoes2026`, serviÃ§os de sistema
> como root). A mÃ¡quina principal foi desativada (serviÃ§os `eleicoes-*` parados e desabilitados; arquivos mantidos
> como cÃ³pia). Na VPS: `eleicoes-analise.timer` (a cada 30 min), `eleicoes-chat-baixar.timer` (de hora em hora),
> `eleicoes-publicar` e `eleicoes-municipios-publicar` (publicam no Cloudflare quando os dados mudam, com o login do
> wrangler copiado para `/root/.config/.wrangler` e `CLOUDFLARE_ACCOUNT_ID` em `/etc/eleicoes2026/cloudflare.env`).
> Coletores, projeÃ§Ã£o e exterior ficam desligados (apuraÃ§Ã£o encerrada). Instalar/reinstalar:
> `ssh root@62.238.25.84 'cd /opt/eleicoes2026 && git pull && bash ferramentas/vps/operacao.sh --executar'`.
> Mudou o Worker? `ssh root@62.238.25.84 'cd /opt/eleicoes2026/ferramentas/cloudflare && npx wrangler@4 deploy'`.
> Os passos abaixo descrevem como foi a noite da apuraÃ§Ã£o (comandos `systemctl --user` eram da mÃ¡quina principal).

1. âš™ï¸ **Coletor ligado** (serviÃ§o permanente, volta sozinho):
   `systemctl --user status eleicoes-coletor` â€” a cada 15 s pede ao TSE o Ã­ndice
   `oficial/ele2026/6258/dados/br/br-e006258-ab.json` (com ETag; sem novidade = 304).
   Antes da abertura (TSE sÃ³ divulga Ã s 17h de BrasÃ­lia, inclusive o exterior) os coletores nÃ£o consultam o TSE:
   `eleicoes-coletor` e `eleicoes-municipios` tÃªm o drop-in `espera-17h.conf` (`ferramentas/espera_ate.sh`,
   cÃ³pia em `ferramentas/systemd/`), que segura a partida atÃ© 25/10 17:00 â€” vale tambÃ©m se o servidor reiniciar.
   Ã€s 16:00 o timer permanente `eleicoes-desliga-sim.timer` (Persistent: roda no boot se a mÃ¡quina estava
   desligada) desliga as simulaÃ§Ãµes (paÃ­s e municÃ­pios), pÃµe o site local em modo oficial e congela o `/simulacao/`.
   ReinÃ­cio do servidor: todos os serviÃ§os `eleicoes-*` sÃ£o `enabled` e o usuÃ¡rio tem linger, entÃ£o voltam sozinhos.
2. âš™ï¸ **Detecta mudanÃ§a**: compara data/hora/seÃ§Ãµes de cada abrangÃªncia (BR, 27 UFs, exterior)
   com o Ãºltimo publicado e baixa sÃ³ o `-u.json` de quem mudou.
3. âš™ï¸ **Guarda o bruto** em `saida/oficial/bruto/<abr>/` + log em `saida/oficial/coleta.jsonl`.
4. âš™ï¸ **Confere** (contrato): somas fecham, seÃ§Ãµes/votos nunca diminuem, hora nÃ£o volta,
   eleiÃ§Ã£o/turno certos. Falhou â†’ **nÃ£o publica** aquela abrangÃªncia e mantÃ©m a Ãºltima vÃ¡lida.
   Brasil â‰  soma das UFs durante a apuraÃ§Ã£o = sÃ³ aviso (o TSE nÃ£o solta tudo junto).
5. âš™ï¸ **Publica** em `saida/oficial/data/`: `uf/<uf>/vNNNNNN.json` imutÃ¡veis â†’ histÃ³rico â†’
   `latest.json` por Ãºltimo. VersÃµes oficiais comeÃ§am em 100001 e nunca se repetem.
6. âš™ï¸ **Site** (`eleicoes-web`, porta 8470) lÃª `site/data/` a cada 15 s e baixa sÃ³ o que mudou.
7. ðŸ§  **Trocar simulaÃ§Ã£o â†” oficial**: `ferramentas/modo.sh oficial` (ou `sim`).
   Sem argumento mostra o modo atual. Quem estiver com a pÃ¡gina aberta recarrega.
8. ðŸ§  **Acompanhar na noite**: `cat saida/oficial/status.json` (Ãºltimo ok, erros, bloqueios,
   pendentes) e `journalctl --user -u eleicoes-coletor -f`.
9. ðŸ§  **Estado travado por bloqueio** (ex.: TSE corrigiu um nÃºmero para baixo): conferir no
   `coleta.jsonl` e, se o dado oficial estiver certo, `touch saida/oficial/aceitar/<abr>` (vale 1 vez).
10. âš™ï¸ **Publicar na internet** (eleicoes.inema.club, Cloudflare): serviÃ§o `eleicoes-publicar`
    (`ferramentas/publicar_cf.py --laco`) envia a cada mudanÃ§a â€” ver `ANALISE.md` Â§4â€“5.
11. âš™ï¸ **MunicÃ­pios (sistema Ã  parte)**: serviÃ§o `eleicoes-municipios` lÃª os 27 Ã­ndices por estado
    e baixa sÃ³ as cidades que mudaram; site local `eleicoes-municipios-web` (porta 8471).
    Acompanhar: `cat saida/municipios/status.json`. Detalhes: `municipios/README.md`.
12. âš™ï¸ **Publicar os municÃ­pios**: serviÃ§o `eleicoes-municipios-publicar`
    (`municipios/publicar_mun.py --laco 20`) envia a municipios.inema.club (Worker separado) a cada mudanÃ§a.
14. âš™ï¸ **Contador de acessos** (os dois sites): `contador.js` no Worker de cada um (Durable Object), sÃ³ em
    `/api/acessos`; a pÃ¡gina soma 1 por sessÃ£o do navegador e mostra na lateral (no celular, na linha do tÃ­tulo).
    Ler: `python3 -c "import urllib.request;print(urllib.request.urlopen('https://eleicoes.inema.club/api/acessos').read())"`.
13. ðŸ§  **LigaÃ§Ã£o com o painel**: item "MunicÃ­pios" no menu e botÃ£o "Ver os municÃ­pios de <estado>" no card
    do estado levam ao mesmo estado em municipios.inema.club (com `?sim=1` na simulaÃ§Ã£o).
15. âš™ï¸ **BotÃ£o Compartilhar** (`site/compartilhar.js`): abaixo da SimulaÃ§Ã£o no menu; no celular, na linha do
    tÃ­tulo. SÃ³ no navegador (menu de compartilhar do aparelho ou copia o link, sem `?sim=1`), sem servidor nem custo.
16. âš™ï¸ **Fonte e auditoria** (seÃ§Ã£o `#fonte` da Central): dado da tela com link para o arquivo do TSE, horÃ¡rios,
    versÃ£o e sha256 (`auditoria()` em `site/central.js`), mais como buscamos, o que conferimos e como conferir.
17. âš™ï¸ **ProjeÃ§Ã£o INEMA** (menu "ProjeÃ§Ã£o", `site/projecao.html`): serviÃ§o `eleicoes-projecao`
    (`projecao/projetar.py --laco 60`, sÃ³ lÃª arquivos locais) estima a transferÃªncia de votos 1Âºâ†’2Âº turno
    nas cidades jÃ¡ encerradas (paÃ­s â†’ regiÃ£o â†’ estado â†’ porte â†’ perfil) e projeta as que faltam; grava
    `saida/oficial/data/projecao.json`, que o publicador leva junto. Liga com â‰¥250 cidades encerradas, â‰¥15 por
    regiÃ£o, â‰¥3 em 20 estados e â‰¥1% do eleitorado; faixa = incerteza das taxas + desvio das cidades que faltam,
    com piso pelo pior erro dos testes. CalibraÃ§Ã£o: `python3 projecao/calibracao.py saida/backtest2022/bruto 14`
    (224 cenÃ¡rios, faixa conteve o final em 98,7%). Cada projeÃ§Ã£o publicada entra em `data/projecao-historico.json`
    (sÃ³ acrescenta; grÃ¡fico da noite) e, completa, em `saida/projecao-log.jsonl`. TambÃ©m calcula "o que falta para a virada".
    BotÃ£o "Ver por estado": projeÃ§Ã£o e faixa de cada estado (piso por % do eleitorado do estado encerrado,
    `PISO_UF` em `projetar.py`, medido em 6.048 casos: cobertura 95,5%); abaixo de 1% ou <3 cidades = "instÃ¡vel".
    Cada estado tem uma linha com a evoluÃ§Ã£o da sua projeÃ§Ã£o na noite (o histÃ³rico guarda `ufs` a cada cÃ¡lculo).
18. âš™ï¸ **Reserva operacional na VPS4** (mkt3, 62.238.25.84, `/opt/eleicoes2026`, instalada por
    `ferramentas/vps/instalar.sh`): coletores prÃ³prios (versÃµes a partir de 500001, esperam 17:00 -0300), projeÃ§Ã£o e
    nginx servindo os dois sites com os mesmos caches. JÃ¡ responde em **https://eleicoes2026.inema.club** e **https://municipios2026.inema.club** (DNS A com
    proxy no Cloudflare). Em pane daqui: apontar `eleicoes.inema.club` (e `municipios.inema.club`) para 62.238.25.84
    no Cloudflare â€” com um comando: `ferramentas/vps/trocar_dominios.sh vps --executar` (sem argumento mostra os comandos) (para os publicadores
    daqui, solta os domÃ­nios dos Workers e cria CNAME com proxy para eleicoes2026/municipios2026); volta com
    `... trocar_dominios.py volta --executar`; ver onde estÃ¡ com `... status`; sem `--executar` sÃ³ simula. Precisa
    desta mÃ¡quina (login do wrangler + token de DNS) ou de `CF_TOKEN` com Workers e DNS. Atualizar: `ferramentas/vps/instalar.sh vps` (sem argumento mostra os comandos), ou `ssh root@62.238.25.84 'cd /opt/eleicoes2026 && git pull && bash ferramentas/vps/instalar.sh --executar'`.
    Teste: `python3 projecao/backtest_2022.py saida/backtest2022/bruto` (dados abertos do TSE 2022 em
    `saida/backtest2022/bruto/{partido,detalhe}`). Sem pesquisa de opiniÃ£o; na simulaÃ§Ã£o, nÃ£o aparece.
19. âš™ï¸ **Exterior paÃ­s a paÃ­s** (menu Exterior, `site/exterior.html`): `exterior/coletor_ext.py` lÃª os boletins de urna
    que o TSE publica seÃ§Ã£o a seÃ§Ã£o no arquivo-urna (antes do total oficial das 17h), soma por paÃ­s e grava
    `saida/oficial/data/exterior.json`; timer `eleicoes-exterior.timer` a cada 30 min em 25/10 (exceÃ§Ã£o Ã  regra das
    17h autorizada pelo Nei). 1Âº turno ao lado: `python3 exterior/coletor_ext.py --primeiro-turno` (uma vez).
    Previsto x apurado usa a regra de transferÃªncia da ProjeÃ§Ã£o. Leitor do boletim (BER/ASN.1): `exterior/bu.py`.
20. âš™ï¸ **AnÃ¡lise do resultado** (menu AnÃ¡lise, `site/analise.html`): `analise/gerar.py` compara 1Âº e 2Âº turno
    cidade a cidade (FATO: variaÃ§Ã£o de votos, viradas, onde FlÃ¡vio perdeu votos, estado a estado) e usa as
    transferÃªncias da ProjeÃ§Ã£o (ESTIMATIVA: de onde vieram os votos, para onde foram os do 1Âº turno). SÃ³ lÃª
    arquivos locais; grava `saida/oficial/data/analise.json`; timer `eleicoes-analise.timer` a cada 5 min (aqui e na VPS4).
    Senador/governador por cidade: `python3 analise/coleta_estaduais.py` (uma vez; eleiÃ§Ãµes 6259 e 6260 do TSE â†’ `saida/estaduais/`).
    O mesmo timer roda tambÃ©m `analise/raiox.py` (menu Raio-X: de onde veio a diferenÃ§a, concentraÃ§Ã£o, cenÃ¡rio
    aritmÃ©tico, comparecimento), `analise/conferencia.py` (menu ConferÃªncia: somas Brasil/UF/cidades, sha256 dos
    brutos, exterior por boletim de urna, auditoria da ProjeÃ§Ã£o) e `analise/derrota.py` (menu Por que perdeu:
    aliados x presidente, voto dividido, a conta da virada, hipÃ³teses rotuladas) e `analise/virada.py` (menu A virada:
    placar 1Âº x 2Âº turno do Brasil com o 1Âº turno oficial final de `saida/teste1t/data`, a identidade contÃ¡bil e por que
    a "coincidÃªncia" nÃ£o prova transferÃªncia, como votou cada estado, ganho por regiÃ£o, lupa por estado, cidades e
    checagem dos grÃ¡ficos que circularam). Cada um grava o seu JSON em `saida/oficial/data/`; o publicador leva os cinco
    (mudou a lista `ANALISES`? reiniciar `eleicoes-publicar.service`).
21. âš™ï¸ **Fim da apuraÃ§Ã£o**: `ferramentas/fim_apuracao.py` (timer `eleicoes-fim-apuracao.timer`, de hora em hora) sÃ³ lÃª
    arquivos locais; quando o Brasil vira "totalizaÃ§Ã£o final" para `eleicoes-coletor`, quando todas as cidades fecham
    para `eleicoes-municipios` (aqui e na VPS4, por ssh), refaz a anÃ¡lise antes e se desliga no fim. Registro em
    `saida/fim-apuracao.jsonl`. O site continua no ar com o Ãºltimo resultado.
22. âš™ï¸ðŸ¤– **Chat "Tire suas dÃºvidas"** (painel grande Ã  direita em todas as pÃ¡ginas, `site/chat.js` + `chat.css`):
    `analise/chat_contexto.py` (no mesmo timer da anÃ¡lise) junta os nÃºmeros das pÃ¡ginas em
    `saida/oficial/data/chat-contexto.json` (sem carimbo de hora, para o cache de prompt valer). O Worker
    (`ferramentas/cloudflare/contador.js`, rota `/api/chat`) chama a **API da Anthropic** (Claude Opus 5.5, esforÃ§o
    baixo, chave `eleicoes2026` do `~/projetos/wifi/.env` guardada como segredo `ANTHROPIC_API_KEY` no Cloudflare;
    autorizada pelo Nei em 26/10/2026 para este chat) e **grava cada pergunta e resposta** (anÃ´nima: hash do IP com
    sal) no SQLite do Durable Object `Conversas`. Limites: 25 perguntas/hora e 80/dia por visitante, 1.500/dia no site.
    Baixar para anÃ¡lise (na VPS4): `python3 ferramentas/chat_baixar.py` (timer `eleicoes-chat-baixar.timer`, de hora em hora)
    â†’ `saida/chat/conversas.jsonl`; token em `~/.config/eleicoes2026/chat.env`. Mudou sÃ³ o Worker? `cd
    ferramentas/cloudflare && npm install && npx wrangler@4 deploy` (o publicador sÃ³ redeploya quando site/dados mudam).

## Testes

```bash
# 1Âº turno real (dados finais, 12 candidatos): 29 publicados, 0 bloqueios; 2Âº ciclo = 304
python3 coleta/coletor.py --saida saida/teste1t --eleicao 6257 --turno 1 --pleito 3220 --n-cand 0 --uma-vez

# TSE falso com falhas de propÃ³sito (Ã­ndice antes dos arquivos, BR atrasado, SP corrompido, RJ diminuindo)
python3 coleta/servidor_local.py --pasta saida/tsefalso --porta 8471 &
python3 coleta/simular.py --saida saida/simlixo/data --intervalo 6 --uma-vez --modo-tse saida/tsefalso &
python3 coleta/coletor.py --saida saida/testemock --base http://127.0.0.1:8471/ --intervalo 3
```

## SimulaÃ§Ã£o

`coleta/simular.py` gera uma apuraÃ§Ã£o inventada (nomes reais ou `--ficticio`), com eleitorado,
comparecimento, brancos e nulos de cada UF tirados do 1Âº turno. Tudo sai como `fonte.tipo =
"simulacao"`: o site mostra faixa e marca d'Ã¡gua **SIMULAÃ‡ÃƒO**, e nunca marca "Eleito".

## Mapa

`site/assets/mapa-br.json` (14 KB gzip) gerado por `ferramentas/gerar_mapa.py` a partir de
`brazil-states.geojson` (click_that_hood, MIT; malha IBGE).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>