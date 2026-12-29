# Padrão de Edição — PSetteGames

Guia oficial de estilo audiovisual derivado empiricamente dos 5 vídeos de referência em `referencias/` (`video-ref-01mp4.mp4`, `video-ref-02.mp4`, `video-ref-03.mp4`, `video-ref-04.mp4`, `video-ref-06.mp4`).

---

## 1. Resumo Comparativo das Referências Analisadas

| Vídeo | Formato / Res | FPS | Duração | Cortes (`>0.25`) | ASL (média) | WPM (pt-BR) | Loudness | Assinatura Principal |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `video-ref-01mp4.mp4` | 9:16 (`576×1024`) | 30 | 101,5s | 20 | 4,83s | 182 | `-19.3 LUFS` | Lista humor/irônica, split-screen rosto + gameplay com blur vertical, hook cinético colorido, box-art pop-in |
| `video-ref-02.mp4` | 9:16 (`576×1024`) | 30 | 62,6s | 43 | **1,42s** | **232** | `-8.7 LUFS` | Ensaio/dicas faceless ultra-dinâmico, stack cinético gigante no hook, CTA animado com cursor, memes em papel amassado, SFX denso |
| `video-ref-03.mp4` | 1:1 (`576×576`) | 30 | 60,5s | 7 | 7,56s | — (música) | `-12.6 LUFS` | Edit/showcase musical (GTA VI), speed ramps, flashes brancos no beat, color grading cinematográfico alto contraste |
| `video-ref-04.mp4` | **9:16 (`1080×1920`)** | 30 | 60,1s | 38 | **1,54s** | 180 | `-16.9 LUFS` | Alerta/notícia de jogo grátis, cortes rápidos de gameplay cinemática, urgência cromática, ritmo jornalístico gamer |
| `video-ref-06.mp4` | 9:16 (`576×1024`) | 30 | 120,1s | 26 | 4,45s | 172 | `-17.3 LUFS` | Top 5 faceless (estilo *Lista Gamer*), **leque de 5 capas no hook**, box-art pop-in em cada item, legenda bold uppercase, barra de progresso + logo |

---

## 2. Especificações Técnicas Padrão (Saída)

- **Resolução**: `1080×1920` (vertical `9:16` — Reels, TikTok e YouTube Shorts).
- **Frame rate**: `30 fps` (padrão presente em 5/5 referências; usar `60 fps` apenas em edits puramente musicais/slow-mo estilo `ref-03`).
- **Codec de vídeo**: `H.264 (libx264)`, perfil `high`, pixel format `yuv420p`, qualidade HyperFrames `--quality delivery` (ou `looks` em prévia).
- **Codec de áudio**: `AAC`, `48 kHz`, estéreo, `192 kbps`.
- **Duração alvo**:
  - **Modo Dinâmico (Dicas / Notícias / Jogo Grátis — refs 02 & 04)**: `45s – 65s`.
  - **Modo Lista / Top 5 (refs 01 & 06)**: `75s – 120s` (~15s–20s por jogo).

---

## 3. Estrutura de Retenção e Modos de Edição

Todo vídeo deve abrir com **impacto visual e sonoro em até 0,3s** (zero silêncio inicial, zero intro de logo longa).

### Modo A — Lista / Top Jogos (baseado em `ref-01` e `ref-06`)
1. **Hook (0,0s – 3,0s)**: Frase curta de promessa clara (*"Jogos grátis tão bons que parecem pagos"*).
   - **Visual**: **Leque de Capas (Card Fan)** — as 3 a 5 capas dos jogos abrem em sequência (`stagger: 0.14s`, rotações entre `-18°` e `+18°`) no centro-inferior da tela.
   - **Áudio**: 1 SFX `pop` por capa + `whoosh` de entrada.
2. **Bloco por Jogo (15s – 20s cada)**:
   - **Reveal (0,0s – 1,5s do bloco)**: Capa vertical do jogo (`~580×780px`, bordas arredondadas `18px`, sombra pesada) salta no centro com `back.out(1.7)` + SFX `pop`/`whoosh` enquanto a gameplay já roda atrás.
   - **Gameplay (1,5s – 18s)**: Cortes a cada `3,0s – 4,5s` (ASL alvo `~3,8s`), destacando combate, mapa e diferencial mencionado na narração.
3. **Encerramento + CTA (últimos 4s – 6s)**: Pergunta aberta para comentários (*"Qual jogo grátis parece pago pra você?"*) + chamada rápida para curtir e seguir.

### Modo B — Dicas / Notícias / Alerta (baseado em `ref-02` e `ref-04`)
1. **Hook (0,0s – 3,5s)**: Pergunta forte ou gatilho de urgência (*"Menos de 7 dias pra resgatar de graça..."* / *"Como gostar de qualquer jogo..."*).
   - **Visual**: **Stack Cinético Multicolorido** no centro-superior (`4–8` palavras empilhadas entrando palavra-a-palavra sincronizadas à fala) + `2–3` cortes rápidos de gameplay AAA nos primeiros 5s.
   - **Áudio**: `impact/boom` no frame 1 + `whoosh`/`pop` nas palavras de destaque.
2. **CTA Relâmpago (opcional, 3,5s – 6,5s — `ref-02`)**: Card compacto com logo PSetteGames + botão *Seguir* clicado por cursor animado + SFX `mouse-click` + `notification-ding`.
3. **Corpo de Alta Retenção**:
   - **ASL alvo**: `1,4s – 2,2s` (nunca deixar mais de `3,0s` sem corte, punch-in ou elemento gráfico novo).
   - **Quebras de padrão a cada 8s – 12s**: alternar gameplay full-screen com *stack cinético* de ênfase, ícones/badges pop-up sobre fundo borrado (`backdrop-filter: blur(10px)`) ou cutaway de humor/meme sobre fundo de papel amassado (`#F2F2F2`) ou dark grain (`#12141A`).

---

## 4. Tipografia e Legendas

### Fontes (Google Fonts — 100% gratuitas e carregáveis no HyperFrames)
- **Principal (Legendas e Títulos Rápidos)**: `Montserrat` — pesos `800 (ExtraBold)` e `900 (Black)` (máxima legibilidade sobre gameplay).
- **Marca / Tech-Racing (Badges, CTAs, Títulos PSetteGames)**: `Orbitron` (`700`, `800`, `900`) — harmoniza diretamente com o lettering geométrico futurista de `PSETTE GAMES` nas logos oficiais.
- **Display / Impacto (Hooks gigantes — estilo `ref-02`)**: `Anton` ou `Montserrat` `900 Italic`.
- **Secundária / UI (Números, rótulos pequenos)**: `Inter` (`600`, `700`).

### Regras de Legenda (Padrão Unificado)
- **Caixa**: `UPPERCASE` (MAIÚSCULA) em 100% das legendas de corpo (padrão dominante em `ref-02`, `ref-04`, `ref-06`).
- **Tamanho**: `54px – 64px` (em canvas `1080×1920`), `line-height: 1.08`, `letter-spacing: -0.02em`.
- **Contorno e Sombra**: `paint-order: stroke fill`, `-webkit-text-stroke: 8px #000000` + `text-shadow: 0 6px 14px rgba(0, 0, 0, 0.85)` (garante leitura sobre qualquer gameplay clara ou escura).
- **Quantidade por bloco**: **2 a 4 palavras** por vez (máximo 2 linhas curtas; nunca blocos longos).
- **Destaque de palavra-chave**: colorir apenas **1 palavra-chave por frase** (números, nomes de jogos, *"GRÁTIS"*, *"NUNCA"*, *"MELHOR"*) usando Amarelo `#FFE600`, Vermelho `#FF2A2A`, **Ciano Elétrico da Marca `#0DDCFB`** ou Verde `#22C55E`, com leve *scale pop* (`1.0 → 1.12 → 1.0`, `140ms`).
- **Posicionamento & Safe Areas (1080×1920)**:
  - **Modo Lista (`ref-06`)**: `y = 72% – 76%` (acima da barra de progresso e da logo de marca d'água, respeitando margem inferior `>= 340px`).
  - **Modo Dinâmico (`ref-02`/`ref-04`)**: `y = 54% – 62%` (centro-baixo, máxima retenção ocular).
  - **Margens seguras obrigatórias** (para não colidir com a UI do TikTok/Reels/Shorts): `top >= 180px`, `bottom >= 300px`, `left >= 72px`, `right >= 150px` (coluna de ícones à direita).

---

## 5. Identidade Visual, Paleta Oficial e Uso das Logos

Identidade extraída diretamente dos arquivos oficiais em `logo/` (**estética Motorsport / Racing Gaming**: Porsche azul em curva de pista quadriculada, linhas de velocidade ciano e tipografia tech/racing).

### Paleta Oficial da Marca + Cores Funcionais

| Token | Hex | Função | Origem |
| --- | --- | --- | --- |
| `--color-brand` | `#0DDCFB` | **Primária da Marca (Electric Racing Cyan)** — destaque de marca sobre gameplay/escuro, barra de progresso, badges | `logo-para-fundo-escuro.png` (`GAMES` & linhas) |
| `--color-brand-cyan-mid` | `#18C2E3` | Ciano intermediário — detalhes, bordas luminosas e acentos | `logo-para-fundo-escuro.png` |
| `--color-brand-secondary` | `#0976DB` | **Secundária da Marca (Cobalt Racing Blue)** — fim do gradiente oficial, primária sobre fundo claro | `logo-para-fundo-claro.png` (`GAMES` & carro) |
| `--color-brand-royal` | `#1B4785` | Royal Blue — meio-tom para fundos e cards escuros | `logo-para-fundo-escuro.png` |
| `--color-brand-navy` | `#0D1C2F` | **Midnight Navy** — tipografia em fundos claros (`#0D1C2D`) e base de cards escuros | Ambas as logos |
| `--color-brand-navy-deep` | `#0B1727` | **Ultra-Deep Navy** — fundo escuro oficial (`--bg-dark`) e scrim inferior | `logo-para-fundo-escuro.png` |
| `--color-brand-silver` | `#ABC0DA` | Prata metálico — trilho da barra de progresso, bordas sutis de box-art | `logo-para-fundo-claro.png` |
| `--brand-gradient` | `#0DDCFB → #0976DB` | Gradiente oficial para barra de progresso, pílulas CTA e bordas de destaque | Combinação das duas logos |
| `--color-text` | `#FFFFFF` | Legenda padrão e texto sobre gameplay/escuro | Todas as refs + logo escura |
| `--color-stroke` | `#000000` | Contorno de legenda (`8px`) para máxima legibilidade | Refs `02`, `04`, `06` |
| `--color-highlight` | `#FFE600` | Palavra-chave principal, números, *"GRÁTIS"* | Refs `01`, `02`, `04` |
| `--color-danger` | `#FF2A2A` | Urgência (*"7 DIAS"*), alertas, dor, ênfase forte | Refs `01`, `02`, `04` |
| `--color-success` | `#22C55E` | Preço riscado / gratuito / pontos positivos | Ref `04` |
| `--bg-paper` | `#F2F5F9` | Fundo claro/papel frio para cutaways/memes com `logo-light-bg.png` | Ref `02` + harmonização marca |

### Regras Obrigatórias de Uso das Logos (Assets Otimizados)

Os originais em `logo/` (`2048×2048`, 4,7–6,6 MB) são **somente leitura**. Em composições HyperFrames e FFmpeg, usar **sempre** as versões recortadas e otimizadas em `padrao-edicao/assets/`:

| Asset otimizado | Dimensões | Quando usar | Regras de exibição |
| --- | --- | --- | --- |
| `padrao-edicao/assets/logo-dark-bg.png` | `640×536` | Sobre **gameplay**, fundos escuros (`#0B1727` / `#0D1C2F`), end-cards e CTA animado de seguir | Largura `220px` (CTA) ou `420px` (card). Aplicar `drop-shadow(0 12px 28px rgba(0,0,0,0.72))`. **Nunca** usar em fundo claro (o texto `PSETTE` é branco). |
| `padrao-edicao/assets/logo-light-bg.png` | `640×540` | Sobre **cutaways claros/papel** (`#F2F5F9` / `#FFFFFF`) | Largura `220px–420px`. Aplicar sombra sutil `drop-shadow(0 8px 18px rgba(13,28,45,0.16))`. **Nunca** usar em fundo escuro (o texto `PSETTE` é `#0D1C2D`). |
| `padrao-edicao/assets/logo-watermark.png` | `260×218` | **Marca d'água fixa** no rodapé (Modo Lista e Modo Dinâmico) | Largura `168px`, `opacity: 0.94`, centralizada em `bottom: 118px` (abaixo da barra de progresso em `bottom: 265px`), com `drop-shadow(0 4px 14px rgba(11,23,39,0.92))`. |

- **Proporção e respiro**: nunca distorcer a proporção (`~1.19:1`) e manter área de respiro mínima de `24px` ao redor da logo.

### Tratamento de Gameplay e Grading
- **Gameplay 16:9 em tela 9:16**:
  - *Preferência*: crop central inteligente (`scale` + `pan` mantendo ação/personagem no centro) como em `ref-02`, `ref-04`, `ref-06`.
  - *Alternativa split/blur (`ref-01`)*: quando o HUD ou enquadramento 16:9 não pode ser cortado, usar a própria gameplay borrada (`blur(28px) brightness(0.45)`) preenchendo o fundo vertical.
- **Contraste/Legibilidade**: aplicar gradiente sutil em **Midnight Navy** na zona inferior (`linear-gradient(to top, rgba(11,23,39,0.78) 0%, transparent 44%)`) para destacar legendas, barra de progresso e a logo de marca d'água sem escurecer a ação central do jogo.
- **Estilo Edit/Showcase (`ref-03`)**: contraste `+10%`, saturação `+12%`, vinheta leve (`rgba(11,23,39,0.38)`).

---

## 6. Transições e Movimentos (GSAP / HyperFrames)

### Catálogo de Transições
| Transição | Duração | Curva GSAP | Quando usar |
| --- | --- | --- | --- |
| **Hard Cut (Corte Seco)** | `0ms` (1 frame) | — | 80% dos cortes de gameplay no corpo (ritmo limpo e profissional) |
| **Zoom Punch-In** | `180ms – 240ms` | `power3.out` | Ênfase em frase importante (`scale: 1.0 → 1.08`) ou troca rápida de tópico |
| **Whip Pan / Slide + Blur** | `200ms – 280ms` | `power4.inOut` | Troca de um jogo para o próximo na lista (`translateX` + `blur(12px)`) |
| **White Flash (Beat Hit)** | `120ms – 160ms` | `power2.out` | Clímax, troca de cena no beat da música (`ref-03`) ou revelação épica |
| **J-Cut / L-Cut (Áudio)** | `150ms – 300ms` | — | Antecipar o início da próxima frase/SFX antes do corte visual para fluidez |

### Movimentos de Elementos (Motion Design)
- **Entrada de Capa / Box-Art**: `fromTo({ scale: 0.72, y: 40, opacity: 0 }, { scale: 1, y: 0, opacity: 1, duration: 0.32, ease: "back.out(1.7)" })`; saída em `0.20s` com `power2.in`.
- **Leque de Capas (Hook Lista)**: `stagger: 0.14s`, cada carta sobe de `y: 120, scale: 0.8` para ângulos `[-16°, -8°, 0°, 8°, 16°]` com `back.out(1.5)`.
- **Stack Cinético (Hook Dinâmico)**: cada palavra entra em `0.16s` (`scale: 1.25 → 1.0`, `opacity: 0 → 1`, `ease: "power4.out"`) exatamente no timestamp da palavra no Whisper.
- **Legenda Padrão**: troca limpa com micro-pop (`scale: 0.92 → 1.0`, `0.10s`, `ease: "power2.out"`).
- **Câmera em Gameplay Estática**: zoom lento contínuo (`scale: 1.0 → 1.05` ao longo do clipe, `ease: "none"`) para nunca deixar a imagem parada.
- **Barra de Progresso (`ref-06`)**: linha horizontal contínua (`height: 8px`, gradiente oficial `#0DDCFB → #0976DB` com trilho `rgba(171,192,218,0.24)`) preenchendo de `0%` a `100%` da duração total em `bottom: 265px`, com a logo otimizada `padrao-edicao/assets/logo-watermark.png` (`.psg-logo-watermark`, `168px`) centralizada logo abaixo em `bottom: 118px`.

---

## 7. Design Sonoro, Narração e Mixagem

### Alvos de Loudness e Mix
- **Loudness Integrado (Saída Final)**: **`-14.0 LUFS`** (`± 1.0 LU`), **True Peak `<= -1.0 dBTP`** (otimizado para Reels/TikTok/Shorts; evita o clipping `+1.9 dBFS` da `ref-02` e o volume baixo `-19.3 LUFS` da `ref-01`).
- **Locução / EdgeTTS**:
  - Ritmo alvo: **`175 – 205 WPM`** (equilíbrio entre a clareza de `172–182 WPM` das refs 01/04/06 e a energia de `232 WPM` da ref 02).
  - Voz padrão EdgeTTS: `pt-BR-AntonioNeural` com `--rate=+12%` (Modo Lista) ou `--rate=+18%` (Modo Dinâmico).
  - Remover silêncios mortos maiores que `220ms` entre frases (`silenceremove` ou corte na timeline).
  - Nível alvo da voz: `-14 LUFS` (protagonista absoluta do mix).
- **Trilha Sonora (BGM)**:
  - Estilo: **Synth/Eletrônico leve ou Lo-Fi Gamer ritmado** (`105–128 BPM`) para Listas/Notícias; **Trap-lite / Orquestral enérgico** para Dicas; **Synthwave / Phonk / Pop-cinemático** para Edits.
  - Volume com *ducking*: **`-20 dB` a `-18 dB` abaixo da voz** durante a fala; pode subir `+4 dB` em pausas de `>0.8s` ou no gancho musical final.
  - *Music drop*: cortar a música por `0,4s – 0,8s` em frases irônicas/punchlines (`ref-01` / `ref-02`) para máximo impacto cômico ou dramático.
- **Efeitos Sonoros (SFX)**:
  - Nível relativo: **`-12 dB` a `-8 dB`** (audíveis e táteis, nunca cobrindo consoantes da fala).
  - Regra de moderação: no máximo 1 SFX por evento visual relevante; evitar sobrepor 2 SFX no mesmo instante.
  - Detalhes completos e nomes de arquivo no guia [sfx-biblioteca-checklist.md](./sfx-biblioteca-checklist.md).
