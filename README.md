# Geogeniet

Ett geometrispel för förskolan och lågstadiet. Barnet hjälper roboten Geo att bygga bilder genom
att dra former – cirklar, trianglar, sexhörningar, stjärnor och fler – till rätt plats, nivå för
nivå. Tränar former, färger och rumsuppfattning.

**Spela:** https://geogeniet.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![Geogeniet](public/kort.png)

Började som ett Google AI Studio-projekt och körs nu fristående.

## Vad du kan göra

- **37 nivåer** på en karta, från Starten och Trianglar till Raketen, Slottet och Ankaret.
  Nivåerna låses upp med stjärnor.
- **Dra och släpp** formerna med fingret eller musen; de fastnar när de hamnar rätt.
- **Ledtråd**: visar var en form ska ligga (ny ledtråd efter fem sekunder).
- **Stjärnor**: tre stjärnor första gången en nivå klaras.
- **Utmaningsläge** med nedräkning (fem sekunder per form plus 15) och en bonusstjärna om du
  hinner.
- **Klistermärkesbok**: sex klistermärken som låses upp vid 5, 15, 30, 45, 60 och 75 stjärnor.
- **Information för pedagoger och föräldrar** i en egen ruta.
- Ljudeffekter skapas i webbläsaren (Web Audio) och kan stängas av.

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver på port 3000
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t geogeniet .
docker run --rm -p 8080:8080 geogeniet
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen inloggning, inga kakor, ingen analys, inga AI-tjänster.
- Inga anrop till externa servrar. Typsnittet Fredoka ligger i `public/fonts/`.
- Framsteg (stjärnor, klarade nivåer, utmaningsläge) sparas i `localStorage` under
  `geogeniet-save-v1`, och att introt är visat under `geogeniet-intro-seen-v1`.

## Struktur

```
App.tsx                      spelläge, stjärnor, vinstruta, sparning
constants.ts                 nivåer och klistermärken
audio.ts                     ljudeffekter och bakgrundsmusik
components/LevelMap.tsx      nivåkartan, ljud av/på, utmaningsläge
components/GameBoard.tsx     dra och släpp, ledtråd, nedräkning
components/ShapeRender.tsx   ritar formerna som SVG
components/StickerBook.tsx   klistermärkesboken
components/InfoModal.tsx     information för vuxna
components/IntroScreen.tsx   intro med Geo
deploy/nginx.conf            nginx-konfiguration
```

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://geogeniet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/60377055-1714-483d-8d10-012723f15a2f

> En geometriresa, utvecklande med former och figurer - dra och släpp!

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
