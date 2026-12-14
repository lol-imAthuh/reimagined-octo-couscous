# Modelos de personagem

Coloque aqui os arquivos `.glb` (recomendado) ou `.gltf`.

## Nome esperado pelo cliente
- `player.glb` — modelo padrão de todos os jogadores

## Opcional (por papel de RP)
- `cientista.glb`
- `sabotador.glb`
- `visitante.glb`

Se um arquivo por papel não existir, o cliente usa `player.glb`.
Se `player.glb` também não existir, o cliente desenha um cubo (fallback).

## Requisitos do modelo
- Formato: GLB (binário, single file) — mais leve e simples
- Tamanho: < 2 MB por modelo (idealmente < 500 KB)
- Altura: ~1.8 unidades (o cliente escala automaticamente)
- Animações (opcional): nomes contendo "idle", "walk", "run"
  (case-insensitive; o cliente procura por substring)
- Esqueleto: opcional — se não tiver, o modelo fica estático

## Onde baixar (grátis)
- Mixamo (Adobe): https://www.mixamo.com — personagens + animações, export GLB
- Quaternius: https://quaternius.com — low-poly, ótimo para notebook fraco
- Kenney: https://kenney.nl/assets — packs de personagens low-poly
- Sketchfab (filtrar por CC0 / free): https://sketchfab.com