# Checklist da Biblioteca de SFX e Trilhas — PSetteGames

Organize seus arquivos de áudio em `C:\dev\PSetteGames\assets\audio\` seguindo as categorias abaixo (todas recorrentes nas 5 referências analisadas).

## 1. Estrutura sugerida de pastas

```text
assets/audio/
├── sfx/
│   ├── whoosh/
│   ├── pop/
│   ├── impact/
│   ├── ui-cta/
│   ├── riser/
│   └── meme-accent/
└── bgm/
    ├── lista-leve/
    ├── dinamico-energetico/
    └── edit-cinematico/
```

---

## 2. Catálogo de Efeitos Sonoros (SFX)

| Categoria | Arquivos sugeridos (2–3 variações cada) | Gatilho visual no vídeo | Volume alvo (relativo à voz) | Origem nas Refs |
| --- | --- | --- | --- | --- |
| **Whoosh (Transições)** | `whoosh-fast-01.wav`, `whoosh-soft-02.wav`, `whoosh-swipe-03.wav` | Troca de jogo na lista, entrada de stack cinético, whip pan/slide | `-12 dB` | `01`, `02`, `04`, `06` |
| **Pop / Bloop (Itens & Capas)** | `pop-crisp-01.wav`, `pop-bubble-02.wav`, `card-flip-03.wav` | Cada carta abrindo no **leque de capas** (hook), entrada de box-art, ícones pop-up | `-10 dB` | `01`, `02`, `06` |
| **Impact / Boom (Ênfase)** | `impact-sub-01.wav`, `hit-punch-02.wav` | Frame 1 do hook (Modo Dinâmico), viradas de assunto, preço riscado/"GRÁTIS" | `-8 dB` | `02`, `03`, `04` |
| **UI / CTA (Seguir & Alertas)** | `mouse-click-01.wav`, `notif-ding-02.wav`, `cash-register-03.wav` | Animação do botão *Seguir*, contador de seguidores, menção a valor em R$ / jogo grátis | `-10 dB` | `02`, `04` |
| **Riser / Swoosh (Antecipação)** | `riser-short-1s.wav`, `reverse-cymbal-01.wav` | 0,8s–1,2s antes da revelação do jogo #1 ou clímax de edit | `-14 dB` | `03`, `04` |
| **Meme / Papel / Glitch** | `paper-crinkle-01.wav`, `vinyl-stop-02.wav`, `glitch-short-03.wav` | Cutaway de meme sobre papel amassado, pausa irônica (*music drop*) | `-10 dB` | `01`, `02` |

---

## 3. Trilhas de Fundo (BGM)

| Pasta | Estilo / Vibe | BPM | Volume com Ducking | Uso |
| --- | --- | --- | --- | --- |
| `bgm/lista-leve/` | Eletrônico/synth leve, lo-fi gamer otimista, sem vocal | `105 – 122 BPM` | `-20 dB` abaixo da voz | Modo Lista (`ref-01`, `ref-06`) |
| `bgm/dinamico-energetico/` | Beat trap-lite / percussivo / épico tenso, sem vocal | `118 – 135 BPM` | `-18 dB` abaixo da voz | Modo Dinâmico — Dicas e Alertas (`ref-02`, `ref-04`) |
| `bgm/edit-cinematico/` | Synthwave / phonk / pop eletrônico com drops claros | `115 – 140 BPM` | `-14 LUFS` (protagonista) | Modo Edit/Showcase (`ref-03`) |

---

## 4. Regras Rápidas de Mixagem (FFmpeg / HyperFrames)
1. **Sem colisões**: nunca disparar 2 SFX pesados no mesmo timestamp (`>= 120ms` entre hits, exceto leque rápido de cartas).
2. **Limpeza de frequências**: aplicar *high-pass* (`80 Hz`) na locução e corte leve em `2–4 kHz` (`-2 dB`) na trilha para abrir espaço para a clareza da voz.
3. **Finalização obrigatória**: normalizar a saída final para **`-14.0 LUFS` integrado** e **True Peak `<= -1.0 dBTP`** via FFmpeg `loudnorm=I=-14:TP=-1:LRA=7`.
