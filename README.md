<p align="center">
  <img src="icon-192.png" alt="Hausaufgaben-Puffer-Planer App-Icon" width="96" height="96">
</p>

<h1 align="center">Hausaufgaben-Puffer-Planer</h1>

<p align="center">
  Reizarme, 100 % lokale Offline-WebApp (PWA) zur Hausaufgaben-Strukturierung, Zeitbudgetierung, Klausurplanung und Entlastung im Schulalltag.
</p>

---

## 🚀 Direkt starten oder herunterladen

| Aktion | Link | Hinweis |
| :--- | :--- | :--- |
| 🌐 **WebApp im Browser starten** | [konzept23.github.io/hausaufgaben-planer](https://konzept23.github.io/hausaufgaben-planer/) | Sofort nutzbar über GitHub Pages inkl. Offline-Cache (`sw.js`) |
| 📦 **Offline-Paket (ZIP)** | [Repository als ZIP herunterladen](https://github.com/Konzept23/hausaufgaben-planer/archive/refs/heads/main.zip) | Enthält `index.html`, `manifest.json`, `sw.js`, Icon & Anleitung |
| 📄 **Einzeldatei öffnen** | [index.html](https://github.com/Konzept23/hausaufgaben-planer/blob/main/index.html) | Über „Download raw file“ direkt lokal speicherbar (ohne Server) |
| 📘 **Benutzerhandbuch (PDF)** | [Benutzerhandbuch_Hausaufgaben_Puffer_Planer_v1.6.0.pdf](https://github.com/Konzept23/hausaufgaben-planer/blob/main/Benutzerhandbuch_Hausaufgaben_Puffer_Planer_v1.6.0.pdf) | Ausführliche Anleitung *(aktueller Stand: v1.6.0)* |
| 📝 **Versionshistorie** | [CHANGELOG.md](https://github.com/Konzept23/hausaufgaben-planer/blob/main/CHANGELOG.md) | Übersicht aller dokumentierten Änderungen bis v1.7.0 |

---

## 💡 Worum geht es?

Der **Hausaufgaben-Puffer-Planer** hilft Schülerinnen, Schülern, Eltern und Schulbegleitungen dabei, Hausaufgaben realistisch über die Woche zu verteilen – statt alles auf den letzten Tag zu schieben oder von langen Listen überfordert zu werden.

* **Reizarmes Design:** Klare Kontraste, null ablenkende Animationen, System-Schriftarten, große Touch-Ziele sowie umschaltbarer **Light- und Dark-Mode**.
* **100 % Offline & Zero-Dependency:** Keine Cookies, kein Tracking, keine externen CDNs oder Google Fonts. Alle Daten bleiben ausschließlich lokal im Browser (`localStorage`).

---

## ✨ Wichtigste Funktionen (v1.7.0)

### 🚦 Dynamischer Ampel-Plan & Zeitbudget
* **Automatische Einteilung in drei Zonen:**
  * **ROT:** Pflichtaufgaben für den nächsten Schultag / überfällige Aufgaben.
  * **GELB:** Sinnvolle Puffer-Aufgaben, die noch in dein heutiges Nachmittags-Zeitbudget passen.
  * **GRÜN:** Aufgaben mit genug Vorlauf oder bei bereits vollem Tagesbudget.
* **Echtzeit-Taktung & zwei Planungsbalken:** Zeigt aktuelle Schulstunde / Pause sowie das Nachmittags-Zeitbudget (inkl. Klausur-Puffer) und einen separaten Freistunden-Puffer an.
* **Direktes Vergrößern & Kopieren:** Jede Aufgabe (auch kurze Einträge und erledigte Aufgaben) lässt sich im Lesefenster groß anzeigen und mit einem Klick formatiert für SMS, WhatsApp oder Teams kopieren.
* **Toast-Feedback mit Sofort-Undo:** Nach dem Speichern oder Abhaken erscheint kurz eine Rückmeldung mit direktem **Rückgängig**- und **Korrigieren**-Button.
* **Vokabel- & Kurzlern-Routine:** Kompakte Liste für tägliche 5–10-Minuten-Wiederholungen.

### 🎒 Abgabe- & Pack-Check (erledigte Aufgaben & Schnellzugriff)
* **6. Navigations-Button `🎒 Pack-Check`** (volles `3×2`-Handy-Raster) mit rotem/gelbem Zähler-Badge und Pop-up für bereits erledigte Aufgaben, die **heute** oder **morgen** abgegeben/eingepackt werden müssen.
* **Getrennte Darstellung unter „Bereits erledigte Aufgaben“:**
  * **Oben (immer sichtbar):** Aktive Abgabe-Ampel (**Rot / Gelb / Grün**), ungestrichen und vollflächig antippbar.
  * **Unten (einklappbare Archiv-Jalousie):** Abgelaufene, durchgestrichene Aufgaben.
* **Geschütztes „Archiv aufräumen“:** Löscht im Sammelmodus nur abgelaufene Archiv-Einträge; aktive Abgaben in Rot, Gelb und Grün bleiben geschützt.
* **Optionale Wochenend-Brücke:** In den Einstellungen wählbar, ob Montags-Aufgaben erst ab Sonntag oder schon ab Freitag/Samstag Gelb leuchten.

### 🎯 Klausur- & Test-Radar
* Übersicht anstehender Arbeiten ganz oben, Eingabeformular darunter.
* Automatische Dringlichkeits-Ampel (**Rot** ≤ 3 Tage, **Gelb** 4–7 Tage, **Grün** > 7 Tage / Projekt) und tägliche **Lernpuffer-Reservierung** ab 7 Tage vorher.
* **Doppeltag-Warnung**, **Vollbild-Lesen & Kopieren** sowie Prüf-Markierung (`⚠️ Datum / Stoff prüfen`) für unklare Importtermine.

### 🗓️ Stundenplan, Zeitraster, Schulglocke & Freistunden
* **4 einklappbare Jalousiekacheln** (inkl. „Alle aufklappen / schließen“): Kurzfristiger Ausfall & Fächertausch, Zeitraster & Mittagspausen-Puffer, Tägliches Zeitbudget sowie 8-Stunden-Basisplan für **Woche A & B**.
* **Zeit-Automatik:** Bereits abgelaufene heutige Stunden werden gesperrt und automatisch bereinigt; geplante Freistunden für den nächsten Schultag rücken morgens automatisch auf „Heute“.
* **Halbjahres-Fächerfilter & eigene Fächer:** Auswahllisten zeigen nur deine aktiven Fächer.

### 📥 Sammel-Import per CSV (SB-Talker / Tracker-Schnittstelle)
* Direkter Import-Button oben im Tab **`+ Aufgabe`** sowie kombinierter Export/Import in den Einstellungen (Hausaufgaben **und** Klausuren in einer Excel-kompatiblen UTF-8-CSV mit `;`).
* **CSV Schnell-Prüfliste:** Erkennt `Datum;Fach;Aufgabe;Notiz`, ordnet Kombifächer zu, erkennt Klausuren samt Datum im Text, bietet `Hausaufgabe ↔ Klausur`-Umschalter, Zeiten-Schnell-Chips (`10 / 15 / 30 / 45 Min.`), `×` zum Verwerfen und `⚠️ Prüfen`-Flag.
* **Anhängender Import mit Duplikatsprüfung:** Bestehende Daten werden beim CSV-Import nicht überschrieben.

### 🧪 Erststart, Demo-Modus, Spracheingabe & Anonyme Vorlagen
* **Sauberer Erststart (Empty-State):** Startet leer mit kompaktem Einrichtungsbereich (Stundenplan anlegen, Demo testen, Backup/Vorlage laden oder PIN setzen).
* **Rückstandsloser Demo-Modus:** Markierte Beispiel-Einträge (`isDemo: true`) lassen sich jederzeit vollständig entfernen, ohne eigene Daten zu berühren.
* **Optionale Spracheingabe (`🎤 Einsprechen`):** Nutzt – sofern vom Browser unterstützt – die Web Speech API (`de-DE`) mit klarem Fallback-Hinweis auf das Mikrofon der Handy-Tastatur.
* **Anonymer Vorlagen-Export (`template_only`) & Safe-Join:** Teilt ausschließlich Fächerliste, Zeitraster und A/B-Stundenplan (0 % Aufgaben- oder Klausurdaten); der Safe-Join-Import ergänzt fehlende Fächer und leere Slots ohne Überschreiben.

---

## 📱 Nutzung als App auf dem Smartphone (PWA / Startbildschirm)

Dank `manifest.json` und Service Worker (`sw.js`) lässt sich der Planer wie eine Offline-App installieren und auch im Flugmodus bzw. Funkloch starten:

* **Android (Chrome / Firefox / Edge):**
  1. [konzept23.github.io/hausaufgaben-planer](https://konzept23.github.io/hausaufgaben-planer/) öffnen.
  2. Über das Browser-Menü **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“** wählen.
* **iPhone / iPad (Safari):**
  1. [konzept23.github.io/hausaufgaben-planer](https://konzept23.github.io/hausaufgaben-planer/) in Safari öffnen.
  2. **Teilen-Symbol** → **„Zum Home-Bildschirm“** tippen.
* **Offline-Einzeldatei am PC / lokal:**
  1. `index.html` herunterladen und direkt per Doppelklick im Browser öffnen *(Hinweis: Service Worker und Web Crypto / PIN-Verschlüsselung benötigen HTTPS oder Localhost; im normalen `file://`-Modus läuft der Planer ohne PIN normal weiter)*.

---

## 🛡️ Datenschutz & Sicherheit (DSGVO)

* **100 % Lokal:** Stundenplan, Aufgaben, Klausuren, Vokabeln und Einstellungen liegen ausschließlich im `localStorage` deines Endgeräts – kein Tracking, keine Cookies, keine Server-Übertragung.
* **Optionale PIN-Verschlüsselung (AES-256-GCM):** Aktiviert in den Einstellungen (Akkordeon 3) eine echte lokale Verschlüsselung per Web Crypto API (`PBKDF2` mit SHA-256, 150.000 Iterationen, zufälliger 16-Byte-Salt, frischer 12-Byte-IV pro Speichervorgang). PIN und Schlüssel existieren nur flüchtig im RAM. Inkl. 3×4-Touch-Ziffernblock, optionalem Auto-Lock und verschlüsseltem Tresor-Backup (`.json`).
* **Schutz vor Fehlklicks & Datenverlust:** Alle destruktiven Aktionen (Löschen, Überschreiben durch Backup, Zurücksetzen von Ausfällen, Komplett-Reset) sind über eine zweistufige Sicherheitsabfrage mit **vertauschten Buttons in Stufe 2** abgesichert.
* **GitHub Pages:** Beim Online-Aufruf verarbeitet GitHub technisch bedingt Server-Logfiles (z. B. IP-Adresse); alle danach eingegebenen App-Daten verbleiben vollständig auf deinem Gerät.

---

## 📜 Änderungshistorie (Auszug)

* **v1.7.0:** PWA-Offline-Modus (`manifest.json`, `sw.js`), optionale AES-256-GCM PIN-Verschlüsselung, Spracheingabe (`de-DE` mit Tastatur-Fallback), Toast-Feedback mit Undo & Korrektur, sauberer Erststart & rückstandsloser Demo-Modus, anonymer Vorlagen-Export (Safe-Join), Mobile-Tastatur-/Safe-Area-UX, `visibilitychange`-Datumsprüfung, `showNoticeModal()` statt `alert()` und XSS-Härtung.
* **v1.6.0:** 6. Navigations-Button `🎒 Pack-Check` (`3×2`-Handy-Raster), Stundenplan- & Archiv-Jalousien, geschütztes „Archiv aufräumen“, Android-CSV-Fehlerabfang und zentrales Impressum mit MIT-Lizenz.
* **v1.5.0:** Abgabe- & Pack-Check bei erledigten Aufgaben inkl. optionaler Wochenend-Brücke, CSV Schnell-Prüfliste (SB-Talker-Brücke), Favicon sowie überarbeitetes Impressum/DSGVO.

Alle Details stehen in der **[CHANGELOG.md](CHANGELOG.md)**.

---

## ☕ Projekt freiwillig unterstützen

Der Hausaufgaben-Puffer-Planer ist und bleibt kostenlos, werbefrei und Open Source. Wenn dir die App im Schulalltag hilft und Zeit spart, kannst du die Weiterentwicklung mit einem freiwilligen Dankeschön (virtueller Kaffee) unterstützen:

* [☕ Einen Kaffee ausgeben (Ko-fi)](https://ko-fi.com/DEIN_KOFI_NAME)

---

## 📄 Lizenz & Entwickler

Diese Software steht unter der **MIT-Lizenz** (`Copyright (c) 2026 Heiko Limbeck / Konzept23`) – siehe [LICENSE](LICENSE). Sie darf kostenlos genutzt, weitergegeben und angepasst werden, sofern der Urheber- und Lizenzvermerk erhalten bleibt. Bei eigener Veröffentlichung einer modifizierten Version ist im Impressum der jeweilige Anbieter selbst einzutragen.

* **Entwicklung & Verantwortlich (§ 5 DDG):** Heiko Limbeck (Konzept23), Lindenstraße 61, 53945 Blankenheim, Deutschland
* **Web:** [www.konzept23.de](https://www.konzept23.de)
* **E-Mail:** info@konzept23.de
* **Quellcode & Releases:** [github.com/Konzept23/hausaufgaben-planer](https://github.com/Konzept23/hausaufgaben-planer)
