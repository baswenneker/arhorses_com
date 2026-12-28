# Wekelijkse dependency-updates week 2026-53 (patch/minor)

## Problem Statement
Directe dependencies lopen patch- en minorversies achter. Kleine, regelmatige updates houden latere beveiligingsfixes klein.

| Pakket | Nu | Doel |
|---|---|---|
| astro | 7.5.2 | 7.5.3 |

## Solution
Pakketten bijwerken naar de doelversie (houd de bestaande notatie van de versie in package.json aan), lockfile bijwerken en alles laten slagen wat de repo aan checks en tests heeft.

## User Stories
- Als beheerder wil ik dat de site op actuele versies draait, zonder zichtbare wijziging voor bezoekers.

## Implementation Decisions
- Alleen de genoemde directe dependencies; geen nieuwe pakketten.
- Breekt een update iets, los het op in de code. Lukt dat niet, laat dat ene pakket op de huidige versie en noem het in de PR.
- Laat de overrides voor css-what en css-select in pnpm-workspace.yaml staan; die houden bekende lekken dicht.

## Testing Decisions
- `pnpm install --frozen-lockfile` en `pnpm run build` slagen.
- De bestaande tests van de repo (waar de factory ze kan draaien) slagen.
- osv-scanner op `pnpm-lock.yaml` meldt geen nieuwe kwetsbaarheden ten opzichte van main.

## Out of Scope
- Majors: @fontsource 6 heeft een eigen ticket.
- Build met productie-env, deploy, migraties draaien, `db:clone`, `sync:media`.

## Further Notes
Gemaakt door de Security-agent (CVE-wacht) op 28 december 2026. Niet deployen zonder Bas.
