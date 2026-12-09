# sameday-media

Tijdelijke, openbare hosting voor de Instagram-publicaties van SameDay. Instagram haalt beelden en video's zelf op van een openbare URL; daarvoor dient deze repository (GitHub Pages).

## Regels

- **Alleen goedgekeurde marketingbestanden.** Alleen de workflow `social-publish` in `yvovdtol/sameday-app` zet hier bestanden neer, en alleen voor items met status `approved` in `social-media/content/queue.json`.
- **Alleen tijdens het publiceren.** Elk bestand wordt direct na publicatie verwijderd. De workflow `cleanup` hier verwijdert als vangnet alles wat ouder is dan 24 uur.
- **Nooit persoonlijke gegevens**, geheimen, app-data of andere bestanden. Geen handmatige uploads.
- Bestanden staan alleen in `media/`. De rest van de site toont niets en wordt niet geïndexeerd (`robots.txt`, `noindex`).

## Toegang

- De workflow in `sameday-app` schrijft hier met het geheim `MEDIA_REPO_TOKEN`: een fine-grained token met alleen *Contents: Read and write* op deze ene repository.
- Uitleg en beveiliging: `social-media/strategie/AUTOMATISERING.md` in `sameday-app`.
