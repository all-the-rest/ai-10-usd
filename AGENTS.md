# AGENTS.md

> **Nur Regeln, keine Entscheidungen:** Diese Datei enthält ausschließlich Regeln —
> Anweisungen, die für jede Arbeit in diesem Repo gelten. Dauerhafte Entscheidungen,
> Begründungen, Messwerte und Historie gehören nicht hierher, sondern in `docs/`/`features/`
> bzw. die Projekt-Doku (`README.md`); offene Punkte nach `Agents.todo.md`; Erledigtes in
> die Git-Historie.

## Projektüberblick

- „AI for $10“ vergleicht die beiden ~$10-Pläne **OpenCode Go** ($10/Monat) und
  **Command Code GOAT** ($10.77/Monat) modell-für-modell, normalisiert auf eine
  **$10-Basis**.
- Datenquellen sind die beiden Preis-Tracker
  (`https://ocgo-pricing.all-the.rest/data/latest.json`,
  `https://cc-pricing.all-the.rest/data/latest.json`); der Generator kombiniert sie in
  `public/data/latest.json`, die statische Svelte-5-Seite liegt unter
  `https://ai-10-usd.all-the.rest`.
- Updates kommen per `repository_dispatch` (`source-updated`) aus den Tracker-Repos;
  zusätzlich ein täglicher Safety-Net-Cron (`0 23 * * *` ≈ 01:00 CEST, im Winter
  Mitternacht CET), falls ein Dispatch verloren geht.
- Repo (remote): `all-the-rest/ai-10-usd`
- GitHub Pages Custom Domain: `ai-10-usd.all-the.rest` (CNAME)

## Stack

- Svelte 5 + Vite 8 + TypeScript (`svelte-check --tsconfig ./tsconfig.json`);
  `typescript` ist auf `~6.0.3` gepinnt.
- Tailwind CSS 4 + daisyUI 5 — lokal gebündelt, keine externen Fonts/Libs.
- **Icons: Iconify via Tailwind-Plugin** (gleiche Einbindung wie `ocgo-price-tracker`):
  devDeps `@iconify/tailwind4` + `@iconify-json/material-symbols`, in `src/app.css` via
  `@plugin "@iconify/tailwind4" { prefixes: material-symbols; }`. Nutzung als Klasse
  `icon-[material-symbols--info] h-3 w-3` — die Icon-Daten werden ins CSS **gebündelt**
  (kein Laufzeit-Fetch zur Iconify-API). Keine Inline-SVGs für Standard-Icons.
- Generator: Node ≥ 22, `scripts/build-comparison.mjs` (keine Runtime-Deps).
- Paketmanager: pnpm — Version in `package.json` (`packageManager`) ist maßgeblich.
- Deployment: GitHub Pages (`upload-pages-artifact` + `deploy-pages`), CNAME in `public/`.

## Befehle

```bash
pnpm install          # Lockfile versioniert (lockfileVersion 9)
pnpm generate         # holt beide Tracker → public/data/latest.json
pnpm test             # Generator-Unit-Tests (node --test)
pnpm dev              # Dev-Server
pnpm build            # prebuild (OG-Share-Card) + generate + svelte-check + prerender → dist/
pnpm smoke            # Smoke-Test auf dist/: Artefakte (u. a. CNAME, data/latest.json, robots.txt, sitemap.xml) + Assets + Preview-HTTP (/ , /de/ , /data/latest.json) — ohne Browser
pnpm preview          # dist/ lokal serven
pnpm typecheck        # nur svelte-check
pnpm test:screenshots # Playwright-Screenshots (playwright.screenshots.config.ts)
pnpm test:contrast    # Playwright-Kontrast-Matrix (playwright.contrast.config.ts)
```

## Referenzen (on demand lesen)

| Aufgabe | Zuerst lesen |
|---|---|
| Generator-Formeln, Matching, Peak-Datenfluss/-Auswertung, lokale Validierung | `docs/agents/generator-peak.md` |
| UI-Spalten/Badges/Tooltips, Prerender/Hydration, Head-SEO | `docs/agents/ui-seo.md` |

## Generator-Regeln (Kurzregeln)

- **Struktur:** `scripts/build-comparison.mjs` = schlanker Runner (Fetch, Map laden, Schreiben); Rechenlogik + Pipeline `buildComparison(...)` exportiert in `scripts/comparison-core.mjs` (ohne Network/IO, direkt unit-testbar — keine Mirror-Tests).
- **Konstanten/Formeln:** `COMMAND_CODE_PAID_PRICE = 10.77`; für beide Provider `requests = allowance / requestCost` (USD pro Anfrage), mit den jeweiligen Modellpreisen und dem `pattern` der ersten OpenCode-Go-Zeile in der Vergleichsgruppe (`group.openCodeGo[0]?.pattern`); fehlt es dort oder die Go-Gruppe, gilt `AVERAGE_MESSAGE_PATTERN = 800/50000/162` (spätere Go-Zeilen werden nicht durchsucht). Eingabe-Kosten: 5% Input- + 95% Cached-Write-Preis; Cached-Read und Output gemäß Muster. Allowance: OpenCode Go `model.usage`; CC `allowances.goat → plan.defaultAllowance → plan.creditsMonthly`. CC-Normalisierung `requests × 10 / paidPrice`; OpenCode Go ist bereits $10 (keine Skalierung).
- Vergleichsbasis: `$10`-normalisierte Requests (`normalizedRequestsPer10`). Draw bei relativer Differenz < 10% (`DRAW_THRESHOLD_PERCENT = 10`); `normalizedDifference` kann bei gleichen endlichen Werten 0 oder ohne endlichen Vergleich null sein.
- **Varianten:** Peak/Off-Peak (DeepSeek V4 Pro/Flash) **getrennte Zeilen** mit Labels `(Peak)`/`(Off-Peak)`; übrige Varianten einer Familie werden arithmetisch gemittelt. `variantCount` zählt die finite/paid Gruppe, wenn sie einen Wert liefert, andernfalls die Free-Gruppe eines unlimited-only Ergebnisses.
- **Matching:** Aliase in `data/model-map.json` (inkl. `hy3`/`tencenthy3`); `normalizeName`/`canonicalName`/`displayNameOf` in `scripts/model-map.mjs`. `sourceAliases` (pro Quelle) schlagen globale `aliases`; `prettyNames` = Anzeige-Label. Ausgeschlossen sind `ignoredNames` und Goat-unverfügbare CC-Modelle. In-Katalog-Free-Zeilen bleiben enthalten: OpenCode Go ist bei `usage == null` unbegrenzt, Command Code nur bei `deal.free === true` (100%-Deal; gewöhnliche Rabatte bleiben endlich). OpenCode-Zen-`freeModels` liegen separat und erreichen den Vergleich nicht. Nur-ein-Anbieter-Zeilen bleiben als `openCodeGoOnly`/`commandCodeOnly`; ihre numerischen Vergleichsfelder sind null, aber ein unbegrenztes Angebot kann trotzdem als `winner` den anbietenden Provider nennen (UI-Default: ausgeblendet).
- Ausgabe `public/data/latest.json`: `schemaVersion`, `generatedAt`, `targetMonthlyPrice`, `sources`, `methodology`, Peak-Felder, `rows`, `statistics`, `warnings` — **kein** Top-Level-`plans`. Statistik-Schlüssel u. a. `matchedModels`, `winnerCounts`, `biggestDifferences`; darin stehen unbegrenzte Seiten vor endlichen Prozentdifferenzen, danach absteigend nach Prozent.

### Peak-Angaben (Kurzregeln, Details in `docs/agents/generator-peak.md`)

Vertrag laut `src/types.ts` (`PeakRule`, `HolidayCalendar`, `ComparisonData`); Producer-Schema und Tests stehen im [OCGO-Scraper](https://github.com/all-the-rest/ocgo-price-tracker/blob/main/scripts/scrape.mjs) und den [OCGO-Scraper-Tests](https://github.com/all-the-rest/ocgo-price-tracker/blob/main/tests/scrape.test.mjs). Die Tracker haben gemeinsame Peak-Felder, aber eigenständige Validierung. Ältere Deploys liefern noch `peakHours` (Legacy). **Dual-tolerant** — mit keiner Form brechen. Alle Peak-Felder **provider-dimensioniert** (`{openCodeGo, commandCode}`); jede Spalte zeigt die Zeiten **ihres** Anbieters.

- `scripts/normalize.mjs` reicht alle drei Felder verbatim durch (`?? null`); **keine** Umrechnung Legacy-Stunden → Wochentage (lieber sichtbar „unbekannt“ als falsch).
- `buildComparison` schreibt je Provider `peakWindows` (**Legacy-only** aus `peakHours`), `peakRules` und `holidayCalendars`; nur die re-keyed `peakWindows`-/`peakRules`-Maps werden über `capturePeakForProvider` auf den UI-Key aus `sourceName` (`peakKeyOf(prettyName(...))`) **umgehängt**. Leere Ergebnis-Maps für Fenster/Regeln werden `null`. `holidayCalendars` werden je Provider unverändert durchgereicht: fehlend/null wird `null`, eine gelieferte leere Map `{}` bleibt `{}`.
- Typen `PeakRule`/`HolidayCalendar`/`ProviderPeakData<T>` (`src/types.ts`) beschreiben die Consumer-Form (ISO-Tage 1=Mo…7=So, `windowsUtc`, IANA-`timezone`), nicht die identischen Producer-Validierungen aller Tracker. OCGO leitet `timezone` aus `utc_days` ab; DeepSeek-Regeln im aktuellen OCGO-Snapshot verwenden `UTC`. **Lokale Validierung** gegen Dev-Server per `OPEN_CODE_URL`/`COMMAND_CODE_URL` (Details: Referenz).
- **Auswertung an einer Stelle:** `src/lib/peak.ts` (`resolvePeak`, `isPeakAt`, `nextTransition`, `localPeakByWeekday`, `formatLocalScope` u. a.). Feiertag (in `rule.timezone`) → Off-Peak; sonst Peak nur bei Wochentag ∈ `peak.days` (in `rule.timezone`) **und** UTC-Stunde ∈ `windowsUtc`; vor `effectiveFrom` kein Peak. **Kein 调休/`isWorkday`** (Ausgleichs-Samstag bleibt Off-Peak). Identisch zu `ocgo-price-tracker`/`cc-price-tracker` gehalten.
- `src/PeakCell.svelte` **in** der Provider-Zelle (keine eigene Spalte): Peak-Chip **nur** bei aktivem Peak, Countdown, Lookup `resolvePeak(data, provider, sourceName)`. Prerender = UTC/Provider-Zeile; nach Hydration lokale Fenster aus `localPeakByWeekday` **ableiten** (jede Stunde via `isPeakAt`, nie Offset addieren), Tooltip nennt dann **beide** Zeilen. `formatLocalScope` fasst gleiche Tage zusammen, bei täglich identischem Muster **mit Fenstern** schreiben (nie das nackte Wort).
- **Zeilen-Dimmung:** `src/App.svelte` (`rowTierInactive`/`rowClass`) hängt `opacity-50` an die **ganze `<tr>`** (analog `isTierActive` in ocgo): „Peak“-Zeile wirksam bei Peak, „Off-Peak“-Zeile bei Nicht-Peak, jeweils inaktive Stufe gedimmt; Stufe aus `displayName`-Suffix; Basis-Zeilen ohne Suffix/Regel nie dimmen; bei mehreren Providern wirksam, sobald **ein** Provider wirkt.
- **Hydration-sichere Uhr:** `src/lib/clock.svelte.ts` startet mit Build-Stempel (`src/lib/buildInfo.ts` → `__BUILD_TIME_ISO__`), erst in `onMount` auf `Date.now()`; `__setPeakNow` = Test-Hook.
- `src/lib/share.ts`: Share-Card zeigt **nur** UTC-Fensterzeile, **keinen** Wochentags-/Feiertags-Scope; `peakWindowsOf` aggregiert über beide Provider (erste nicht-leere Menge) aus Legacy-`peakWindows` **oder** `peakRules[..].peak.windowsUtc`.

## UI-Regeln (daisyUI 5 / Tailwind 4)

- Nur daisyUI- und Tailwind-Klassen; Semantic-Colors (`base-*`, `primary`,
  `badge-success/-info/-ghost/-warning/-error`); kein `dark:`-Präfix. Kein
  `tailwind.config.js` — Tailwind 4 braucht nur `@import "tailwindcss";` +
  `@plugin "daisyui";` in `src/app.css`.
- **Farbcodierung (immer mit Legende):** `badge-success` = OpenCode Go gewinnt,
  `badge-info` = Command Code gewinnt, `badge-ghost` = Draw (<10%),
  `badge-warning` = „big gap“ (≥35% Vorsprung) bzw. „Not comparable“. Legenden-Badges
  haben Einheitsbreite (`min-w-28 justify-center whitespace-nowrap`).
- **Alle Badges** im Table: `whitespace-nowrap` — mehrzeilige Badges sind verboten.
  Winner-Badge in der Tabelle ebenfalls `min-w-28 justify-center`.
- **Defaults:** `matchedOnly = true` („Both plans only“) und Sortierung
  `maxRequests desc` (hohes Anfragevolumen = günstige Modelle oben).
- **Spalten:** Modell (Name + `big gap`-Badge), OpenCode Go /$10 (fett + grün wenn Sieger, Sub-Caption `$Nutzung usage`), Command Code /$10 (fett + info wenn Sieger; Sub-Captions `$Allowance allowance` — **kein doppeltes `$`**, `money()` formatiert schon mit Währung — und `≈ {raw} unbereinigt` = roher `averageRequestsPerMonth` vor $10-Normalisierung), Difference (Segment-Bar Go/CC + absolute `+Anzahl (Pct)`-Differenz bei endlichen Vergleichen; Gleichstand 0, unbegrenztes Angebot `∞`, unmatched endliche Zeile `-`), Max / $10 (`max(go, cc)`, sortierbar), Better value (Winner-Badge). Fehlende Werte `-`; sortieren nur über Spalten-Header-Buttons (keine Sortier-Zeile). Spalten-Details: `docs/agents/ui-seo.md`.
- **Tooltips sind Toggle-only:** Interaktive Tooltips (z. B. `UnadjustedCaption.svelte`
  für „≈ … unbereinigt“) öffnen/schließen ausschließlich per Klick/Tap
  (`.tooltip-open`-State) — **nie via `:hover`/`:focus-visible`**. Umsetzung: Klasse
  `.tap-tooltip` in `src/app.css` erzwingt `opacity: 0 !important` außer bei
  `.tooltip-open`; Outside-Tap schließt (`pointerdown`-Handler); Position `tooltip-top`.
  Der rohe Wert bleibt zusätzlich immer als Caption sichtbar
  (Tooltip ist nur Erklärung, nie die einzige Informationsquelle).
- **Header-Links** zu den Trackern: „OpenCode Go [price tracker] ↗“ /
  „Command Code [price tracker] ↗“ — die Links müssen als Preis-Tracker-Seiten erkennbar
  sein.
- **Abschnitte:** Stats (Cards + Legende inkl. „Big gap ≥ 35%“) → Preistabelle → Plan prices → „Biggest relative differences“ (nach %, `+Anzahl · Pct`) + „Biggest absolute differences“ (nach `normalizedDifference`) — beide mit Legende + Winner-Badge. **Kein** Outliers-Abschnitt in der UI.
- **Query-Params:** `sort=…`, `dir=…`, `match=0`, `q=…` werden gelesen/geschrieben.
  `match=0` zeigt auch unmatched rows; im Default matched-only-Zustand wird der
  Parameter entfernt. `match=1` wird weder gelesen noch geschrieben.

## CI/CD (`.github/workflows/pages.yml`)

- Trigger (`pages.yml`): `push`/`pull_request` auf `main`, `workflow_dispatch`,
  `repository_dispatch` Typ `source-updated`, dazu Safety-Net-Cron `0 23 * * *`
  (≈01:00 CEST). PR-Läufe bauen/testen nur (eigene Concurrency-Gruppe) — Commit,
  Pages-Upload und Deploy sind per `if: event != pull_request` gesperrt.
- Pipeline: install (`--frozen-lockfile`) → `pnpm test` (**nur** bei `push`/`pull_request`)
  → `pnpm build` (generiert `public/data/latest.json`) → `pnpm smoke` (bricht rot ab,
  bevor kaputte Bundles auf Pages landen) → Commit **nur bei semantischer Änderung**
  (`scripts/has-semantic-change.mjs` gegen `HEAD`, ignoriert volatilen
  `generatedAt`-Stempel; Push mit Rebase-Retry bei parallelen Dispatch-Läufen) →
  `upload-pages-artifact` (dist, nicht auf PR) + `upload-artifact` (dist-Zip) →
  `deploy-pages` (nicht auf PR).
- Die **Tracker-Repos** feuern den Dispatch erst, wenn Pages die neuen Daten serviert
  und **nur wenn ihre Daten geändert wurden** (`needs.build.outputs.changed == 'true'`),
  mit Secret `AI10USD_DISPATCH_TOKEN` (PAT, cross-repo nötig — `GITHUB_TOKEN` reicht
  nicht; ≠2xx → rot). Fehlt das Secret → Step wird übersprungen (grün).
- Daneben: `agent-gates.yml` (push/PR auf `main`, ratchet) und `automerge.yml`
  (`pull_request_target`, nur Actor `dependabot[bot]`, kein Checkout/keine Ausführung
  von PR-Code; wartet auf grüne `pages.yml`-Checks).

## SEO / Prerender & Sprachen (Kurzregeln, Details in `docs/agents/ui-seo.md`)

- **Pre-Rendering:** `pnpm build` = `generate` → `svelte-check` → `node scripts/prerender.mjs` (SSR-Bundle `src/ssr-entry.ts` → `.ssr-build/`, rendert beide Sprachen, injiziert in `#app`). `generate` braucht Netz; der Prerender liest nur `public/data/latest.json`.
- **Subrouten:** `dist/index.html` (en, Default `/`) + `dist/de/index.html` (de, `/de/`); `base: "/"` (absolute Assets, sonst brechen sie unter `/de/`).
- **Eingebettete Daten:** Client liest synchron aus `#__COMPARISON__` (`src/lib/data.ts`); `fetch('/data/latest.json')` ist Fallback auf jeder Seite, wenn keine nutzbaren eingebetteten Daten vorliegen (nicht nur im Dev-Server). Das Element erzeugt `window.__COMPARISON__` als DOM-Element — per Shape-Guard (`Array.isArray(rows)`) prüfen, nie blind vertrauen.
- **Hydration:** `hydrate()` (Fallback `mount`); Erster Client-Render = Prerender. Sprache/Theme starten deterministisch (Pfad-Sprache + hell); localStorage/`navigator`/`?lang=`/`?theme=` erst **nach** der Hydration in `onMount`, danach URL per `replaceState` auf Pfadform (`?lang=` bleibt Alias).
- **Sprach-Priorität (nie SSR-Redirect):** `?lang=` > Pfad (`/de/` nie überschreiben) > auf `/`: gespeicherte Wahl → `navigator.language` (`de` → `/de/`) → Englisch. Query (ohne `lang`) + Hash bleiben beim Wechsel erhalten (auch `share`/`slang`/`sort`); Crawler sehen auf `/` immer Englisch.
- **SEO je Datei:** Title/Description/Canonical/`og:locale`, hreflang en/de/x-default (`en→/`, `de→/de/`), RSS `releases.atom`, JSON-LD (`WebSite` + `ItemList` + `FAQPage` aus `FAQ[lang]`); `prerender.mjs` schreibt `robots.txt` + `sitemap.xml`. FAQ/Fazit liegen im SSR-Output. Tests: `tests/seo.test.mjs` (skip ohne `dist/`) + `scripts/smoke.mjs`.

## Schwester-Projekte (Git-Remotes)

| Kurzname | Repo (`all-the-rest/…`) | Rolle |
|---|---|---|
| `ocgo-price-tracker` | `ocgo-price-tracker` | OpenCode-Go-Preise (Upstream-Quelle) |
| `ai-10-usd` | `ai-10-usd` | dieses Repo (origin) |
| `cc-price-tracker` | `cc-price-tracker` | Command-Code-Preise (Upstream-Quelle) |
| `provider-plans` | `provider-plans` | Anbieter-Pläne (Referenz) |

```bash
git remote add ocgo-price-tracker https://github.com/all-the-rest/ocgo-price-tracker.git
git remote add cc-price-tracker https://github.com/all-the-rest/cc-price-tracker.git
git remote add provider-plans https://github.com/all-the-rest/provider-plans.git
```

Vergleichen (read-only, ohne Fetch-Merge):

```bash
git fetch ocgo-price-tracker main --dry-run
git log --oneline origin/main..ocgo-price-tracker/main --no-decorate | head
```

## Tests

- `pnpm test` = `tests/comparison.test.mjs`: testet die **echten** Funktionen aus
  `scripts/comparison-core.mjs` (keine Mirror-Implementierungen) — `requestCost`,
  `percentile`/`average`/`distribution`, `computeFinite`/`providerValue`, `compareGroup`,
  `findOutliers`, `variantKind`/`variantTitle`, Normalisierung (×10/10.77), die Pipeline
  `buildComparison` deterministisch über Fixture-Snapshots und die Modell-Map-Matches
  (`model-map.mjs`). `pnpm build` läuft zusätzlich `svelte-check` (0 errors/warnings
  Pflicht).
- **Peak:** `tests/peak.test.mjs` testet die Auswertung in `src/lib/peak.ts` mit
  **festen** Zeitstempeln (keine Wanduhr); `tests/comparison.test.mjs` zusätzlich die
  Provider-Dimension + das Re-Keying (`capturePeakForProvider`) und den Legacy-Pfad
  `peakHours → peakWindows`; `tests/share.test.mjs` `src/lib/share.ts` direkt
  (Node-Type-Stripping → explizite `.ts`-Specifier in `share.ts`). Die Legacy-Fixtures
  bleiben unverändert und beweisen die Dual-Toleranz.
- Weitere `pnpm test`-Suites: `tests/normalize.test.mjs`, `tests/anchors.test.mjs`,
  `tests/sort.test.mjs`, `tests/og.test.mjs`, `tests/seo.test.mjs` (gegen `dist/`, skip ohne Build).
- **Screenshot-Tests sind permanent:** neue UI-Features (insb. Share-Cards) bekommen
  Playwright-Tests in `tests/screenshots/` (Suite `playwright.screenshots.config.ts`,
  `pnpm test:screenshots`) — alle Size-Varianten + Mobile + beide Sprachen (de/en). Keine
  Einmal-Screenshots: die Tests bleiben im Repo und müssen bei jeder Umsetzung grün
  laufen.

## Verifikation

Der Verify-Flow (unabhängiger Agent, Commit-/Amend-Regeln, Push + CI) steht im Skill
`build-verify` (agents-skills; Kernregel `.agents/rules/build-verify.md`).
Hier steht nur, was in diesem Repo grün sein muss — nach jeder Umsetzung, geprüft von
einem unabhängigen Agenten:

- `pnpm generate` (exit 0, korrekte Daten — vor Commit/Push verpflichtend)
- `pnpm test` grün, `pnpm build` grün
- `dist/` enthält `data/latest.json` + `CNAME`, Workflow-YAML valide
- `pnpm preview` liefert 200 und `/data/latest.json` antwortet (Schema vollständig)
- aktuelle Tool-Versionen (`pnpm outdated` ohne ungewollte Abweichungen, Node ≥ 22,
  pnpm aus `packageManager`)

Nach Push wird die CI bis zum grünen Lauf beobachtet.

## Gates

Regeln dieser Ebene. Was nur ein Verzeichnis betrifft, gehört in die
`AGENTS.md` **dieses** Verzeichnisses — sie wird geladen, wenn eine Datei
daraus gelesen wird.

Ein Plan in `docs/plans/` beginnt mit `**Status:** Plan | In Arbeit | Done |
Empfehlung, nicht implementiert`.

Die kanonischen Agent-Regeln laufen über `ratchet` (Preset `agent-rules`):
`ratchet check` vor jedem Commit und in der CI.
