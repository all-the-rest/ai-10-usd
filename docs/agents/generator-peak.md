# AI for $10 — Generator und Peak-Daten (Details)

Nur lesen, wenn du `scripts/build-comparison.mjs`, `scripts/comparison-core.mjs`,
`scripts/model-map.mjs`, `scripts/normalize.mjs`, `data/model-map.json` oder die
Peak-Auswertung (`src/lib/peak.ts`, `src/PeakCell.svelte`, `src/lib/clock.svelte.ts`,
`src/lib/share.ts`) änderst. Die verbindlichen Kurzregeln stehen in `AGENTS.md`.

## Generator-Struktur

- `scripts/build-comparison.mjs` ist der schlanke Runner (Fetch, Modell-Map laden,
  Schreiben). Die gesamte Rechenlogik — Konstanten und pure Funktionen bis zur
  Pipeline `buildComparison(openCodeData, commandCodeData, modelMap)` — lebt
  exportiert in `scripts/comparison-core.mjs` (ohne Network/IO → direkt unit-testbar
  statt Mirror-Tests).
- **Konstanten:** `COMMAND_CODE_PAID_PRICE = 10.77`. Normalisierung Command Code:
  `requests × 10 / paidPrice`; OpenCode Go ist bereits $10 → keine Skalierung.
- **Token-Statistik** (durchschnittliche Anfragen pro Monat je Modell): Für beide
  Provider gilt `requests = allowance / requestCost` (Allowance und Kosten pro
  Anfrage in USD). Die Allowance ist bei OpenCode Go `model.usage`, bei Command
  Code `allowances.goat → plan.defaultAllowance → plan.creditsMonthly`. Die
  Kosten verwenden die jeweiligen Modellpreise und das `pattern` der **ersten**
  OpenCode-Go-Zeile in der Vergleichsgruppe (`group.openCodeGo[0]?.pattern`);
  nur wenn es dort fehlt oder keine Go-Zeile vorliegt, gilt
  `AVERAGE_MESSAGE_PATTERN = 800/50000/162` (spätere Go-Zeilen werden nicht
  durchsucht). Das Muster enthält Input-,
  Cached-Read- und Output-Tokens pro Anfrage. Input wird mit 5% Input-Preis und
  95% Cached-Write-Preis berechnet (fehlender Cached-Write-Preis fällt auf den
  Input-Preis zurück); Cached und Output verwenden ihre jeweiligen Preise.
- **`$10`-normalisierte Requests** je Modell (`normalizedRequestsPer10`) sind die
  Vergleichsbasis der Tabelle.
- **Draw-Regel:** relative Differenz < 10% (`DRAW_THRESHOLD_PERCENT = 10`) →
  `winner: "draw"` bei zwei endlichen Angeboten. `normalizedDifference` ist der
  absolute Request-Abstand; er kann 0 (gleich viele Requests) oder null (kein
  endlicher Vergleich, etwa bei unbegrenztem Angebot oder unmatched row) sein.
  `advantagePercent` ist relativ zum schlechteren endlichen Plan. „Big gap“ ab
  ≥ 35% Vorsprung.
- **Varianten:** Peak/Off-Peak (DeepSeek V4 Pro/Flash) bleiben **getrennte Zeilen**
  mit Labels `(Peak)`/`(Off-Peak)`. Weitere Varianten derselben Familie werden
  arithmetisch gemittelt. `variantCount` zählt die finite/paid Gruppe, wenn sie
  einen Wert liefert; andernfalls zählt es bei einem unlimited-only Ergebnis
  die Free-Gruppe. Es gibt keine separate `averageFamilyRequests`-Funktion.
- **Matching:** kanonische Aliase in `data/model-map.json` (inkl. `hy3`/`tencenthy3`);
  `normalizeName`, `canonicalName` und `displayNameOf` in `scripts/model-map.mjs`
  (exportiert, unit-getestet). **Pro-Quelle-Überschreibungen** (`sourceAliases`)
  gewinnen vor den globalen `aliases`. `prettyNames` liefert das Anzeige-Label
  abweichend vom Quellnamen. `ignoredNames` und Goat-unverfügbare CC-Modelle
  werden ausgelassen. In-Katalog-Free-Zeilen bleiben enthalten: OpenCode Go ist
  bei `usage == null` unbegrenzt; Command Code nur bei `deal.free === true`
  (100%-Deal), nicht bei einem gewöhnlichen Rabatt. OpenCode-Zen-`freeModels`
  liegen separat und erreichen den Generator nicht. Hat eine Modellfamilie auf
  einer Seite sowohl freie als auch endliche Varianten, gilt die Seite als
  unbegrenzt; der endliche aggregierte Wert bleibt als Unterzeile erhalten.
  CC-Modelle ohne OpenCode-Pendant und OpenCode-only-Modelle bleiben als
  `status: "openCodeGoOnly"` /
  `"commandCodeOnly"` enthalten. Bei einer unmatched unlimited row bleiben
  `normalizedDifference` und `advantagePercent` null, aber `winner` nennt den
  Provider des unbegrenzten Angebots.
- Ausgabe `public/data/latest.json`: `schemaVersion`, `generatedAt`,
  `targetMonthlyPrice`, `sources`, `methodology`, Peak-Felder, `rows`,
  `statistics`, `warnings`; es gibt **kein** Top-Level-`plans`. `statistics`
  enthält u. a. `matchedModels`, `winnerCounts` und `biggestDifferences`; diese
  Liste enthält vollständige Rows, unbegrenzte Seiten zuerst und danach
  absteigend nach `advantagePercent`. Fehlerhafter Fetch eines Trackers →
  `process.exit(1)` → CI rot.
- **OG-Share-Snapshot:** `pnpm build` läuft über den `prebuild`-Hook
  `node scripts/build-share.mjs` (Layout-Mirror von `src/lib/share.ts`, OG
  1200×630 → `public/share/og.png`); braucht vorher `public/data/latest.json`
  (also `pnpm generate` zuerst).

## Peak-Angaben (`peakWindows` / `peakRules` / `holidayCalendars`)

Der Consumer-Vertrag ist im eingecheckten `src/types.ts` definiert (`PeakRule`,
`HolidayCalendar`, `ComparisonData`). Producer-Schema und Tests stehen im
[OCGO-Scraper](https://github.com/all-the-rest/ocgo-price-tracker/blob/main/scripts/scrape.mjs)
und den [OCGO-Scraper-Tests](https://github.com/all-the-rest/ocgo-price-tracker/blob/main/tests/scrape.test.mjs).
Die Tracker haben gemeinsame Peak-Felder, aber eigenständige Validierung. Form:
`peakRules` + `holidayCalendars`; ältere Deploys liefern noch `peakHours` (Legacy).
`ai-10-usd` ist **dual-tolerant** und bricht mit keiner der beiden Formen.
Alle Peak-Felder sind **provider-dimensioniert** (`{ openCodeGo, commandCode }`) —
jede Spalte der Vergleichstabelle zeigt die Zeiten **ihres** Anbieters.

- `scripts/normalize.mjs` reicht **alle drei** Felder verbatim durch (`?? null`):
  `peakHours` (Legacy), `peakRules`, `holidayCalendars`. **Keine** Umrechnung von
  Legacy-Stunden auf Wochentage (Hausregel: lieber sichtbar „unbekannt“ als falsch).
- `buildComparison` (`scripts/comparison-core.mjs`) schreibt `peakWindows`
  (**Legacy-only**, aus `peakHours`), `peakRules` und `holidayCalendars` je Provider;
  leere Map bei Regeln/Fenstern → `null` (`orNull`). Nur `peakWindows`- und
  `peakRules`-Einträge werden über `capturePeakForProvider` **umgehängt** auf den
  Key, den die UI aus `sourceName` bildet (`peakKeyOf(prettyName(model.name))`:
  lowercase, alle Nicht-Alphanumerika entfernen). `holidayCalendars` werden
  dagegen je Provider unverändert durchgereicht.
- `PeakRule` / `HolidayCalendar` / `ProviderPeakData<T>` in `src/types.ts`
  beschreiben die Consumer-Form (`days` = ISO-Wochentage 1=Mo…7=So,
  `windowsUtc`, IANA-`timezone`), nicht identische Producer-Validierungen.
  OCGO leitet `timezone` aus `utc_days` ab; DeepSeek-Regeln im aktuellen OCGO-
  Snapshot verwenden `UTC`.
- **Auswertung an einer Stelle:** `src/lib/peak.ts` (`resolvePeak`, `isPeakAt`,
  `isBeforeEffectiveFrom`, `nextTransition`, `localPeakByWeekday`,
  `formatLocalScope`/`formatDayScope`/`formatUtcWindows`/`timezoneLabel`).
  Semantik: Feiertag (in `rule.timezone`) → Off-Peak; sonst Peak, wenn Wochentag ∈
  `peak.days` (in `rule.timezone` bewertet) **und** UTC-Stunde ∈ `windowsUtc`; vor
  `effectiveFrom` kein Peak. **Kein 调休/`isWorkday`** (ein Ausgleichs-Samstag bleibt
  Off-Peak). Die Auswertung ist mit `ocgo-price-tracker`/`cc-price-tracker`
  identisch gehalten.
- `src/PeakCell.svelte` sitzt **in** der Provider-Zelle (keine eigene Spalte): Chip
  „jetzt Peak“/„now peak“ **nur** bei aktivem Peak; Countdown bis zum nächsten
  Wechsel; Lookup über `resolvePeak(data, provider, sourceName)` (Provider +
  `sourceName`), sodass jede Zelle die Zeiten **ihres** Anbieters zeigt.
  - Das prerenderte HTML zeigt die UTC/Provider-Zeile; nach der Hydration ersetzt
    `Intl…timeZone` sie durch die **lokalen** Fenster. Lokale Fenster aus
    `localPeakByWeekday` **ableiten** (jede lokale Stunde über `isPeakAt` bewerten),
    **nicht** per Offset addieren. Der Tooltip nennt nach der Hydration **beide**
    Zeilen (lokal + UTC/Provider-Referenz).
  - `formatLocalScope` fasst gleichbleibende Intervalle über aufeinanderfolgende
    Tage zusammen (`Mo–Fr 03:00–06:00 + 08:00–12:00`) und schreibt bei täglich
    identischem Muster `täglich 00:00–02:00 + 18:00–24:00` — **mit** Fenstern (nie
    das nackte Wort).
- **Zeilen-Dimmung analog zum OpenCode-Go-Projekt:** `src/App.svelte`
  `rowTierInactive(row)` + `rowClass` hängen `opacity-50` an die **ganze `<tr>`** —
  dieselbe Logik wie `isTierActive` in `ocgo-price-tracker` (`PeakIndicator.tsx`).
  Eine „Peak“-Zeile ist wirksam, wenn gerade Peak ist, eine „Off-Peak“-Zeile, wenn
  gerade **kein** Peak ist; die jeweils **inaktive** Stufe wird heruntergestuft. Die
  Stufe kommt aus dem `displayName`-Suffix; Basis-Zeilen ohne Suffix und Zeilen ganz
  ohne Regel werden nie gedimmt. Bei mehreren Providern gilt die Zeile als wirksam,
  sobald **ein** Provider dieser Stufe wirkt.
- **Hydration-sichere Uhr:** `src/lib/clock.svelte.ts` startet mit dem Build-Stempel
  (`src/lib/buildInfo.ts` → `__BUILD_TIME_ISO__`, per Vite-`define`) und schaltet erst
  in `onMount` (`startPeakClock`) auf `Date.now()` — Server- und erster
  Client-Render sind zeichengleich. `__setPeakNow` ist der Test-Hook.
- `src/lib/share.ts`: die Share-Card zeigt **nur** die UTC-Fensterzeile
  (Portrait-Badge + Constraints), **keinen** Wochentags-/Feiertags-Scope.
  `peakWindowsOf` ist provider-dimensioniert, aggregiert über beide Provider (erste
  nicht-leere Menge gewinnt) und liest das Fenster aus `peakWindows` (Legacy
  `peakHours`) **oder** `peakRules[..].peak.windowsUtc` (neue Form).
- **Lokale Validierung:** `scripts/build-comparison.mjs` liest die Quellen per
  `OPEN_CODE_URL` / `COMMAND_CODE_URL` (Default: die Live-URLs). Für den Bau gegen
  die neuen `peakRules` aus den lokalen Dev-Servern:
  `OPEN_CODE_URL=http://localhost:5173/data/latest.json COMMAND_CODE_URL=http://localhost:5174/data/latest.json pnpm build`.
