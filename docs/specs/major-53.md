# Major-update @fontsource 5 naar 6

## Problem Statement
Vier directe dependencies staan een major-versie achter. Hoe langer dat blijft, hoe lastiger een latere beveiligingsfix.

| Pakket | Nu | Doel |
|---|---|---|
| @fontsource/cormorant-garamond | 5.3.1 | 6.0.1 |
| @fontsource/mrs-saint-delafield | 5.3.1 | 6.0.0 |
| @fontsource/nunito | 5.3.1 | 6.0.0 |
| @fontsource/outfit | 5.3.1 | 6.0.0 |

## Solution
Pakketten bijwerken, lockfile bijwerken en de font-imports in de globale stylesheet controleren. De gebruikte CSS-bestanden (outfit 500/600/700, nunito 400/600/700, cormorant-garamond 300, mrs-saint-delafield 400) bestaan in versie 6 nog onder dezelfde naam, met dezelfde font-family.

## User Stories
- Als beheerder wil ik dat de site op actuele versies draait, zonder zichtbare wijziging voor bezoekers.

## Implementation Decisions
- Alleen deze vier pakketten; geen nieuwe dependencies.
- In nunito 6 verwijst de CSS alleen nog naar woff2 (geen woff-terugval) en zijn de unicode-ranges anders ingedeeld. Dat is akkoord zolang de tekst op de site in het juiste lettertype blijft.
- Weigert pnpm een versie omdat die te kort geleden is gepubliceerd (minimumReleaseAge), kies dan de nieuwste 6.x die wel mag; voeg geen uitzondering toe.
- Lukt de update niet zonder zichtbare wijziging, laat het pakket op 5 en leg in de PR uit waarom.

## Testing Decisions
- `pnpm install --frozen-lockfile` en `pnpm run build` slagen.
- De bestaande tests van de repo (waar de factory ze kan draaien) slagen.
- osv-scanner op `pnpm-lock.yaml` meldt geen nieuwe kwetsbaarheden ten opzichte van main.
- De gebouwde site bevat de woff2-bestanden van alle vier de lettertypen, in de gewichten die de stylesheet importeert.

## Out of Scope
- astro en andere patch/minor-updates: eigen ticket.
- Build met productie-env, deploy, migraties draaien, `db:clone`, `sync:media`.

## Further Notes
Gemaakt door de Security-agent (CVE-wacht) op 28 december 2026. Niet deployen zonder Bas.
