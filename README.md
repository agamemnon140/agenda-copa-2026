# Agenda · Copa do Mundo FIFA 2026

Agenda dos 104 jogos da Copa de 2026 numa página só, pensada para o celular:
<https://agamemnon140.github.io/agenda-copa-2026/>

- Cada bloco ocupa a duração do jogo: 2 h na fase de grupos, 3 h no mata-mata.
- Horário de Brasília ou da Holanda, botão "Só jogos do Brasil", navegação por janela de dias e
  zoom (A−/A+). Fuso e zoom ficam salvos no navegador (`localStorage`).
- Tocar num jogo mostra os times e a cidade.
- Instalável: `manifest.webmanifest` e ícones (`icon-192.png`, `icon-512.png`,
  `apple-touch-icon.png`).

É um arquivo único (`index.html`, com dados, estilo e código), sem build. A única dependência
externa são as fontes do Google Fonts.

## Estado

A Copa terminou em 19/07/2026 e a página ficou como arquivo. Estão gravados os placares dos 72
jogos da fase de grupos (`SCORES`) e os times dos 32 jogos do mata-mata, até a final
(`KO_TEAMS`). A página não guarda placares do mata-mata.

O agendamento do workflow foi desligado em 01/01/2027; o disparo manual continua disponível.

## Como os placares eram atualizados

O workflow `.github/workflows/update-scores.yml` rodava todo dia em junho e julho de 2026:

1. `scripts/gen-fixtures.js` regenera `data/fixtures.json` a partir dos dados embutidos no
   `index.html`.
2. `scripts/fetch-scores.js` lista os jogos de grupo já encerrados e sem placar
   (`pending-scores.js`), pede cada placar ao Claude pela API da Anthropic, com busca na web, e
   grava no `index.html` (`apply-score.js`).
3. `scripts/fetch-ko-teams.js` faz o mesmo para as vagas do mata-mata já decididas e ainda sem
   time (`pending-ko.js`, `apply-ko-team.js`).
4. Se o `index.html` mudou, o workflow faz o commit e o GitHub Pages republica.

Sem nada pendente, os scripts encerram sem chamar a API. O workflow usa o segredo
`ANTHROPIC_API_KEY` do repositório.

`scripts/update-scores-task.md` descreve a mesma tarefa como roteiro para um agente.

## Ícone

`generate_logo.js` gera o `icon.svg`; `make_png.js` gera as páginas usadas para exportar os PNGs
em 512, 192 e 180 px.
