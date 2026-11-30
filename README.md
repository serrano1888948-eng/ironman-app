# Projeto LS · Road to Iron Man

App (PWA) com o plano de treino do Projeto LS: meia da Maratona do Rio (30/05/2027), triathlon olímpico em 2027 e IRONMAN 70.3 em 2028.

## Como funciona

- **`plan.json`**: o plano inteiro (dia a dia de 30/11/2026 a 30/05/2027, biblioteca de treinos de bike do MyWhoosh, musculação, zonas, regras e marcos). Ajustes de treino mexem só neste arquivo.
- **`index.html`**: lê o `plan.json` e mostra:
  - **Hoje**: treinos do dia e da semana, com os watts da bike calculados pelo FTP.
  - **Bike**: FTP (editável no app), zonas e biblioteca de treinos.
  - **Treinos**: Legs, Upper A e Upper B (carga por sensação, RIR).
  - **Strava**: últimas atividades; o app marca ✅ nos treinos do plano já feitos.
  - **Mapa**: marcos até o 70.3.
- **`sw.js`**: rede primeiro, cache como reserva offline.
- **Strava**: via Cloudflare Worker `strava-proxy`.

## Stack

HTML + CSS + JavaScript puro · PWA · GitHub Pages · Strava API (Cloudflare Worker).
