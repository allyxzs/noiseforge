# 🌊 NoiseForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/noiseforge/actions/workflows/ci.yml/badge.svg)

**Gerador de ruído procedural e texturas para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça de mundo procedural da família Forge — seis algoritmos (**value noise**, **Perlin**, **Simplex 2D**, **Worley/celular F1**, **Worley F2−F1** e **ruído branco**) com **fBm** de até 10 oitavas, **domain warping**, modo **tileable sem costura**, **paleta editável por paradas**, presets de **terreno, nuvens, mármore, ilha, caverna e madeira**, estatísticas com histograma, comparação de duas seeds e exportação em **PNG**, **heightmap**, **JSON** e **snippet JS** pronto para colar no seu jogo.

👉 **Use agora:** https://allyxzs.github.io/noiseforge/

![Demonstração: preset de terreno com seed 42, nuvens, mármore com paleta lava e ilha com queda radial nas bordas](assets/demo.gif)

## Capturas

![Editor do NoiseForge aberto no preset de terreno seed 42, com conjunto de parâmetros, presets de uso e a textura de terreno gerada](assets/print-editor.png)

![Presets de uso e controles de algoritmo, seed, escala, oitavas, lacunaridade, ganho, contraste, brilho e domain warping, ao lado da textura com estatísticas e histograma](assets/print-presets.png)

![Paleta por paradas editável e comparação lado a lado das seeds 42 e 43 com estatísticas resumidas, mais as exportações em PNG, heightmap e snippet JS](assets/print-comparacao.png)

## Como usar

1. **Comece pelo exemplo** — a página abre no **preset de terreno, seed 42** (genérico, para brincar sem medo): Perlin com fBm, tileable, paleta de terreno. Guarde conjuntos na **biblioteca** e exporte/importe em JSON; tudo fica salvo automaticamente no navegador.
2. **Escolha um preset de uso** 🎛️ — **terreno** (heightmap), **nuvens**, **mármore** (seno + turbulência), **ilha** (queda radial nas bordas), **caverna** (limiar → 2 cores) e **madeira** (anéis). Cada um configura algoritmo, parâmetros, paleta e transformação de uma vez; o terreno também volta para a seed 42 e o tamanho 256.
3. **Ajuste os parâmetros** — algoritmo, **seed** (com botão de seed aleatória 🎲), **escala** em ciclos no canvas, **oitavas**, **lacunaridade**, **ganho/persistência**, **contraste**, **offset/brilho**, **domain warping**, **limiar** da caverna, tamanho do canvas (128/256/512), **tileable** e **inversão** — sliders e números sincronizados, renderizando na hora.
4. **Edite a paleta** 🎨 — paradas com posição (0–1) e cor, adicionar/remover/editar, com prévia em gradiente. Presets de paleta: **cinza, terreno, lava, gelo, nuvens e mapa antigo**.
5. **Confira as estatísticas** 📊 — média, desvio-padrão, mínimo, máximo e cores distintas, com **histograma** de 16 faixas. Na **comparação de seeds**, o mesmo conjunto renderiza lado a lado com a seed A e a seed B.
6. **Exporte** ⬇ — **PNG da textura**, **heightmap em tons de cinza** (para importar como mapa de altura), **JSON dos parâmetros** e o **snippet JS** da função do algoritmo atual, autossuficiente e com seed, pronto para copiar.

## As regras do modelo, sem mistério

- **Determinismo por seed:** o mesmo conjunto de parâmetros e seed gera sempre a mesma textura, pixel a pixel (hash inteiro determinístico; sem `Math.random` no caminho de renderização).
- **fBm (fractional Brownian motion):** o valor é a média ponderada das oitavas — `v = Σ ampᵢ · ruído(u·freqᵢ, v·freqᵢ) / Σ ampᵢ`, com `freq₀ = escala`, `freqᵢ₊₁ = freqᵢ · lacunaridade` e `ampᵢ₊₁ = ampᵢ · ganho`. Mais oitavas = mais detalhe fino.
- **Algoritmos (uma oitava, saída 0–1):** *value* interpola valores aleatórios da grade com fade suave; *Perlin* interpola produtos escalares de gradientes da grade; *Simplex* usa a grade triangular clássica com permutação embaralhada pela seed; *Worley F1* é `clamp(1 − F1)` e *F2−F1* é `clamp(1,8 · (F2 − F1))`, onde F1/F2 são as distâncias aos dois pontos de recurso mais próximos (F2−F1 é 0 nas bordas das células e alto no centro); *branco* é hash por pixel — escala e oitavas não se aplicam a ele.
- **Domain warping:** antes de amostrar, as coordenadas são distorcidas por outro ruído: `u' = u + warp · 0,10 · (2·qx − 1)` (idem `v'`), com `qx/qy` de um value noise de seeds derivadas. Warp 0 desliga.
- **Tileable sem costura:** com o tileable ligado, a frequência de cada oitava é **arredondada para inteiro** e a grade é embrulhada módulo esse período (value/Perlin/Worley); o branco usa coordenadas módulo tamanho; o **Simplex** usa crossfade toroidal de 4 cópias deslocadas de um período. Resultado: as bordas opostas saem **idênticas** e a textura repete sem costura — inclusive com warp ligado.
- **Transformações** (aplicadas ao valor normalizado `v`, com `u/w` = posição 0–1 no canvas, antes de contraste/brilho/inversão e da paleta): *mármore* `0,5 + 0,5·sen(2π·(3u + 2,5·(v − 0,5)))`; *ilha* `clamp(v − 0,9·d²)`, com `d² = ((u−0,5)² + (w−0,5)²)/0,5` (0 no centro, 1 nos cantos); *caverna* `v < limiar ? 0 : 1` (exatamente 2 cores); *madeira* `0,5 + 0,5·sen(2π·(10·r + 2·(v − 0,5)))`, com `r` = distância ao centro. Depois: `clamp((v − 0,5)·contraste + 0,5 + offset)`, e inversão troca `v` por `1 − v`.
- **Paleta:** interpolação linear em RGB entre paradas; exatamente na posição de uma parada, a cor é a da parada. Abaixo da primeira parada vale a primeira cor; acima da última, a última.
- **Estatísticas e histograma** são calculados sobre os valores finais 0–1 (pós-transformação/contraste/inversão, antes da paleta); o histograma tem 16 faixas e soma o total de pixels.

## Limites honestos

- **2D apenas:** é um gerador de texturas/heightmaps 2D — não há ruído 3D/4D, animação temporal nem normais derivadas do heightmap.
- **PNG via canvas do navegador:** a exportação usa o canvas da página (128, 256 ou 512 px); não há exportação em outros formatos de imagem nem em resoluções maiores.
- **Simplex tileable via crossfade** pode suavizar levemente as bordas (é a técnica clássica de mistura toroidal); value/Perlin/Worley/branco repetem de forma exata pela grade embrulhada. Transformações radiais (ilha/madeira) e o mármore quebram a repetição por natureza, mesmo com tileable ligado.
- **JSON próprio:** o export/import usa o formato do NoiseForge (`{app: "noiseforge", version, name, params, palette}`), validado na importação (outro app, não-JSON, algoritmo inválido, paleta com menos de 2 paradas ou posição fora de 0–1 e parâmetro fora da faixa são recusados com mensagem clara, sem trocar o estado atual). **Não é** formato de Godot, Unity ou de nenhuma engine.
- **localStorage:** conjunto, biblioteca e autosave vivem naquele navegador — limpar os dados do site apaga tudo. Exporte o que for importante.
- O exemplo inicial (terreno, seed 42) é **genérico**: um conjunto inventado para demonstrar a ferramenta, não é o mapa oficial de nenhum jogo.

## Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências — abra no navegador e pronto. A verificação headless (`verify.py`, Playwright) cobre preset terreno seed 42 com estatísticas de referência, determinismo por seed (re-render e reload), tileable sem costura nos 6 algoritmos (e com warp), fBm com mais detalhe em 8 oitavas, Worley F2−F1 em 0–1 com padrão celular, paleta exata nas paradas e interpolação linear, ilha com borda abaixo do centro, caverna com exatamente 2 cores, mármore/madeira/nuvens, warp e inversão, PNG e heightmap válidos (assinatura, dimensões, tons de cinza), JSON round-trip com 6 rejeições, biblioteca, autosave, estatísticas e histograma conferidos, comparação de seeds, snippet JS válido e determinístico dos 6 algoritmos, UI e responsivo a 390px — **57/57 checks**.
