# Changelog — NoiseForge

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.
O formato segue, de forma simplificada, a ideia do Keep a Changelog e do
versionamento semântico. A versão atual é a indicada no README.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar por teclado (`:focus-visible`) em botões, campos,
  seletores, áreas de texto, links e elementos focáveis, com contorno na cor
  de destaque do tema. Antes, a folha de estilos não definia nenhum estilo
  de foco.

## [1.0.0]

### Adicionado

- Gerador de ruído procedural e texturas para jogos em arquivo único
  (`index.html`), zero dependências, em pt-BR, direto no navegador.
- Seis algoritmos: value noise, Perlin, Simplex 2D, Worley/celular F1,
  Worley F2−F1 e ruído branco, com fBm de até 10 oitavas, domain warping e
  modo tileable sem costura.
- Presets de uso (terreno, nuvens, mármore, ilha, caverna e madeira),
  começando pelo preset de terreno com seed 42.
- Parâmetros ajustáveis (seed, escala, oitavas, lacunaridade, ganho,
  contraste, brilho/offset, domain warping, limiar, tamanho do canvas
  128/256/512, tileable e inversão) com sliders e números sincronizados.
- Paleta editável por paradas (posição 0–1 e cor), com presets cinza,
  terreno, lava, gelo, nuvens e mapa antigo.
- Estatísticas (média, desvio-padrão, mínimo, máximo e cores distintas),
  histograma de 16 faixas e comparação de duas seeds lado a lado.
- Exportação em PNG da textura, heightmap em tons de cinza, JSON dos
  parâmetros e snippet JS autossuficiente do algoritmo atual.
- Biblioteca de conjuntos, export/import em JSON próprio validado e
  autosave no navegador (localStorage).
- Verificação headless com `verify.py` (57/57 checks no README).

### Limites conhecidos

- Apenas 2D: sem ruído 3D/4D, animação temporal nem normais derivadas.
- Exportação PNG limitada aos tamanhos do canvas (128, 256 ou 512 px).
- O JSON é formato próprio do NoiseForge, não de Godot, Unity ou outra
  engine; conjuntos e biblioteca vivem no localStorage daquele navegador.
