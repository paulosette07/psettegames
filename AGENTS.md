---
description: Regras oficiais de produção e padrão de edição audiovisual da PSetteGames (HyperFrames, FFmpeg, Whisper GPU Vulkan, EdgeTTS).
---

# Regras de Produção Audiovisual — PSetteGames

Todo vídeo, roteiro visual, composição HyperFrames, legenda ou pipeline FFmpeg criado neste workspace (`C:\dev\PSetteGames`) **deve seguir obrigatoriamente** o padrão abaixo, derivado das referências em `referencias/` e detalhado em `padrao-edicao/`.

## 1. Estrutura do Workspace e Ferramentas Locais

- **Pastas**:
  - `originais/` — clipes brutos, gameplays e materiais de entrada.
  - `finalizados/` — vídeos renderizados e aprovados para publicação.
  - `referencias/` — vídeos-modelo de estilo (somente leitura; nunca sobrescrever).
  - `logo/` — arquivos originais da marca PSetteGames (`logo-para-fundo-escuro.png` e `logo-para-fundo-claro.png`; somente leitura).
  - `padrao-edicao/` — fonte de verdade do estilo: `STYLE-GUIDE.md`, `style-preset.json`, `tokens.css`, `sfx-biblioteca-checklist.md` e `assets/` (logos otimizadas para vídeo).
- **Ambiente de produção já configurado**:
  - **HyperFrames**: CLI global (`hyperframes lint`, `check`, `preview`, `render`) com Chromium em cache e `HYPERFRAMES_WHISPER_PATH` apontando para o Whisper Vulkan.
  - **FFmpeg / FFprobe**: `9.1-full_build` no `PATH`.
  - **Whisper GPU (AMD Radeon RX 9070 XT / Vulkan)**: `tools\whisper-vulkan\whisper-cli.exe` (atalho `.venv\Scripts\whisper-gpu.cmd`, modelo padrão `tools\whisper-vulkan\models\ggml-base.bin`). Sempre usar `-l pt` para vídeos em português.
  - **EdgeTTS**: `.venv\Scripts\edge-tts.exe` (Python 3.12 isolado em `.venv`).

## 2. Formato e Áreas Seguras (Obrigatório)

- **Canvas padrão**: `1080×1920` (`9:16`), **`30 fps`**, `H.264 (yuv420p)` + `AAC 48 kHz estéreo 192 kbps`. (Usar `60 fps` apenas em edits musicais/slow-mo.)
- **Safe Areas (Reels / TikTok / Shorts)**: nunca posicionar texto, capa ou CTA fora de `top >= 180px`, `bottom >= 300px`, `left >= 72px`, `right >= 150px`.
- **Gameplay 16:9 em vertical**: preferir crop central inteligente acompanhando a ação; quando o HUD não puder ser cortado, usar fundo da própria gameplay borrada (`blur(28px) brightness(0.45)`). Sempre aplicar gradiente escuro sutil no terço inferior (`.psg-bottom-scrim`) sob legendas.

## 3. Modos de Edição (Escolha antes de produzir)

Sempre identificar (ou perguntar, se ambíguo) qual modo se aplica ao vídeo:

1. **Modo `lista`** *(Top 3–5 jogos, recomendações — refs 01 & 06)*:
   - **Duração**: `75s – 120s` (~15s–20s por jogo).
   - **Hook (`0–3s`)**: **Leque de Capas (Card Fan)** abrindo em sequência (`stagger: 0.14s`, ângulos `-16°` a `+16°`) + SFX `pop` por carta.
   - **Reveal por jogo**: box-art central (`580px`, `border-radius: 18px`) entrando com `back.out(1.7)` (`0.32s`), segurando `~1.4s` + SFX `pop`/`whoosh`.
   - **Cortes (ASL)**: `3.0s – 4.5s`.
   - **UI inferior**: barra de progresso fina com gradiente oficial `#0DDCFB → #0976DB` (`bottom: 265px`) + logo `padrao-edicao/assets/logo-watermark.png` (`.psg-logo-watermark`, `bottom: 118px`), legenda em `y: 74%`.
   - **Narração**: `175 – 195 WPM` (`edge-tts --voice pt-BR-AntonioNeural --rate=+12%`).

2. **Modo `dinamico`** *(Dicas rápidas, notícias, alertas de jogo grátis — refs 02 & 04)*:
   - **Duração**: `45s – 65s`.
   - **Hook (`0–3.5s`)**: **Stack Cinético Multicolorido** palavra-a-palavra sincronizado ao Whisper + `impact/boom` no frame 1 + `2–3` cortes rápidos nos primeiros 5s.
   - **Cortes (ASL)**: `1.4s – 2.2s` (nunca ultrapassar `3.0s` sem corte, punch-in `1.0 → 1.08` ou novo elemento visual).
   - **Quebras de padrão**: a cada `8s – 12s`, alternar com stack cinético de ênfase, ícone pop-up sobre fundo borrado ou cutaway em fundo escuro oficial Midnight Navy (`#0B1727` + `logo-dark-bg.png`) / papel frio (`#F2F5F9` + `logo-light-bg.png`).
   - **Legenda**: `y: 58%`, itálico pesado (`.psg-caption--dinamico`).
   - **Narração**: `195 – 225 WPM` (`edge-tts --voice pt-BR-AntonioNeural --rate=+18%`).

3. **Modo `edit_showcase`** *(Showcase/trailer musical — ref 03)*:
   - Cortes sincronizados ao beat (`hyperframes beats`), `white flash` (`140ms`) nos impactos musicais, contraste `+10%`, saturação `+12%`.

## 4. Identidade Visual, Logos, Tipografia e Movimento (Importar `padrao-edicao/tokens.css`)

- **Paleta oficial da marca (extraída de `logo/`)**:
  - **Electric Racing Cyan (`#0DDCFB`)**: cor primária de marca sobre gameplay/fundo escuro, barra de progresso e badges.
  - **Cobalt Racing Blue (`#0976DB`)**: cor secundária, fim do gradiente (`#0DDCFB → #0976DB`) e primária sobre fundo claro.
  - **Midnight Navy (`#0D1C2F` / `#0B1727`)**: base de fundos escuros, scrim inferior e tipografia sobre fundo claro.
- **Uso obrigatório das logos otimizadas (`padrao-edicao/assets/`)**:
  - Sobre gameplay, fundos escuros ou CTAs escuros: usar **`logo-dark-bg.png`** (cards/CTA) ou **`logo-watermark.png`** (rodapé fixo `168px`, `opacity: 0.94`). Nunca usar `logo-light-bg.png` em fundo escuro.
  - Sobre cutaways claros/papel (`#F2F5F9` / `#FFFFFF`): usar **`logo-light-bg.png`**. Nunca usar `logo-dark-bg.png` em fundo claro.
  - Sempre manter proporção (`~1.19:1`) e respiro mínimo de `24px`.
- **Fontes**: `Montserrat` (`800`/`900`) para legendas e títulos; `Orbitron` (`700`/`800`/`900`) para badges/marca/títulos racing; `Anton` para impactos gigantes; `Inter` (`600`/`700`) para UI.
- **Legendas**: sempre `UPPERCASE`, `54–64px`, `paint-order: stroke fill`, `-webkit-text-stroke: 8px #000000`, `2–4 palavras` por bloco (máx. 2 linhas). Destacar **1 palavra-chave por frase** com:
  - Amarelo `#FFE600` (números, *"GRÁTIS"*, destaque principal)
  - Vermelho `#FF2A2A` (urgência, tempo limitado, alertas)
  - Ciano Elétrico da Marca `#0DDCFB` (marca, categorias, termos gamer)
  - Verde `#22C55E` (gratuito / benefício / positivo)
- **Transições**: `80%` cortes secos (*hard cut*); usar *whip/slide + blur* (`240ms`, `power4.inOut`) em trocas de jogo/seção e *punch-in* (`200ms`, `power3.out`, `scale 1.08`) em ênfases. Em clipes estáticos, aplicar zoom lento contínuo (`1.0 → 1.05`).
- **Sem intro morta**: primeiro impacto visual e primeira sílaba da fala devem começar em até `0.3s`.

## 5. Áudio, SFX e Mixagem

- **Normalização obrigatória na entrega final**: `-14.0 LUFS` integrado (`± 1.0 LU`) e True Peak `<= -1.0 dBTP` (FFmpeg `loudnorm=I=-14:TP=-1:LRA=7`).
- **Limpeza de voz**: remover silêncios mortos `> 220ms` entre frases.
- **Trilha (BGM)**: sem vocal, com *ducking* `-18 dB` a `-20 dB` abaixo da voz; usar *music drop* (`0.4s–0.8s`) em punchlines.
- **SFX**: mapear conforme `padrao-edicao/sfx-biblioteca-checklist.md` (`whoosh -12 dB`, `pop -10 dB`, `impact -8 dB`, `click/notif -10 dB`, `riser -14 dB`), sem sobrepor 2 SFX pesados no mesmo instante.

## 6. Gate de Validação antes de Entregar em `finalizados/`

Antes de considerar qualquer vídeo finalizado:
1. Importar/respeitar os tokens de `padrao-edicao/tokens.css` e `padrao-edicao/style-preset.json`.
2. Executar `hyperframes lint` (0 erros) e validar frames visuais (`hyperframes snapshot`) conferindo legibilidade das legendas e safe areas.
3. Verificar o arquivo final com `ffprobe` (`1080×1920`, `30fps`, streams vídeo + áudio) e confirmar loudness próximo de `-14 LUFS` sem clipping (`Peak <= -1.0 dBTP`).
