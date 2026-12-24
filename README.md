# Máximo rendimiento y tecnología en el deporte

Material de estudo pessoal da especialização da Escuela Universitaria Real Madrid · Universidad Europea (Coursera). Cobre o Curso 3, *Análisis de fútbol aplicado*, e o Curso 4, *Futuro de los datos y la tecnología*.

- **Inicio**: números, destaques e os 12 módulos (7 do Curso 3, 5 do Curso 4).
- **Módulos**: o material de bolso; no computador, o laboratório do módulo fica fixo ao lado; no celular, abre em tela cheia.
- **Practicar**: 12 laboratórios interativos (fases, PPDA, xG, packing/xT, radar, Monte Carlo, amostra, caso Inter, checklist, cone de visão, viés da pergunta, carga aguda × crônica).
- **Apresentar**: 15 telas que contam a especialização, uma por vez, com botões, setas do teclado ou deslizar o dedo.
- **Repasar**: 120 cartões com "Já sei / Repasar de novo"; o progresso fica salvo no aparelho.

Duas páginas ligadas entre si: o **Curso** (`index.html`), para estudar na ordem das aulas, e o **Manual do scout** (`manual.html`), para usar no trabalho.

Instalável como app (PWA) e funciona offline depois da primeira visita, pelo GitHub Pages:
https://2zwrmjr67t-pixel.github.io/UniversidadEuropea/

Material pessoal. Não é publicação da Universidad Europea nem da Escuela Universitaria Real Madrid.

## Estrutura

| Arquivo | Função |
|---|---|
| `index.html` | O app inteiro: material, laboratórios e cartões |
| `manual.html` | Manual do scout: roteiros, ficha, capítulos, dicionário, treino e os 12 laboratórios |
| `manifest.webmanifest` | Instalação como app no celular |
| `sw.js` | Modo offline (cache) |
| `icon-*.png`, `favicon-*.png`, `apple-touch-icon.png` | Ícones |

## Versões

- **v6 · 24/12/2026** — Manual do scout em `manual.html`, ao lado do Curso: organizado por tarefa (Usar, Ler, Consultar, Treinar). Traz 8 roteiros, ficha de observação, 10 capítulos, dicionário com busca, 10 situações de decisão e revisão espaçada. Corrige o caso Inter (18º, rebaixado), TacticAI, AlphaZero, carga aguda/crônica, lateral e a fonte da orientação corporal. As correções valem só no Manual; o Curso mantém o texto da v5.1 e o modo Apresentar.
- **v5.1 · 08/12/2026** — Marcas de certeza corrigidas ("Verificado — curso" vira "Não verificado"), revisão com tempo reservado, nacionalidade fora da avaliação técnica, fontes datadas.
- **v5 · 08/12/2026** — Inter 2026 e gol do Leverkusen marcados como aplicações nossas, fora do curso. Curso 4, módulo 4.6 (visão computacional, slides 482–490) e 12 cartões novos: 13 módulos, 132 cartões.
- **v4 · 07/12/2026** — Modo Apresentar: 15 telas sobre a especialização, dentro do mesmo app.
- **v3 · 07/12/2026** — Curso 4: 5 módulos, 3 laboratórios (cone de visão, três relatórios, carga aguda × crônica), +50 cartões.
- **v2 · 03/12/2026** — App unificado: hub da especialização, laboratório ao lado do material, Repasar com progresso, modo offline.
- **v1** — Laboratório e material de bolso do Curso 3 juntos num único `index.html`.
