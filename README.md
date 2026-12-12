# Kodäventyret

Kodning för de yngsta i tre nivåer: styr en figur, planera vägen och avsluta med blockprogrammering.

![Kodäventyret](public/kort.png)

**Spela:** https://codeadventure.skolappar.org · **På Skolappar:** [skolappar.org/app/codeadventure](https://www.skolappar.org/app/codeadventure) · öppen källkod (MIT)

## Om appen

Första nivån styr karaktär och genererar kod. Andra nivån planerar man vägen vägen i förväg och skriver kod med pilarna. I tredje nivån programmerar men med kodblock!

## Läroplanen

Kodäventyret följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Algebra:** Entydiga stegvisa instruktioner och hur de konstrueras, beskrivs och följs som grund för programmering. Hur symboler används vid stegvisa instruktioner. (MA.1-3.2.4)
- **Teknik, åk 1–3 – Arbetsmetoder för utveckling av tekniska lösningar:** Styrning av föremål med programmering. (TK.1-3.3.3)

## Om Skolappar

Kodäventyret är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Kodäventyret körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Profiler per barn**: flera barn kan dela samma enhet, var och en med namn, hjälte och
  egen progress. Ingen inloggning.
- **Fem hjältar**: mus, prinsessa, bil, katt och robot.
- **Äventyrskarta med 18 banor** i tre lägen:
  - *Guidad* – tryck på pilarna, hjälten går direkt.
  - *Planera* – skriv hela pilkoden först, tryck sedan KÖR.
  - *Mästare* – samla mynt och undvik vatten på vägen hem.
- **Varierade uppdrag**: hämta saker i rätt ordning, välj kortaste vägen, laga kod som saknar
  en pil, har fel pil eller en pil för mycket, och gissa var roboten hamnar.
- **Stjärnor**: upp till tre per bana beroende på hur få steg du använder. Nya banor låses upp
  när du klarar de tidigare.
- **Blockprogrammering**: dra block (START, STOPP, gå upp/ner/vänster/höger, hoppa, upprepa)
  och lägg block inuti en loop.
- Instruktionsbubblor, firande med konfetti och ljudeffekter som kan stängas av.

## Kom igång

```bash
npm install
npm run dev        # utvecklingsserver
npm run build      # produktionsbygge till dist/
npm run build:dev  # bygge i utvecklingsläge
npm run preview    # förhandsgranska bygget
npm run lint       # eslint
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t kodaventyret .
docker run --rm -p 8080:8080 kodaventyret
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen spårning, inga kakor, ingen analys, inget konto, ingen AI, inga nätverksanrop.
- Typsnittet Fredoka ligger i appen (`public/fonts/`). Ljuden skapas i webbläsaren med
  Web Audio – inga ljudfiler hämtas.
- Allt sparas lokalt i `localStorage`:
  - `kodaventyret-profiles` och `kodaventyret-active-profile` – barnens profiler (namn och hjälte)
  - `kodaventyret-progress-<id>` – stjärnor och upplåsta banor per profil
  - `kodaventyret-tutorials-seen-<id>` – vilka instruktioner som redan visats

  Rensa webbläsardata så är det borta.

## Struktur

```
src/
  pages/Index.tsx           startsida: välj eller skapa profil och hjälte
  pages/AdventureMap.tsx    äventyrskartan med alla banor
  pages/GameLevel.tsx       en bana: rutnät, pilar, kod, kör
  pages/ScratchEditor.tsx   blockprogrammering
  components/game/          rutnät, pilknappar, kodvisning, modaler, instruktioner
  components/scratch/       blockpalett, arbetsyta och scen
  data/levels.ts            de 18 banorna
  hooks/useGameEngine.ts    spelmotor och stjärnor
  hooks/useScratchEngine.ts kör blockprogram
  hooks/useGameProgress.ts  progress i localStorage
  lib/profiles.ts           lokala barnprofiler
deploy/nginx.conf           nginx-konfiguration för Docker
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
