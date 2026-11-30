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
| Responsivitet | Mobil först (Figma 375 px) → desktop (Figma 1440 px). Brytpunkt vid 768 px |
| Konturtext | "PORTFOLIO", "PROJECT", "ABOUT ME" och "LET'S TALK!" är riktig text med CSS-kontur (`-webkit-text-stroke`), så att den kan fyllas vid hover som Figma anger och läses av skärmläsare |
| Vågor | Exporteras som SVG från Figma |
| Bilder | Grå platshållare som i Figma tills riktiga bilder finns. Porträttet på About exporteras från Figma |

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
assets/svg/         Konturtexter, vågor
assets/images/      Bilder
```

## Steg (en commit per steg)

- [x] **0. Uppstart** – frågor, plan, repo
- [x] **1. Grund** – HTML-skelett för alla sidor, CSS-variabler, reset, typografi, grid, brytpunkter
- [x] **2. Navigation** – desktop: fyra rutor med kant. Mobil: namn + MENU som öppnar menyn (ren CSS)
- [x] **3. Footer** – blå "LET'S TALK!" + knappar (Email, LinkedIn, Instagram, Download CV)
- [x] **4. Start: Title Section** – namn, roll, PORTFOLIO, vågor
- [x] **5. Start: Case Slider** – "SELECTED WORK", kort med nummer, år, bild 4:5, text, Read more
- [ ] **6. Start: Expertise** – Skills, Tools, Education, Experience
- [ ] **7. About** – ABOUT ME, presentationstext, porträtt med linjer
- [ ] **8. Case-mall (Case 01)** – titel, intro (Backstory, The Case, Team & Tools), bildpar, färgpalett, helbilder, case-navigering (Home / Back to top / Next case)
- [ ] **9. Case 02–04** – samma mall, rätt numrering och "Next case"-länkar
- [ ] **10. Slutkontroll** – jämför varje sida mot Figma i 375, 768 och 1440 px, tillgänglighet (alt-texter, fokus, kontrast), validering av HTML/CSS

## Att fylla i senare (från dig)

- Länkar till e-post, LinkedIn, Instagram och CV-fil
- Riktiga projektbilder och texter för case 01–04
