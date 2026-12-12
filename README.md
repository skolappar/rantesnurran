# Räntesnurran

Räntesnurran is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://rantesnurran.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/rantesnurran

> Utmaning i matte för dig som vill mer: ränta på ränta, sparande, lån och effektiv ränta, inflation, köpkraft och förändringsfaktor. Åk 7–9.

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

## About this app

Utmaning i matte för dig som vill mer: ränta på ränta, sparande, lån och effektiv ränta, inflation, köpkraft och förändringsfaktor. Åk 7–9.

![Räntesnurran](https://www.skolappar.org/images/a08fdf5358c30520f86ef97b19415324.png)

**Spela:** https://rantesnurran.skolappar.org · **På Skolappar:** [skolappar.org/app/rantesnurran](https://www.skolappar.org/app/rantesnurran) · öppen källkod (MIT)

## Om appen

Räntesnurran är en klurig app i privatekonomi för elever i åk 7–9 som vill ha en utmaning och tycker att vanliga procentuppgifter är för lätta. Varje station börjar med en modell att utforska: ett sparkonto, en procentkedja, ett lån, eller ett konto som jämförs med stigande priser. Eleven gissar först, och sedan visar modellen svaret. Därefter kommer uppgifter som klättrar från åk 7-nivå till Kluring, med ledtrådar i tre steg och en förklaring av varför efter varje svar. Eleven räknar ränta på ränta, procent i flera steg och förändringsfaktor, ränta och amortering på lån, effektiv ränta, inflation, köpkraft, realränta och reallön. Det finns också öppna utmaningar med flera vägar till svaret, till exempel att bli miljonär med så liten månadssparande som möjligt. Appen tränar procent och förändringsfaktor, exponentiell tillväxt som funktion och graf, matematiska modeller och hushållens och bankernas ekonomi (Lgr22). Den fungerar utan konto och utan reklam.

## Läroplanen

Räntesnurran följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Samband och förändring:** Procent och förändringsfaktor för att uttrycka förändring samt beräkningar med procent i vardagliga situationer och inom olika ämnesområden. (MA.7-9.5.3)
- **Matematik, åk 7–9 – Samband och förändring:** Funktioner och hur de används för att beskriva samband och förändring samt undersöka förändringstakt. Hur funktioner uttrycks i form av grafer, tabeller och funktionsuttryck. (MA.7-9.5.5)
- **Matematik, åk 7–9 – Problemlösning:** Enkla matematiska modeller och hur de kan användas i olika situationer. (MA.7-9.6.3)
- **Samhällskunskap, åk 7–9 – Samhällsresurser och fördelning:** Hur hushållens, företagens, bankernas och det offentligas ekonomi hänger samman. Orsaker till förändringar i samhällsekonomin och vilka effekter de kan få. (SH.7-9.2.1)

## Om Skolappar

Räntesnurran är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Räntesnurran körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Stations

Each station starts with a live model to explore and a prediction, shows a worked example, then six tasks
that climb from Nivå 1 (åk 7) to **Kluring** (gymnasiet). Two misses lower the level; hints come in three
steps (nudge, method, worked step); solving without hints gives an extra star; missed tasks come back once.

1. **Ränta på ränta** – savings model (start sum, deposit per year, rate, years; compare with simple interest).
2. **Procentkedjan** – a chain of change factors; reverse percentages; open goals with several routes.
3. **Lånet** – straight amortisation, yearly fee, effective rate (computed as the internal rate of return).
4. **Köpkraften** – an account against rising prices: real interest, real wage, doubling of prices.
5. **Sparplanen** – open challenges in the savings model (any setting that meets the goal is right; other routes are shown).
6. **Blandad utmaning** – eight mixed tasks.

## Simplifications (also in the teacher view)

Deposits are made at the start of each year and interest is added once a year. Loans have one payment a
year. All amounts in tasks are invented examples. The one real-world fact used: the Riksbank's inflation
target is 2 % a year.

## Files

`app.js` content (task generators, models, engine), `core.js` the starter's engine (unchanged),
`index.html`, `style.css`, `icon.svg`, `manifest.webmanifest`, `curriculum.json`, `card.png`.
Play data via `window.skolappar?.event(...)`: `round_start`, `level`, `hint`, `round_done`, `sound_off`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
