# Hos Linda Frisør

Komplett statisk hjemmeside for Hos Linda Frisør i Arendal.

## Før publisering

Bytt ut disse plassholderne:

- Timma-lenker: søk etter `https://timma.no/` og erstatt med Lindas faktiske bookinglenke.
- Telefonnummer: søk etter `+4700000000` og `+47 00 00 00 00`.
- Priser: erstatt `xxx kr` med faktiske priser.
- Domene: bytt `https://hoslindafrisor.no/` i `index.html` når riktig domene er valgt.
- Bilder: bruk helst ekte bilder av Linda, salongen, inngangspartiet og arbeidet.

## Publisering på Vercel

1. Opprett et nytt GitHub-repo.
2. Last opp `index.html`, `styles.css`, `script.js` og `README.md`.
3. Gå til Vercel og velg `New Project`.
4. Importer GitHub-repoet.
5. Bruk standardinnstillinger. Dette er en statisk side og trenger ikke build command.

## Timma

Den enkleste løsningen er å la alle bookingknapper gå til Lindas Timma-side.
Hvis Timma gir dere en embed-kode, kan den legges inn i bookingseksjonen i `index.html`.

Eksempel:

```html
<iframe
  src="LINDAS_TIMMA_EMBED_URL"
  title="Bestill time hos Linda Frisør"
  width="100%"
  height="780"
  style="border: 0;"
></iframe>
```

Test alltid embed på mobil. Hvis den ikke fungerer godt, bruk vanlig knapp til Timma.
