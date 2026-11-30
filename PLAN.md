# Evelinas Portfolio – byggplan

Hemsida i HTML och vanlig CSS, byggd efter Figma-filen
[Evelinas_Portfolio](https://www.figma.com/design/kHisTdO9g7S7rdjf4qnD0M/Evelinas_Portfolio?node-id=7-2).

## Beslut

| Fråga | Beslut |
|---|---|
| Typsnitt | `Helvetica, Arial, sans-serif` – inga fontfiler |
| JavaScript | Inget. Mobilmenyn öppnas med ren CSS, case-slidern är CSS scroll-snap |
| Navigation | Första rutan heter "Evelina" (inte "Evelinas portfolio" som i Figma) så att den får plats från 768 px |
| Innehåll | Desktopversionen i Figma gäller (Expertise: Figma, Canva, IT Högskolan …). Expertise visas inte på About |
| Git | Lokalt repo, commit efter varje steg. Pushas till GitHub (privat repo) |
| Responsivitet | Mobil först (Figma 375 px) → desktop (Figma 1440 px). Brytpunkt vid 768 px. About-texten och porträttet hamnar bredvid varandra först från 1200 px (annars bryts ord mitt i) |
| Konturtext | "PORTFOLIO", "PROJECT", "ABOUT ME" och "LET'S TALK!" är riktig text med CSS-kontur (`-webkit-text-stroke`), så att den kan fyllas vid hover som Figma anger och läses av skärmläsare |
| Vågor | Exporteras som SVG från Figma |
| Bilder | Grå platshållare som i Figma tills riktiga bilder finns. Porträttet på About är Figmas genomskinliga PNG (1,9 MB), utan Figmas skugga och utan beskärning nertill (båda med flit – hela bilden syns, linjerna får sticka ut i sidled från 768 px). Kan göras mindre som WebP (behåller genomskinligheten), t.ex. med squoosh.app |

## Design-tokens (från Figma)

- Färger: accent `#1540E4`, text/kant `#242424`, bakgrund `#F1F1F1`, dämpad text `#6E6E6E`, yta `#C3C3C3`
- Grid: 12 kolumner, marginal 16 px, gap 16 px
- Typografi: Body lg 16/24 (+0.3 px), H3 32/38.4, H2 120/129.5 (−6.5 px), Display Hero 256 Bold Oblique, Display Footer 320 Bold Oblique
- Avstånd: sektion 80 px, stack 32 px

## Filstruktur

```
index.html          Start
about.html          About
case-01.html … case-04.html
css/style.css       All CSS, uppdelad i tydliga avsnitt
assets/svg/         Vågen (mobil + desktop)
assets/images/      Bilder
```

## Steg (en commit per steg)

- [x] **0. Uppstart** – frågor, plan, repo
- [x] **1. Grund** – HTML-skelett för alla sidor, CSS-variabler, reset, typografi, grid, brytpunkter
- [x] **2. Navigation** – desktop: fyra rutor med kant. Mobil: namn + MENU som öppnar menyn (ren CSS)
- [x] **3. Footer** – blå "LET'S TALK!" + knappar (Email, LinkedIn, Instagram, Download CV)
- [x] **4. Start: Title Section** – namn, roll, PORTFOLIO, vågor
- [x] **5. Start: Case Slider** – "SELECTED WORK", kort med nummer, år, bild 4:5, text, Read more
- [x] **6. Start: Expertise** – Skills, Tools, Education, Experience
- [x] **7. About** – ABOUT ME, presentationstext, porträtt med linjer
- [x] **8. Case-mall (Case 01)** – titel, intro (Backstory, The Case, Team & Tools), bildpar, färgpalett, helbilder, case-navigering (Home / Back to top / Next case)
- [x] **9. Case 02–04** – samma mall, rätt numrering och "Next case"-länkar
- [x] **10. Slutkontroll** – jämför varje sida mot Figma i 375, 768 och 1440 px, tillgänglighet (alt-texter, fokus, kontrast), validering av HTML/CSS

## Resultat av slutkontrollen

- **Jämfört med Figma:** start-, About- och case-sidan är uppmätta pixel för pixel mot Figmas egna bilder i 375 och 1440 px. Allt ligger inom 1–5 px. Text ritas 2–3 px högre i Chrome än i Figma (samma typsnitt, olika radplacering).
- **Mellanstorlekar:** inget sidled-scroll i 320, 375, 600, 767, 768, 1024, 1440 eller 1920 px.
- **Tillgänglighet:** alla bilder har alt-text, `lang="en"`, logisk rubrikordning, synlig fokusmarkering, "Skip to content"-länk, och all riktig text klarar WCAG AA-kontrast (minst 4,5:1). Undantag: platshållartexten "Image" (2,9:1), som försvinner när bilderna läggs in.
- **HTML/CSS:** inga felaktigt stängda taggar, inga dubbla id:n, inga trasiga interna länkar.

## Förhandsvisning

`.claude/launch.json` startar en liten lokal server (Node). Sidorna går också att öppna direkt i webbläsaren.

## Kvar att göra (från dig)

- Länkar till LinkedIn, Instagram och CV-fil (`TODO` i footern på varje sida)
- Riktiga projektbilder och texter för case 01–04 (`TODO` på varje case-sida) och bilder i projektkorten på startsidan
- Kontrollera att e-postadressen i footern (från Figma) är rätt
- GitHub-repo att pusha till
- Gärna: porträttet som WebP för snabbare laddning (se Bilder ovan)
