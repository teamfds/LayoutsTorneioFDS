# LayoutsTorneioFDS (Tournament Stream Helper + OBS)

Layout de transmissão do **Time FDS** para uso com o **[Tournament Stream Helper (TSH)](https://github.com/joaorb64/TournamentStreamHelper)** e **OBS Studio**.

## O que tem neste repositório

| Arquivo | Função |
| --- | --- |
| `scoreboard_strive.html` / `scoreboard.css` / `scoreboard.js` | Placar de jogo em `1920x1080` com a arte `overlay_FDS_v3.png`. |
| `vs.html` / `vs.css` / `vs.js` | Tela de Versus (1v1 ou times/crew battle com corações de vida). Responsiva (`100vw x 100vh`) para caber em `1320x740` ou `1920x1080`. |
| `bracket.html` / `bracket.css` / `bracket.js` | Chave (Winners/Losers) gerada ao vivo a partir do TSH. |
| `obs.json` | Coleção de cenas exportada do OBS (cenas: `Starting`, `Bracket`, `Versus`, `Anuncios`, `Game`, `[BACKGROUND]`). |
| `Overlay_FDS_2_narradores.jpg` / `Overlay_FDS_3_narradores.jpg` | Molduras de fundo com espaço para tela principal (`1320x740`), chat e 2 ou 3 narradores. |
| `overlay_FDS_v3.png` | Barra superior de placar usada no `scoreboard_strive.html`. |
| `Iniciando Stream team FDS.mp4` | Vídeo da cena `Starting`. |
| `fdsarroba.png` / `logo.png` | Arrobas das redes sociais e logo do Time FDS. |
| `LEMONMILK-Regular.otf` | Fonte principal do layout. |
| `heartfull.svg` / `heartempty.svg` | Ícones de vida para o modo Times/Crew Battle no `vs.html`. |

---

## 1. Instalação no Tournament Stream Helper (TSH)

Os arquivos HTML usam caminhos relativos para carregar os scripts do TSH (`../include/globals.js` e `../main.css`), então **a pasta precisa estar dentro de `layout/` do TSH**:

```text
/home/rafael/projects/LayoutsTorneioFDS/
├── scoreboard_strive.html
├── vs.html
├── bracket.html
└── TournamentStreamHelper-5.975/   (ignorado no .gitignore)
    └── layout/
        ├── include/
        ├── main.css
        └── LayoutsTorneioFDS -> ../..
```

*(O TSH 5.975 fica dentro desta pasta e é ignorado no `.gitignore` por ter ~530 MB, incluir `TSH.exe`/`venv/` e ter um repositório git próprio em `layout/`. O symlink relativo `layout/LayoutsTorneioFDS -> ../..` garante que `../include/globals.js`, `../main.css` e `../../out/program_state.json` continuem funcionando.)*

Para iniciar o TSH no Linux:

```bash
cd /home/rafael/projects/LayoutsTorneioFDS/TournamentStreamHelper-5.975
./TSH.sh
```

*(Requer Python 3.14; o script cria o `venv`, instala as dependências e abre o TSH.)*

Deixe-o rodando enquanto transmite (ele mantém `out/program_state.json` e o servidor web local na porta `5500` atualizados).

---

## 2. Configurando no OBS Studio

Você tem duas opções: **importar o `obs.json`** ou **montar as cenas do zero**.

### Opção A — Importar `obs.json`

1. No OBS: **Coleção de Cenas → Importar**, selecione `obs.json` e carregue a coleção **FDS**.
2. Os caminhos locais do `obs.json` já foram atualizados para `/home/rafael/projects/LayoutsTorneioFDS/TournamentStreamHelper-5.975/layout/...` e as telas `vs.html` / `bracket.html` já estão alinhadas em `(47, 63)` com escala `1.0 × 1.0`.
3. Revise manualmente o que muda por sistema/evento:
   - **Fontes específicas do Windows** (no Linux, recrie-as no OBS):
     - `Game1` (`game_capture`): substitua por Captura de Janela (XComposite/PipeWire) ou `obs-vkcapture`.
     - `game` e `discord` (`wasapi_process_output_capture`): substitua por captura de áudio PipeWire/PulseAudio.
     - `comm1t`, `comm2t`, `comm3t` (`text_gdiplus`): substitua por Texto (FreeType 2).
   - **Narradores (`comm1`, `comm2`, `comm3`)**: já vêm pré-configurados com 3 IDs únicos do [Reactive by FugiTech](https://reactive.fugi.tech/) (`Gato`, `Pesca`, `Noc`). Troque as URLs/textos quando mudar a bancada.
   - **Chat e Alertas (`chat`, `ALERTS`)**: substitua pelas URLs do seu próprio StreamElements.

### Opção B — Montar do zero (resumo de dimensões e posições)

No OBS, use **Base (Canvas) `1920x1080`**.

#### Cena `Game`
- **Captura de Jogo** (embaixo) ocupando `1920x1080`.
- **Fonte do Navegador** `scoreboard_strive.html`:
  - **Marcar "Arquivo local"** e selecionar `LayoutsTorneioFDS/scoreboard_strive.html`
  - Largura: `1920` | Altura: `1080`
  - Posição: `X = 0`, `Y = 0`

#### Cena `[BACKGROUND]` (reaproveitada em `Versus` e `Bracket`)
- Imagem `Overlay_FDS_2_narradores.jpg` (ou `Overlay_FDS_3_narradores.jpg`) em `0, 0`.
- `fdsarroba.png` no topo (sugestão: `X = 510, Y = 14`).
- Fontes dos narradores (Reactive + texto com nome) posicionadas nos círculos de engrenagem.
- Chat do StreamElements na caixa direita.
- Fontes de áudio do jogo e Discord (se quiser ouvi-los nessas cenas).

#### Cena `Versus`
- Cena `[BACKGROUND]` (embaixo).
- **Fonte do Navegador** `vs.html`:
  - **Marcar "Arquivo local"** e selecionar `LayoutsTorneioFDS/vs.html`
  - Largura: `1320` | Altura: `740`
  - Posição: `X = 47`, `Y = 63` (encaixa dentro da moldura branca do background)
  - Escala: `1.0 x 1.0`
- Alertas (opcional, por cima).

#### Cena `Bracket`
- Cena `[BACKGROUND]` (embaixo).
- **Fonte do Navegador** `bracket.html`:
  - **Marcar "Arquivo local"** e selecionar `LayoutsTorneioFDS/bracket.html`
  - Largura: `1320` | Altura: `740`
  - Posição: `X = 47`, `Y = 63`
  - Escala: `1.0 x 1.0`

#### Cena `Starting`
- **Fonte de Mídia** apontando para `Iniciando Stream team FDS.mp4` (em loop, se preferir).

### Dicas importantes de Browser Source no OBS
- **Não** marque "Desligar fonte quando não visível" em `vs.html` e `bracket.html` se quiser troca instantânea sem recarregar animações.
- Se algo ficar desatualizado depois de editar CSS/JS, clique na fonte → **Atualizar cache da página atual**.
- Certifique-se de que as opções de **Áudio** não estejam duplicadas entre `[BACKGROUND]` e `Game`.

---

## 3. Parâmetros opcionais por URL (dica prática)

Se você carregar o layout via **URL HTTP do TSH** (por padrão `http://localhost:5500/layout/LayoutsTorneioFDS/...`) em vez de "Arquivo local", os arquivos aceitam parâmetros de URL:

- `bracket.html?winners_only=1` → mostra apenas a **Winners**.
- `bracket.html?losers_only=1` → mostra apenas a **Losers**.
- `bracket.html?always_expand=0` → esconde partidas ainda sem jogadores definidos.
- `vs.html?online_avatar=1` → exibe o avatar online (start.gg) em vez do personagem.
- `vs.html?player_avatar=1` → exibe o avatar local cadastrado no TSH.

*(Se usar "Arquivo local" no OBS, não dá para passar `?param=1` diretamente; nesse caso use o servidor local ou crie uma cópia simples do HTML.)*

---

## 4. Como operar durante o torneio (TSH)

1. **Placar e Versus (`scoreboard_strive.html` e `vs.html`)**:
   - Na aba **Scoreboard** do TSH, preencha **Player 1**, **Player 2**, **Score**, **Round/Match** (ex.: `TOP 8`, `WINNERS FINAL`, `GRAND FINAL`), **Losers [L]** e os **Personagens**.
   - Clique em **Update** para refletir imediatamente no OBS.
   - O placar da tela `Versus` já mostra as cores do Time FDS (`#ff7a6d` para P1 e `#29b6f6` para P2).
2. **Modo Times / Crew Battle (corações no `vs.html`)**:
   - Quando há mais de 1 jogador por lado, o `vs.html` lê o campo **Real Name** de cada jogador no TSH como quantidade de vidas:
     - `2` → 2 corações cheios
     - `1` → 1 coração cheio, 1 vazio
     - qualquer outro valor / vazio → 2 corações vazios
3. **Chave (`bracket.html`)**:
   - Na aba **Bracket** do TSH, carregue o torneio (start.gg/Challonge) e clique em **Update** para atualizar resultados e linhas automaticamente.
4. **Trocar entre 2 e 3 narradores**:
   - Na cena `[BACKGROUND]`, basta alternar o olhinho (visibilidade) entre os grupos **`2 narradores`** e **`3 narradores`**.

---

## 5. Pontos de atenção / limpeza recomendada

- **Tokens no `obs.json`**: os Browser Sources `ALERTS` e `chat` contêm URLs do StreamElements com tokens de overlay expostos no repositório. Se o repo for público, vale regenerar esses tokens no StreamElements e evitar commitar `obs.json` com credenciais/IDs pessoais.
- **`logo.png` e `logofds.png`** são arquivos idênticos. Os CSS agora carregam `logo.png` da própria pasta do layout (antes apontavam erroneamente para `../logo.png`).
- **`obs.json.bak`**, `heartempty.png` e `heartempty2.svg` não são referenciados pelos HTML/CSS atuais e podem ser removidos caso não sejam mais necessários.
