# Hos Linda Frisør

Statisk hjemmeside for Hos Linda Frisør i Barbu, Arendal. Bygget med skillen `design-taste-frontend` som en kort side uten bilder. `index.html` bruker filene i `assets/`.

## Før publisering

- **Timma:** alle «Bestill time»-knapper peker til `https://timma.no/`. Søk etter den og bytt med Lindas egen bookinglenke.
- **Bilder:** siden har ingen bilder fordi Linda ikke har levert egne. Skillen bruker ikke stockfoto av andre salonger. Med åtte bilder eller flere kan siden bli en lengre side med hero-bilde. Ønsket liste: salongen utenfra og fra døren, stolen og speilet, hender i arbeid, ett detaljbilde. Ta dem med 1x-linse og vindu som lys.
- **Priser:** ingen priser står på siden. Legg dem inn som `rows__value` på hver tjeneste når Linda har bestemt dem.
- **Telefon:** ingen telefon står på siden. Legg inn nummeret og en «Ring»-knapp når Linda vil ha den.
- **Åpningstid:** står som «Etter avtale».
- **Domene:** fjern kommentaren rundt `canonical` i `index.html` og oppdater `sitemap.xml` og `robots.txt` med riktig domene.

## Kontroll

Fra denne mappen: `node <skill>/scripts/gate.mjs index.html`. Siste kjøring ga `GATE: PASS`.

## Publisering på Vercel

Statisk side uten build command. Importer repoet i Vercel og bruk standardinnstillinger.
