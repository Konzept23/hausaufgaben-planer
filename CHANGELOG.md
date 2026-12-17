# Changelog – Hausaufgaben-Puffer-Planer

Alle dokumentierten Änderungen am **Hausaufgaben-Puffer-Planer** (`Konzept23/hausaufgaben-planer`).
Das Format orientiert sich an *Keep a Changelog*. Exakte Release-Daten lassen sich lokal über `git tag -l --format="%(refname:short)  %(creatordate:short)"` abrufen.

---

## [v1.7.0] – Aktueller Stand

### Hinzugefügt
- **PWA-Offline-Modus:** Neue `manifest.json` (`display: "standalone"`, Farben `#f3f5f7` / `#2c4c6b`) und eigener Service Worker `sw.js` (`APP_PREFIX = "hausaufgaben-planer-"`, Cache `v1.7.0`, Online-First mit 2,5-Sek.-Timeout und automatischem Cache-Fallback). Einbindung über `<link rel="manifest" href="manifest.json">` sowie Registrierung nur bei HTTPS/Localhost.
- **Optionale Client-seitige PIN-Verschlüsselung (Web Crypto API):**
  - `PBKDF2` (`SHA-256`, 150.000 Iterationen, zufälliger 16-Byte-Salt) und `AES-256-GCM` mit neuem 12-Byte-IV bei jedem Speichervorgang.
  - Sequenzielle Speicher-Warteschlange (`savePromiseChain`) gegen Race Conditions.
  - Sperrbildschirm (Lockscreen) mit großem **3×4-Touch-Ziffernblock**, Notfall-Reset über 2-Stufen-Abfrage sowie PIN-Verwaltung (Einrichten, Ändern, Deaktivieren) im neuen Einstellungs-Akkordeon 3.
  - Live-Status in Header (`🔓 PIN` / `🔒 Sperren`) und Footer (`🔒 AES-256-GCM verschlüsselt` / `🛡️ 100 % Lokal & Offline (PIN optional)`).
  - Optionaler Auto-Lock (5 / 15 / 30 Min. Inaktivität sowie optional nach > 2 Min. Hintergrund-Abwesenheit).
  - Verschlüsseltes Tresor-Backup (`.json` inkl. PIN-Abfrage beim Import) und Klartext-Warnung vor unverschlüsseltem CSV-Export.
  - Secure-Context-Prüfung ohne unsicheren Fallback; DSGVO-Abschnitt um die optionale Speicherverschlüsselung erweitert.
- **Optionale Spracheingabe (`🎤 Einsprechen`):** Web Speech API (`de-DE`) an allen Aufgaben- und Klausur-Textfeldern inkl. klarem Fallback-Hinweis auf das Mikrofon der Smartphone-Tastatur.
- **Toast-Feedback (~5,5 Sek.):** Rückmeldung am unteren Bildschirmrand nach Speichern, Abhaken, Wieder-Öffnen, Klausur- und Lernziel-Eintrag mit direktem **„↩️ Rückgängig“**- und **„✏️ Korrigieren“**-Button.
- **Sauberer Erststart (Empty-State) & Demo-Modus:** App startet leer mit kompakter Willkommenskarte; Beispiel-Stundenplan und Demo-Einträge sind explizit markiert (`isDemo: true`) und jederzeit rückstandslos über die 2-Stufen-Abfrage entfernbar.
- **Anonymer Vorlagen-Export (`template_only`) & Safe-Join-Import:** Exportiert ausschließlich Fächerliste, Zeitraster und A/B-Stundenplan (0 % Aufgaben-/Klausurdaten); der Safe-Join-Import ergänzt fehlende Fächer und leere Stundenplan-Slots, ohne vorhandene Daten zu überschreiben.
- **Original-Zeitstempel & Export-Hinweis:** Unveränderliche Anzeige von `createdTimestamp` im Bearbeiten-Modal sowie Backup-Status-Warnung (`exportedDays` / `lastBackupAt`) bei destruktiven Löschabfragen.
- **Tageswechsel-Refresh (`visibilitychange`):** Aktualisiert Datumsanzeige und abgelaufene Freistunden sofort beim Zurückkehren in die App.
- **Einmal-Migrationsflag (`migratedV170`):** In `sanitizeAndMergeState()` integriert, damit spätere Standard-Erweiterungen bewusste Nutzer-Abwahlen nicht überschreiben.

### Geändert & Verbessert
- **Alle 8 nativen `alert()`-Aufrufe** vollständig durch gestaltete `showNoticeModal()`-Dialoge ersetzt.
- **Doppelte Sicherheitsabfrage mit vertauschten Schaltern (`promptDoubleConfirmation`)** zusätzlich beim Überschreiben durch JSON-Backup-Import sowie beim Zurücksetzen tagesaktueller Ausfälle ergänzt.
- **Smartphone-Tastatur- & Modal-UX:** `max-height: min(85vh, 85dvh)`, `env(safe-area-inset-top/bottom)`, `-webkit-overflow-scrolling: touch`, `overscroll-behavior: contain`, `scroll-padding-bottom` und globaler `focusin`/`focusout`-Helfer.
- **Touch-Schutz vs. Kopierbarkeit:** Globales `user-select: none` auf Bedienelementen/Kacheln; explizites `user-select: text` auf Eingabefeldern, `.reading-content-box` und Rechtstext-Boxen.
- **Cross-Tab-Synchronisation (`storage`-Event):** Erweitert für den verschlüsselten Tresor-Modus.
- **Icon-Cache-Buster:** `<link>`-Tags auf `icon-192.png?v=1.7.0` aktualisiert.
- **Akkordeon-Nummerierung in Einstellungen:** Auf 7 Kacheln angepasst (3 = PIN-Schutz, 4 = Backup & Vorlagen, 5 = CSV, 6 = Impressum/Lizenz, 7 = Datenschutz).

### Behoben
- **XSS-Härtung:** Fehlende `escapeHTML()`-Maskierungen in `renderDailyOverridesEditor()` (Statuszeilen & Fach-Optionen) sowie in `updateAdviceBanner()` (`smartHints`) geschlossen.

---

## [v1.6.0]

### Hinzugefügt
- **6. Navigations-Button `🎒 Pack-Check`:** Ergänzt die Navigation zum vollen `3×2`-Handy-Raster (`6×1` auf Desktop) mit rotem/gelbem Zähler-Badge und öffnet aus jedem Tab heraus ein kompaktes Pop-up für bereits erledigte Aufgaben, die **heute (Rot)** oder **morgen (Gelb)** abgegeben/eingepackt werden müssen (inkl. Antippen zum Nachlesen und Sprunglink zur kompletten Liste).
- **Stundenplan-Reiter als Jalousiekacheln:** Alle 4 Bereiche (*Kurzfristiger Ausfall*, *Zeitraster & Mittagspause*, *Tägliches Zeitbudget*, *Basis-Stundenplan Woche A & B*) als auf- und zuklappbare Akkordeons inkl. „▼ Alle aufklappen“ / „▲ Alle schließen“ (standardmäßig nur *Kurzfristiger Ausfall* geöffnet).
- **Getrennte „Bereits erledigte Aufgaben“:** Aktive Abgabe-Ampel (**Rot / Gelb / Grün**) bleibt immer sichtbar oben; bereits verstrichene, durchgestrichene Aufgaben liegen in einer standardmäßig zugeklappten **Archiv-Jalousie** darunter.
- **Dokumentation:** `README.md` und bearbeitbares Benutzerhandbuch (`Benutzerhandbuch_Hausaufgaben_Puffer_Planer_v1.6.0.pdf`) angelegt.

### Geändert & Verbessert
- **Geschütztes „Archiv aufräumen“:** Löscht als Sammelaktion ausschließlich abgelaufene Aufgaben aus der Archiv-Jalousie; aktive Abgaben in Rot, Gelb und Grün bleiben geschützt (einzelnes Löschen per `×` weiterhin möglich).
- **Zentrale Konstanten & Links:** `APP_VERSION`, `KOFI_URL` und `GITHUB_URL` (aktualisiert auf `Konzept23/hausaufgaben-planer`) einheitlich an den Anfang von Teil 2 verlagert; Versionsnummer wird automatisch im Footer ausgegeben.

### Behoben
- **Android-Fix beim CSV-Import:** Erweiterter Dateifilter (`accept=".csv,text/csv,text/plain"`) sowie `reader.onerror`-Fehlerabfang mit verständlichem Hinweis bei überlangen Dateinamen oder Sonderzeichen.

---

## [v1.5.0]

### Hinzugefügt
- **Abgabe- & Pack-Check bei „Bereits erledigte Aufgaben“:** Automatische Sortierung nach Abgabedatum (**Rot** heute inkl. Schulstunde → **Gelb** morgen → **Grün** später → **Vergangen** ganz unten); Durchstreichen erst nach Ablauf der Abgabefrist; vollflächig antippbar für das Lese-Pop-up.
- **Optionale Wochenend-Brücke:** Umschalter in den Einstellungen, ob Montags-Aufgaben erst ab Sonntag oder bereits ab Freitag/Samstag Gelb erscheinen.
- **CSV Schnell-Prüfliste (SB-Talker / Tracker-Brücke):** Direkter Button „📥 Aufgaben aus CSV einlesen“ im Tab **`+ Aufgabe`**; erkennt `Datum;Fach;Aufgabe;Notiz`, ordnet Kombifächer (z. B. `Religion / Ethik`) zu, erkennt Klausuren samt Datum im Freitext, bietet `Hausaufgabe ↔ Klausur`-Umschalter, Zeiten-Schnell-Chips (`10 | 15 | 30 | 45 Min.`), `×` zum Verwerfen (z. B. Elterninfo) und eine **`⚠️ Prüfen`-Markierung** fürs Klausur-Radar.
- **Favicon / App-Icon (`icon-192.png`)** im `<head>` eingebunden.

### Geändert
- **Impressum, MIT-Lizenz, Unterstützung & DSGVO:** Zentral über `renderLegalContent()` befüllt (Light-/Dark-Mode-taugliches Box-Design), Kontaktdaten aktualisiert (`Lindenstraße 61, 53945 Blankenheim`, `www.konzept23.de`), Ko-fi-Box ohne „Spende“-Formulierung („Einen Kaffee ausgeben (Ko-fi)“), GitHub-Pages- & Externe-Links-Hinweise ergänzt sowie Versionsanzeige im Footer integriert.

---

## [v1.4.1]

### Hinzugefügt
- **Immer vergrößerbar & 1-Klick-Kopieren für Mitschüler:** Jede Aufgaben-Kachel (Rot, Gelb, Grün und erledigte Aufgaben) lässt sich unabhängig von der Textlänge groß öffnen und formatiert für SMS, WhatsApp oder Teams in die Zwischenablage kopieren.
- **Kombinierter CSV-Export & -Import für Hausaufgaben & Klausuren:** Neue Spalte `Typ` (`Hausaufgabe` / `Klausur`) sichert und importiert Klausuren inkl. Datum, Lernstoff und Lernpuffer gemeinsam mit den Hausaufgaben (abwärtskompatibel zu älteren CSV-Dateien ohne `Typ`-Spalte).
- **Ausführliche DIN-A4-Gebrauchsanleitung** für v1.4.1 erstellt.

### Geändert
- **Fehlklick-Schutz beim Klausur-Hinweisbalken:** Der Balken im Ampel-Plan reagiert nicht mehr vollflächig auf Berührungen beim Scrollen – nur noch der abgegrenzte Button **„Klausur-Radar ➔“** rechts öffnet den Reiter.
- **Klausur-Radar-Layout:** Übersicht der anstehenden Arbeiten nach oben verschoben, Eingabeformular nach unten.

### Behoben
- Syntaxfehler am Skriptende (`missing ) after argument list`) behoben.

---

## [Bis v1.4.0] – Dokumentierter Basis-Funktionsumfang

*(Die einzelnen Zwischenschritte vor `v1.4.1` wurden nicht separat protokolliert; folgende Kernfunktionen waren bereits Bestandteil des Ausgangsstands:)*

- Single-File Offline-Architektur (HTML/CSS/JS ohne externe Abhängigkeiten, `localStorage`).
- Reizarmes Ampel-Design (Rot / Gelb / Grün) mit Light- und Dark-Mode.
- Echtzeit-Schulglocke im 8-Stunden-Raster und fortlaufende A/B-Wochenberechnung ab Epochen-Montag.
- Zwei dynamische Budget-Balken (Nachmittags-Zeitbudget inkl. Klausur-Puffer & Freistunden-Puffer).
- Kurzfristiger Ausfall & Fächertausch mit Zeit-Automatik und Auto-Cleanup abgelaufener Stunden.
- Klausur- & Test-Radar mit 7-Tage-Lernpuffer-Reservierung, Doppeltag-Kollisionswarnung und Vollbild-Lese-/Kopierfenster.
- Vokabel- & Kurzlern-Routine sowie Halbjahres-Fächerfilter inkl. eigener Fächer.
- JSON-Komplettsicherung (`.json`), `sanitizeAndMergeState()`, `triggerFileDownload()` (1000-ms-Delay für Android-WebViews), Cross-Tab-Sync (`storage`-Event) und doppelte Sicherheitsabfrage mit vertauschten Schaltern (`promptDoubleConfirmation`).
