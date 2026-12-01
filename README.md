# ARCKHê EleiêÂ§êÂµes 2026 ê¢â¬â apuraêÂ§êÂ£o ao vivo

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![ApuraêÂ§êÂ£o ao vivo](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O ARCKHê EleiêÂ§êÂµes 2026 êÂ© um painel aberto para acompanhar a apuraêÂ§êÂ£o do 2êÂº turno para Presidente com os dados oficiais do TSE (Tribunal Superior Eleitoral). Serve para quem quer ver o resultado do Brasil e de cada estado num mapa, sem nêÂºmeros inventados. Um coletor busca os arquivos pêÂºblicos do TSE a cada 15 segundos, confere as contas e publica arquivos prontos; o site sêÂ³ lêÂª esses arquivos. Para acompanhar, basta abrir eleicoes.ARCKHê AI; para rodar o seu, vocêÂª sêÂ³ precisa de Python 3.

- **Painel no ar:** https://eleicoes.ARCKHê AI êÂ· simulaêÂ§êÂ£o acelerada: botêÂ£o **SimulaêÂ§êÂ£o** no menu (ou `?sim=1`)
- **ê°Å¸ââ Guia de uso** (landing + passo a passo): **https://linnoff88-dev.github.io/

Painel independente, sem vêÂ­nculo com o TSE.

Duas partes separadas, ligadas sêÂ³ pelos arquivos JSON do contrato:

| Parte | Pasta | Faz |
|---|---|---|
| 1. Dados | `coleta/` | lêÂª o TSE, guarda o bruto, confere, consolida e publica JSON versionado |
| Contrato | `contrato/README.md` | formato dos JSON (schema 1), regras de cada nêÂºmero, bloqueios |
| 2. ApresentaêÂ§êÂ£o | `site/` | `index.html` (Central, padrêÂ£o) e `classica.html`; nunca acessa o TSE |
| 3. MunicêÂ­pios (êÂ  parte) | `municipios/` | coletor, mapa e site prêÂ³prios, cidade por cidade; nêÂ£o toca no painel ê¢â¬â ver `municipios/README.md` |

AnêÂ¡lise inicial e decisêÂµes: `ANALISE.md`. Falhas corrigidas: `FALHAS.md`.

## ê°Å¸Ââê¯Â¸Â Como foi construêÂ­do (e por que aguenta milhêÂµes)

Um êÂºnico coletor lêÂª o TSE e grava arquivos versionados; os arquivos ficam na borda do Cloudflare; o navegador
sêÂ³ lêÂª esses arquivos. Nenhum servidor nosso fica no caminho de quem visita, entêÂ£o o nêÂºmero de pessoas nêÂ£o muda a
carga do TSE nem da nossa mêÂ¡quina. Do primeiro commit ao painel ao vivo foram cerca de 37 horas. Escala, custos,
a VPS de reserva, a troca em um comando e as têÂ©cnicas usadas:

- **PêÂ¡gina:** https://linnoff88-dev.github.io/
- **Documento completo:** [`ARQUITETURA.md`](ARQUITETURA.md)

## O processo, do inêÂ­cio ao fim

ê°Å¸Â§Â  sessêÂ£o com o Nei êÂ· ê¢Å¡â¢ê¯Â¸Â script/serviêÂ§o êÂ· ê°Å¸Â¤â `claude -p`

> **Desde 26/10/2026 a operaêÂ§êÂ£o roda sêÂ³ na VPS4** (`root@62.238.25.84`, `/opt/eleicoes2026`, serviêÂ§os de sistema
> como root). A mêÂ¡quina principal foi desativada (serviêÂ§os `eleicoes-*` parados e desabilitados; arquivos mantidos
> como cêÂ³pia). Na VPS: `eleicoes-analise.timer` (a cada 30 min), `eleicoes-chat-baixar.timer` (de hora em hora),
> `eleicoes-publicar` e `eleicoes-municipios-publicar` (publicam no Cloudflare quando os dados mudam, com o login do
> wrangler copiado para `/root/.config/.wrangler` e `CLOUDFLARE_ACCOUNT_ID` em `/etc/arckhe-eleicoes2026/cloudflare.env`).
> Coletores, projeêÂ§êÂ£o e exterior ficam desligados (apuraêÂ§êÂ£o encerrada). Instalar/reinstalar:
> `ssh root@62.238.25.84 'cd /opt/eleicoes2026 && git pull && bash ferramentas/vps/operacao.sh --executar'`.
> Mudou o Worker? `ssh root@62.238.25.84 'cd /opt/arckhe-eleicoes2026/ferramentas/cloudflare && npx wrangler@4 deploy'`.
> Os passos abaixo descrevem como foi a noite da apuraêÂ§êÂ£o (comandos `systemctl --user` eram da mêÂ¡quina principal).

1. ê¢Å¡â¢ê¯Â¸Â **Coletor ligado** (serviêÂ§o permanente, volta sozinho):
   `systemctl --user status eleicoes-coletor` ê¢â¬â a cada 15 s pede ao TSE o êÂ­ndice
   `oficial/ele2026/6258/dados/br/br-e006258-ab.json` (com ETag; sem novidade = 304).
   Antes da abertura (TSE sêÂ³ divulga êÂ s 17h de BrasêÂ­lia, inclusive o exterior) os coletores nêÂ£o consultam o TSE:
   `eleicoes-coletor` e `eleicoes-municipios` têÂªm o drop-in `espera-17h.conf` (`ferramentas/espera_ate.sh`,
   cêÂ³pia em `ferramentas/systemd/`), que segura a partida atêÂ© 25/10 17:00 ê¢â¬â vale tambêÂ©m se o servidor reiniciar.
   êâ¬s 16:00 o timer permanente `eleicoes-desliga-sim.timer` (Persistent: roda no boot se a mêÂ¡quina estava
   desligada) desliga as simulaêÂ§êÂµes (paêÂ­s e municêÂ­pios), pêÂµe o site local em modo oficial e congela o `/simulacao/`.
   ReinêÂ­cio do servidor: todos os serviêÂ§os `eleicoes-*` sêÂ£o `enabled` e o usuêÂ¡rio tem linger, entêÂ£o voltam sozinhos.
2. ê¢Å¡â¢ê¯Â¸Â **Detecta mudanêÂ§a**: compara data/hora/seêÂ§êÂµes de cada abrangêÂªncia (BR, 27 UFs, exterior)
   com o êÂºltimo publicado e baixa sêÂ³ o `-u.json` de quem mudou.
3. ê¢Å¡â¢ê¯Â¸Â **Guarda o bruto** em `saida/oficial/bruto/<abr>/` + log em `saida/oficial/coleta.jsonl`.
4. ê¢Å¡â¢ê¯Â¸Â **Confere** (contrato): somas fecham, seêÂ§êÂµes/votos nunca diminuem, hora nêÂ£o volta,
   eleiêÂ§êÂ£o/turno certos. Falhou ê¢â â **nêÂ£o publica** aquela abrangêÂªncia e mantêÂ©m a êÂºltima vêÂ¡lida.
   Brasil ê¢â°Â  soma das UFs durante a apuraêÂ§êÂ£o = sêÂ³ aviso (o TSE nêÂ£o solta tudo junto).
5. ê¢Å¡â¢ê¯Â¸Â **Publica** em `saida/oficial/data/`: `uf/<uf>/vNNNNNN.json` imutêÂ¡veis ê¢â â histêÂ³rico ê¢â â
   `latest.json` por êÂºltimo. VersêÂµes oficiais comeêÂ§am em 100001 e nunca se repetem.
6. ê¢Å¡â¢ê¯Â¸Â **Site** (`eleicoes-web`, porta 8470) lêÂª `site/data/` a cada 15 s e baixa sêÂ³ o que mudou.
7. ê°Å¸Â§Â  **Trocar simulaêÂ§êÂ£o ê¢â â oficial**: `ferramentas/modo.sh oficial` (ou `sim`).
   Sem argumento mostra o modo atual. Quem estiver com a pêÂ¡gina aberta recarrega.
8. ê°Å¸Â§Â  **Acompanhar na noite**: `cat saida/oficial/status.json` (êÂºltimo ok, erros, bloqueios,
   pendentes) e `journalctl --user -u eleicoes-coletor -f`.
9. ê°Å¸Â§Â  **Estado travado por bloqueio** (ex.: TSE corrigiu um nêÂºmero para baixo): conferir no
   `coleta.jsonl` e, se o dado oficial estiver certo, `touch saida/oficial/aceitar/<abr>` (vale 1 vez).
10. ê¢Å¡â¢ê¯Â¸Â **Publicar na internet** (eleicoes.ARCKHê AI, Cloudflare): serviêÂ§o `eleicoes-publicar`
    (`ferramentas/publicar_cf.py --laco`) envia a cada mudanêÂ§a ê¢â¬â ver `ANALISE.md` êÂ§4ê¢â¬â5.
11. ê¢Å¡â¢ê¯Â¸Â **MunicêÂ­pios (sistema êÂ  parte)**: serviêÂ§o `eleicoes-municipios` lêÂª os 27 êÂ­ndices por estado
    e baixa sêÂ³ as cidades que mudaram; site local `eleicoes-municipios-web` (porta 8471).
    Acompanhar: `cat saida/municipios/status.json`. Detalhes: `municipios/README.md`.
12. ê¢Å¡â¢ê¯Â¸Â **Publicar os municêÂ­pios**: serviêÂ§o `eleicoes-municipios-publicar`
    (`municipios/publicar_mun.py --laco 20`) envia a municipios.ARCKHê AI (Worker separado) a cada mudanêÂ§a.
14. ê¢Å¡â¢ê¯Â¸Â **Contador de acessos** (os dois sites): `contador.js` no Worker de cada um (Durable Object), sêÂ³ em
    `/api/acessos`; a pêÂ¡gina soma 1 por sessêÂ£o do navegador e mostra na lateral (no celular, na linha do têÂ­tulo).
    Ler: `python3 -c "import urllib.request;print(urllib.request.urlopen('https://eleicoes.ARCKHê AI/api/acessos').read())"`.
13. ê°Å¸Â§Â  **LigaêÂ§êÂ£o com o painel**: item "MunicêÂ­pios" no menu e botêÂ£o "Ver os municêÂ­pios de <estado>" no card
    do estado levam ao mesmo estado em municipios.ARCKHê AI (com `?sim=1` na simulaêÂ§êÂ£o).
15. ê¢Å¡â¢ê¯Â¸Â **BotêÂ£o Compartilhar** (`site/compartilhar.js`): abaixo da SimulaêÂ§êÂ£o no menu; no celular, na linha do
    têÂ­tulo. SêÂ³ no navegador (menu de compartilhar do aparelho ou copia o link, sem `?sim=1`), sem servidor nem custo.
16. ê¢Å¡â¢ê¯Â¸Â **Fonte e auditoria** (seêÂ§êÂ£o `#fonte` da Central): dado da tela com link para o arquivo do TSE, horêÂ¡rios,
    versêÂ£o e sha256 (`auditoria()` em `site/central.js`), mais como buscamos, o que conferimos e como conferir.
17. ê¢Å¡â¢ê¯Â¸Â **ProjeêÂ§êÂ£o ARCKHê** (menu "ProjeêÂ§êÂ£o", `site/projecao.html`): serviêÂ§o `eleicoes-projecao`
    (`projecao/projetar.py --laco 60`, sêÂ³ lêÂª arquivos locais) estima a transferêÂªncia de votos 1êÂºê¢â â2êÂº turno
    nas cidades jêÂ¡ encerradas (paêÂ­s ê¢â â regiêÂ£o ê¢â â estado ê¢â â porte ê¢â â perfil) e projeta as que faltam; grava
    `saida/oficial/data/projecao.json`, que o publicador leva junto. Liga com ê¢â°Â¥250 cidades encerradas, ê¢â°Â¥15 por
    regiêÂ£o, ê¢â°Â¥3 em 20 estados e ê¢â°Â¥1% do eleitorado; faixa = incerteza das taxas + desvio das cidades que faltam,
    com piso pelo pior erro dos testes. CalibraêÂ§êÂ£o: `python3 projecao/calibracao.py saida/backtest2022/bruto 14`
    (224 cenêÂ¡rios, faixa conteve o final em 98,7%). Cada projeêÂ§êÂ£o publicada entra em `data/projecao-historico.json`
    (sêÂ³ acrescenta; grêÂ¡fico da noite) e, completa, em `saida/projecao-log.jsonl`. TambêÂ©m calcula "o que falta para a virada".
    BotêÂ£o "Ver por estado": projeêÂ§êÂ£o e faixa de cada estado (piso por % do eleitorado do estado encerrado,
    `PISO_UF` em `projetar.py`, medido em 6.048 casos: cobertura 95,5%); abaixo de 1% ou <3 cidades = "instêÂ¡vel".
    Cada estado tem uma linha com a evoluêÂ§êÂ£o da sua projeêÂ§êÂ£o na noite (o histêÂ³rico guarda `ufs` a cada cêÂ¡lculo).
18. ê¢Å¡â¢ê¯Â¸Â **Reserva operacional na VPS4** (mkt3, 62.238.25.84, `/opt/eleicoes2026`, instalada por
    `ferramentas/vps/instalar.sh`): coletores prêÂ³prios (versêÂµes a partir de 500001, esperam 17:00 -0300), projeêÂ§êÂ£o e
    nginx servindo os dois sites com os mesmos caches. JêÂ¡ responde em **https://eleicoes2026.ARCKHê AI** e **https://municipios2026.ARCKHê AI** (DNS A com
    proxy no Cloudflare). Em pane daqui: apontar `eleicoes.ARCKHê AI` (e `municipios.ARCKHê AI`) para 62.238.25.84
    no Cloudflare ê¢â¬â com um comando: `ferramentas/vps/trocar_dominios.sh vps --executar` (sem argumento mostra os comandos) (para os publicadores
    daqui, solta os domêÂ­nios dos Workers e cria CNAME com proxy para arckhe-eleicoes2026/municipios2026); volta com
    `... trocar_dominios.py volta --executar`; ver onde estêÂ¡ com `... status`; sem `--executar` sêÂ³ simula. Precisa
    desta mêÂ¡quina (login do wrangler + token de DNS) ou de `CF_TOKEN` com Workers e DNS. Atualizar: `ferramentas/vps/instalar.sh vps` (sem argumento mostra os comandos), ou `ssh root@62.238.25.84 'cd /opt/eleicoes2026 && git pull && bash ferramentas/vps/instalar.sh --executar'`.
    Teste: `python3 projecao/backtest_2022.py saida/backtest2022/bruto` (dados abertos do TSE 2022 em
    `saida/backtest2022/bruto/{partido,detalhe}`). Sem pesquisa de opiniêÂ£o; na simulaêÂ§êÂ£o, nêÂ£o aparece.
19. ê¢Å¡â¢ê¯Â¸Â **Exterior paêÂ­s a paêÂ­s** (menu Exterior, `site/exterior.html`): `exterior/coletor_ext.py` lêÂª os boletins de urna
    que o TSE publica seêÂ§êÂ£o a seêÂ§êÂ£o no arquivo-urna (antes do total oficial das 17h), soma por paêÂ­s e grava
    `saida/oficial/data/exterior.json`; timer `eleicoes-exterior.timer` a cada 30 min em 25/10 (exceêÂ§êÂ£o êÂ  regra das
    17h autorizada pelo Nei). 1êÂº turno ao lado: `python3 exterior/coletor_ext.py --primeiro-turno` (uma vez).
    Previsto x apurado usa a regra de transferêÂªncia da ProjeêÂ§êÂ£o. Leitor do boletim (BER/ASN.1): `exterior/bu.py`.
20. ê¢Å¡â¢ê¯Â¸Â **AnêÂ¡lise do resultado** (menu AnêÂ¡lise, `site/analise.html`): `analise/gerar.py` compara 1êÂº e 2êÂº turno
    cidade a cidade (FATO: variaêÂ§êÂ£o de votos, viradas, onde FlêÂ¡vio perdeu votos, estado a estado) e usa as
    transferêÂªncias da ProjeêÂ§êÂ£o (ESTIMATIVA: de onde vieram os votos, para onde foram os do 1êÂº turno). SêÂ³ lêÂª
    arquivos locais; grava `saida/oficial/data/analise.json`; timer `eleicoes-analise.timer` a cada 5 min (aqui e na VPS4).
    Senador/governador por cidade: `python3 analise/coleta_estaduais.py` (uma vez; eleiêÂ§êÂµes 6259 e 6260 do TSE ê¢â â `saida/estaduais/`).
    O mesmo timer roda tambêÂ©m `analise/raiox.py` (menu Raio-X: de onde veio a diferenêÂ§a, concentraêÂ§êÂ£o, cenêÂ¡rio
    aritmêÂ©tico, comparecimento), `analise/conferencia.py` (menu ConferêÂªncia: somas Brasil/UF/cidades, sha256 dos
    brutos, exterior por boletim de urna, auditoria da ProjeêÂ§êÂ£o) e `analise/derrota.py` (menu Por que perdeu:
    aliados x presidente, voto dividido, a conta da virada, hipêÂ³teses rotuladas) e `analise/virada.py` (menu A virada:
    placar 1êÂº x 2êÂº turno do Brasil com o 1êÂº turno oficial final de `saida/teste1t/data`, a identidade contêÂ¡bil e por que
    a "coincidêÂªncia" nêÂ£o prova transferêÂªncia, como votou cada estado, ganho por regiêÂ£o, lupa por estado, cidades e
    checagem dos grêÂ¡ficos que circularam). Cada um grava o seu JSON em `saida/oficial/data/`; o publicador leva os cinco
    (mudou a lista `ANALISES`? reiniciar `eleicoes-publicar.service`).
21. ê¢Å¡â¢ê¯Â¸Â **Fim da apuraêÂ§êÂ£o**: `ferramentas/fim_apuracao.py` (timer `eleicoes-fim-apuracao.timer`, de hora em hora) sêÂ³ lêÂª
    arquivos locais; quando o Brasil vira "totalizaêÂ§êÂ£o final" para `eleicoes-coletor`, quando todas as cidades fecham
    para `eleicoes-municipios` (aqui e na VPS4, por ssh), refaz a anêÂ¡lise antes e se desliga no fim. Registro em
    `saida/fim-apuracao.jsonl`. O site continua no ar com o êÂºltimo resultado.
22. ê¢Å¡â¢ê¯Â¸Âê°Å¸Â¤â **Chat "Tire suas dêÂºvidas"** (painel grande êÂ  direita em todas as pêÂ¡ginas, `site/chat.js` + `chat.css`):
    `analise/chat_contexto.py` (no mesmo timer da anêÂ¡lise) junta os nêÂºmeros das pêÂ¡ginas em
    `saida/oficial/data/chat-contexto.json` (sem carimbo de hora, para o cache de prompt valer). O Worker
    (`ferramentas/cloudflare/contador.js`, rota `/api/chat`) chama a **API da Anthropic** (Claude Opus 5.5, esforêÂ§o
    baixo, chave `eleicoes2026` do `~/projetos/wifi/.env` guardada como segredo `ANTHROPIC_API_KEY` no Cloudflare;
    autorizada pelo Nei em 26/10/2026 para este chat) e **grava cada pergunta e resposta** (anêÂ´nima: hash do IP com
    sal) no SQLite do Durable Object `Conversas`. Limites: 25 perguntas/hora e 80/dia por visitante, 1.500/dia no site.
    Baixar para anêÂ¡lise (na VPS4): `python3 ferramentas/chat_baixar.py` (timer `eleicoes-chat-baixar.timer`, de hora em hora)
    ê¢â â `saida/chat/conversas.jsonl`; token em `~/.config/arckhe-eleicoes2026/chat.env`. Mudou sêÂ³ o Worker? `cd
    ferramentas/cloudflare && npm install && npx wrangler@4 deploy` (o publicador sêÂ³ redeploya quando site/dados mudam).

## Testes

```bash
# 1êÂº turno real (dados finais, 12 candidatos): 29 publicados, 0 bloqueios; 2êÂº ciclo = 304
python3 coleta/coletor.py --saida saida/teste1t --eleicao 6257 --turno 1 --pleito 3220 --n-cand 0 --uma-vez

# TSE falso com falhas de propêÂ³sito (êÂ­ndice antes dos arquivos, BR atrasado, SP corrompido, RJ diminuindo)
python3 coleta/servidor_local.py --pasta saida/tsefalso --porta 8471 &
python3 coleta/simular.py --saida saida/simlixo/data --intervalo 6 --uma-vez --modo-tse saida/tsefalso &
python3 coleta/coletor.py --saida saida/testemock --base http://127.0.0.1:8471/ --intervalo 3
```

## SimulaêÂ§êÂ£o

`coleta/simular.py` gera uma apuraêÂ§êÂ£o inventada (nomes reais ou `--ficticio`), com eleitorado,
comparecimento, brancos e nulos de cada UF tirados do 1êÂº turno. Tudo sai como `fonte.tipo =
"simulacao"`: o site mostra faixa e marca d'êÂ¡gua **SIMULAêâ¡êÆO**, e nunca marca "Eleito".

## Mapa

`site/assets/mapa-br.json` (14 KB gzip) gerado por `ferramentas/gerar_mapa.py` a partir de
`brazil-states.geojson` (click_that_hood, MIT; malha IBGE).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>