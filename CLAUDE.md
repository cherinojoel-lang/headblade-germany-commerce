@AGENTS.md

## Nur für Claude Code

- Nach jedem Edit an `.ts`, `.tsx` oder `.astro` startet ein Hook aus
  `.claude/settings.json` die zugehörigen Vitest-Tests. Meldet er einen Fehler,
  die Ursache beheben, nicht den Hook umgehen.
- Der Hook ersetzt `npm run check` nicht: Typfehler in `.astro` findet nur
  `astro check`.
- Screenshots des Builds mit dem Playwright-Plugin aufnehmen (im Projekt aktiviert).
- `/deploy-preview` startet nur der Nutzer selbst.
