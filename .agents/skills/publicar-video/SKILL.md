---
name: publicar-video
description: Valida, prepara metadados e publica vídeos prontos de finalizados/ no YouTube Shorts, TikTok e Instagram Reels via Postiz com aprovação humana obrigatória.
---

# Skill: Publicação Multiplataforma — PSetteGames

Use esta skill sempre que o usuário pedir para publicar, agendar, enviar rascunho ou verificar o status de publicação dos vídeos de `C:\dev\PSetteGames\finalizados\`.

## Regras de Segurança (Obrigatório)
1. **Nunca publique diretamente em modo `--live` sem aprovação explícita do usuário.**
2. **Sempre valide o vídeo antes de enviar** (`publish prepare`) — respeitando o padrão PSetteGames (`1080×1920`, `H.264 + AAC`, `-14 LUFS`, sem erros de duração).
3. **Nunca exponha ou imprima valores de `POSTIZ_API_KEY` ou segredos do `.env`.**

## Procedimento Passo a Passo

### Passo 1 — Inspecionar fila e histórico
Execute:
```powershell
C:\dev\PSetteGames\.venv\Scripts\publish.cmd status
```
Identifique quais arquivos `.mp4` em `finalizados/` ainda não foram publicados.

### Passo 2 — Preparar e revisar metadados
Para o vídeo escolhido, execute:
```powershell
C:\dev\PSetteGames\.venv\Scripts\publish.cmd prepare finalizados\<arquivo>.mp4
```
Leia o arquivo gerado `finalizados\<arquivo>.publish.json`, refine título/descrição/legendas/hashtags se necessário para maximizar retenção gamer em português (`pt-BR`) e apresente ao usuário um resumo claro contendo:
- Arquivo, resolução, duração e loudness;
- Título/descrição/visibilidade do **YouTube Shorts**;
- Legenda/hashtags/modo do **TikTok**;
- Legenda/hashtags do **Instagram Reels**;
- Modo de envio sugerido (`--draft` rascunho seguro, `--live --schedule <ISO>` ou `--live` imediato).

### Passo 3 — Aguardar aprovação e executar
**Somente após o usuário aprovar explicitamente** os textos, plataformas e modo de envio:
- Para rascunho seguro:
  ```powershell
  C:\dev\PSetteGames\.venv\Scripts\publish.cmd run finalizados\<arquivo>.mp4 --platforms youtube,tiktok,instagram --draft
  ```
- Para publicação/agendamento real aprovado:
  ```powershell
  C:\dev\PSetteGames\.venv\Scripts\publish.cmd run finalizados\<arquivo>.mp4 --platforms youtube,tiktok,instagram --live --yes [--schedule "<ISO-8601-UTC>"]
  ```

### Passo 4 — Confirmar resultado
Mostre ao usuário o status por plataforma (`post_id`, URL retornada se houver) e lembre que o histórico ficou salvo em `publisher/state.db` contra envios duplicados.
