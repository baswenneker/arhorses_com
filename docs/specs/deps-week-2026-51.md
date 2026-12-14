# Wekelijkse dependency-updates, week 2026-51

## Problem Statement
Directe dependencies lopen patch- en minorversies achter. Kleine, regelmatige updates houden latere beveiligingsfixes klein.

| Pakket | Nu | Doel |
|---|---|---|
| @fontsource/cormorant-garamond | 5.3.0 | 5.3.1 |
| @fontsource/mrs-saint-delafield | 5.3.0 | 5.3.1 |
| @fontsource/nunito | 5.3.0 | 5.3.1 |
| @fontsource/outfit | 5.3.0 | 5.3.1 |
| astro | 7.4.11 | 7.5.1 |

## Solution
Bovenstaande pakketten bijwerken naar de doelversie (houd de bestaande notatie van de versie in package.json aan, geen majors), lockfile bijwerken en alles laten slagen wat de repo aan checks en tests heeft.

## User Stories
- Als beheerder wil ik dat de site op de nieuwste patch- en minorversies draait, zonder zichtbare wijziging voor bezoekers.

## Implementation Decisions
- Alleen de genoemde directe dependencies; geen majors, geen nieuwe pakketten.
- Breekt een update iets, los het op in de code. Lukt dat niet, laat dat ene pakket op de huidige versie en noem het in de PR.
- Astro 7.4 naar 7.5: `pnpm-workspace.yaml` heeft minimumReleaseAge-uitzonderingen voor astro; pas die zo nodig aan voor de nieuwe versie.

## Testing Decisions
- `pnpm install --frozen-lockfile` en `pnpm run build` slagen.
- De bestaande tests van de repo (unit en e2e, waar de factory ze kan draaien) slagen.
- osv-scanner op `pnpm-lock.yaml` meldt geen nieuwe kwetsbaarheden ten opzichte van main.

## Out of Scope
- Majors (staan geblokkeerd, zie security-state van de Security-agent).
- Build met productie-env, deploy, migraties draaien, `db:clone`, `sync:media`.

## Further Notes
Gemaakt door de Security-agent (CVE-wacht) op 14 december 2026. Niet deployen zonder Bas.
