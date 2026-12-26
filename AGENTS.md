# AGENTS.md — Universal Agent Standard

## Identity

HeadBlade Germany — Review-Preview einer Produktseite für Kopfrasur-Systeme
(Astro 7, statisch, Cloudflare Workers Static Assets).

**Dieses Repo baut keinen Shop.** Es baut eine abnahmefähige Design- und
Funktionspreview. Warenkorb, Checkout, Zahlung und Kundendatenverarbeitung
existieren bewusst nicht. Die Preview läuft nur unter `workers.dev` für die
Eigentümer-Abnahme, nicht unter der Live-Domain `www.headblade.info`.

## Source of Truth

Vor der Arbeit in dieser Reihenfolge lesen: Kontext, Status, Übergabe, Regeln.

- **Status:** `docs/ai/PROJECT_STATUS.md`
- **Kontext:** `docs/ai/PROJECT_CONTEXT.md`
- **Übergabe:** `docs/ai/CURRENT_HANDOFF.md`
- **Regeln:** `docs/ai/AGENT_RULES.md`
- **Belege:** `docs/ai/SOURCES.md`
- **Produktions-Gate:** `docs/OWNER_GATE.md`, `docs/PRODUCTION_CUTOVER.md`

## Non-Negotiables

Diese Punkte sind nicht verhandelbar und gelten unabhängig von der Aufgabe:

1. **`headblade.info` (auch `www.`) wird nicht angefasst.** Dort läuft ein
   aktiver Gambio-Shop mit Warenkorb und Sessions. Kein DNS, kein Routing, keine
   Custom Domain auf diese Adresse. Deshalb auch kein `routes`-Block in
   `wrangler.jsonc`: `scripts/validate-preview.mjs` bricht darauf absichtlich ab.
2. **Keine unbelegten Zertifizierungs- oder Auszeichnungsclaims.** Siehe den
   Fall des eingebrannten reddot-Badges in `docs/REVIEW_STATUS.md`.
3. **Keine Preise, Rechtstexte oder Versandangaben als produktionsgültig
   darstellen**, solange sie nicht neu freigegeben sind.
4. **`noindex,nofollow,noarchive,nosnippet` bleibt auf jeder Seite**, solange
   dies eine Preview ist.
5. **Keine Formulare, keine Kundendatenerfassung, keine Zahlungsanbieter,
   keine Analytics.**
6. **Keine Secrets anzeigen oder committen.** Dieses Repo ist öffentlich.

## Verification Commands

Node >= 22.12 und npm 11.6.0 (`packageManager`, so auch in der CI). Mit npm 10
aus Node 22 bricht `npm ci` ab (`Missing: @emnapi/core … from lock file`).

| Zweck | Befehl |
| --- | --- |
| Installation | `npx -y npm@11.6.0 ci` |
| lokal entwickeln | `npm run dev` |
| Typen/Astro | `npm run check` |
| Unit-Tests | `npm test` |
| Build | `npm run build` |
| Preview-Sicherheit | `npm run validate:preview` |
| alles zusammen | `npm run verify` |
| Browser-Tests | `npm run test:e2e` |
| Produktionsreife | `npm run assert:production` (bricht bewusst ab, siehe unten) |
| Bildpipeline | `npm run images` |

`npm run assert:production` ist das Gegenstück zu `validate:preview`: Es prüft,
ob der Build die Review-Sperren verlassen hat. Solange dies eine Preview ist,
**muss** es fehlschlagen. Ein grünes `assert:production` bei gleichzeitig
grünem `validate:preview` wäre ein Widerspruch und ein Fehler.

Designarbeit nicht am Quelltext beurteilen, sondern am gebauten Ergebnis:
Screenshots des Builds ansehen, auf Desktop und Mobil.

## Deploy-Pfade

| Workflow | Auslöser | Ziel |
| --- | --- | --- |
| `deploy-preview.yml` | Push auf `main`/`claude/**`/`feat/**`, oder manuell | Worker `headblade-germany-review`, Alias `review` |
| `deploy-production.yml` | nur manuell, Environment `production`, Checkbox | gesperrt durch das Readiness-Gate |

Jeder Push auf `main`, `claude/**` oder `feat/**`, auch ein reiner Doku-Commit
(kein `paths`-Filter), überschreibt den gemeinsamen Alias `review` und damit die
Abnahme-Adresse mit dem Stand dieses Branches, sofern `npm run verify` im
Workflow grün ist.

Cloudflare-Konto für dieses Projekt: `043ec899a435f150995d89f402ed7b12`, dasselbe
wie `automobile-quick`. `hsb-boden` liegt in einem eigenen Konto; dorthin wird aus
diesem Repo nichts deployt.

## Handover Protocol

Vor Sessionende `docs/ai/CURRENT_HANDOFF.md` aktualisieren und committen.
Bei Designänderungen zusätzlich `docs/REVIEW_STATUS.md` fortschreiben.
