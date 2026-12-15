# AI for $10 — UI, SEO, Prerender (Details)

Nur lesen, wenn du UI-Komponenten, Prerender/Hydration, Sprach-Routing oder
Head-SEO änderst. Die verbindlichen Kurzregeln stehen in `AGENTS.md`.

## UI-Regeln (daisyUI 5 / Tailwind 4)

- Nur daisyUI- und Tailwind-Klassen; Semantic-Colors (`base-*`, `primary`,
  `badge-success/-info/-ghost/-warning/-error`); kein `dark:`-Präfix. Kein
  `tailwind.config.js` — Tailwind 4 braucht nur `@import "tailwindcss";` +
  `@plugin "daisyui";` in `src/app.css`.
- **Farbcodierung (immer mit Legende):** `badge-success` = OpenCode Go gewinnt,
  `badge-info` = Command Code gewinnt, `badge-ghost` = Draw (<10%),
  `badge-warning` = „big gap“ (≥35% Vorsprung) bzw. „Not comparable“.
  Legenden-Badges haben Einheitsbreite (`min-w-28 justify-center whitespace-nowrap`).
- **Alle Badges** im Table: `whitespace-nowrap` — mehrzeilige Badges sind verboten.
  Winner-Badge in der Tabelle ebenfalls `min-w-28 justify-center`.
- **Defaults:** `matchedOnly = true` („Both plans only“) und Sortierung
  `maxRequests desc` (hohes Anfragevolumen = günstige Modelle oben).
- **Spalten:** Modell (Name + `big gap`-Badge), OpenCode Go /$10 (fett + grün wenn
  Sieger, Sub-Caption `$Nutzung usage`), Command Code /$10 (fett + info wenn Sieger,
  Sub-Captions `$Allowance allowance` — **kein doppeltes `$`**, `money()` formatiert
  bereits mit Währung — und `≈ {raw} unbereinigt` (`averageRequestsPerMonth`, roher
  Wert vor der $10-Normalisierung)), Difference (Inline-Segment-Bar Go/CC +
  absolute `+Anzahl (Pct)`-Differenz bei endlichen Vergleichen; Gleichstand = 0,
  unbegrenztes Angebot `∞`, unmatched endliche Zeile `-`), Max / $10
  (`max(go, cc)`, sortierbar), Better value (Winner-Badge).
  Fehlende Werte: `-`. Sortieren ausschließlich über
  Spalten-Header-Buttons (keine Sortier-Zeile).
- **Tooltips sind Toggle-only:** Interaktive Tooltips (z. B.
  `UnadjustedCaption.svelte` für „≈ … unbereinigt“) öffnen/schließen ausschließlich
  per Klick/Tap (`.tooltip-open`-State) — **nie via `:hover`/`:focus-visible`**.
  Umsetzung: Klasse `.tap-tooltip` in `src/app.css` erzwingt `opacity: 0 !important`
  außer bei `.tooltip-open`; Outside-Tap schließt (`pointerdown`-Handler); Position
  `tooltip-top`. Der rohe Wert bleibt zusätzlich immer als Caption sichtbar
  (Tooltip ist nur Erklärung, nie die einzige Informationsquelle).
- **Header-Links** zu den Trackern: „OpenCode Go [price tracker] ↗“ /
  „Command Code [price tracker] ↗“ — die Links müssen als Preis-Tracker-Seiten
  erkennbar sein.
- **Abschnitte:** Stats (Cards + Legende darunter, inkl. „Big gap ≥ 35%“) →
  Preistabelle → Plan prices → Statistik-Cards „Biggest relative differences“
  (Sortierung nach %, Zeilen zeigen `+Anzahl · Pct`) und „Biggest absolute
  differences“ (Sortierung nach `normalizedDifference`, gleiche Badge-Darstellung) —
  beide mit Legende + Winner-Badge-Darstellung. **Kein** Outliers-Abschnitt in der UI.
- **Query-Params:** `sort=…`, `dir=…`, `match=0`, `q=…` werden gelesen/geschrieben.
  `match=0` zeigt auch unmatched rows; im Default matched-only-Zustand wird der
  Parameter entfernt. `match=1` wird weder gelesen noch geschrieben.

## SEO / Prerender & Sprachen

- **Statisches Pre-Rendering:** `pnpm build` läuft `pnpm generate` → `svelte-check`
  → `node scripts/prerender.mjs` (davor der `prebuild`-Hook `build-share.mjs`).
  Dieser baut per Vite JS API zuerst das SSR-Bundle (`src/ssr-entry.ts` →
  `.ssr-build/`, gitignored; `render` aus `svelte/server`), rendert `App.svelte`
  **in beiden Sprachen**, baut dann den Client und injiziert das Markup in die leeren
  `#app`-Divs. `pnpm generate` braucht Netz; der Prerender selbst liest nur
  `public/data/latest.json`.
- **Zwei Sprach-Subrouten:** `dist/index.html` (Englisch, Default `/`) und
  `dist/de/index.html` (Deutsch `/de/`, `<html lang="de">`). `base: "/"` (absolute
  `/assets/…`) — sonst brechen die Assets unter `/de/`.
- **Eingebettete Daten:** der Client liest die Vergleichsdaten synchron aus
  `<script type="application/json" id="__COMPARISON__">` (`src/lib/data.ts`,
  `readEmbeddedComparison`); `fetch('/data/latest.json')` ist Fallback auf jeder
  Seite, der keine nutzbaren eingebetteten Daten vorliegen — nicht nur im Dev-Server.
  **Achtung Named-Element-Global:** ein Element mit `id="__COMPARISON__"` erzeugt
  automatisch `window.__COMPARISON__` (DOM-Element) — der Global wird per
  Shape-Guard (`Array.isArray(rows)`) geprüft, nie blind vertraut.
- **Hydration:** `src/main.ts` ruft `hydrate(...)` (Fallback `mount`);
  `initialLang` synchron aus dem Pfadpräfix (`/de…` → de, sonst en), `initialData`
  aus dem eingebetteten JSON. Erster Client-Render = Prerender-Output.
- **Hydration-Defaults:** Sprache/Theme starten deterministisch (Pfad-Sprache + hell).
  localStorage/`navigator`/System-Theme sowie `?lang=`/`?theme=` werden erst **nach**
  der Hydration in `onMount` angewandt; `?lang=de|en` bleibt Alias und die URL wird
  danach per `replaceState` auf die Pfadform normalisiert.
- **Sprach-Priorität (erst nach Hydration, kein SSR-Redirect):** `?lang=` > Pfad
  (`/de/` wird nie überschrieben) > auf `/`: gespeicherte Wahl, sonst
  `navigator.language` (beginnt mit `de` → `/de/`) > Englisch. Umstellung per
  `replaceState`; der komplette Query-String (ohne `lang`) **und der Hash** bleiben
  beim Sprachwechsel erhalten (auch `share`/`slang`/`sort`). Crawler sehen auf `/`
  immer Englisch.
- **hreflang/Canonical:** `en` → `/`, `de` → `/de/`, `x-default` → präfixlose URL;
  Canonical je Datei auf die eigene Sprach-URL (`/` bzw. `/de/`).
- **Head-SEO (je Datei):** Title/Description/Canonical/`og:locale` in der jeweiligen
  Sprache, `hreflang` en/de/x-default, RSS-Autodiscovery (`releases.atom`), JSON-LD
  (`WebSite` + `ItemList` der Top-Modelle + `FAQPage` aus `FAQ[lang]` in
  `src/i18n.ts`). `scripts/prerender.mjs` schreibt außerdem `dist/robots.txt` +
  `dist/sitemap.xml` (beide URLs). Die sichtbare FAQ (`<details>`) und das
  „Fazit“-Element kommen aus `App.svelte`/`i18n.ts` und liegen damit ebenfalls im
  SSR-Output.
- **Tests:** `tests/seo.test.mjs` prüft `dist/` (skip ohne Build: `#app`-Markup,
  `<h1>`, Modellnamen, JSON-LD, Sprachdateien, robots/sitemap).
  `scripts/smoke.mjs` prüft nach dem Build per HTTP `/`, `/de/`, `robots.txt`,
  `sitemap.xml`, `<h1>`, JSON-LD und einen vorgerenderten Modellnamen; sie prüft
  zusätzlich Artefakte (`CNAME`, `data/latest.json`) und referenzierte Assets ohne
  Browser.
