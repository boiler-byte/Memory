# Memory v2

Memory mit Bildthemen, Designwechsel, Theme-Editor und lokal gespeichertem Tresor.

## Neu in v2: Tresor

- Im Dialog "Thema erstellen / bearbeiten" befindet sich rechts neben dem Themennamen ein Schloss. Offen bedeutet: normales Thema; geschlossen bedeutet: Thema im Tresor. Die Einstellung wird mit dem Custom-Thema gespeichert.
- Neben dem Merkphase-Schalter gibt es ein separates Schloss für den Tresor. Ohne eingerichtetes Passwort ist er zunächst offen.
- Beim ersten Schließen wird ein Passwort mit Bestätigungsfeld angefordert. Mindestlänge: 1 Zeichen. Beide Eingaben lassen sich über die Augen-Symbole ein- und ausblenden.
- Mit dem Schließen verschwinden Tresor-Themen aus der Themenauswahl und der Bildervorschau. Ihre älteren Ergebnisse werden ausgeblendet; auch deren Highscores werden nicht angezeigt. Die Daten werden nicht gelöscht.
- Zum Öffnen muss das Passwort eingegeben werden. Über "Passwort ändern" kann nach Eingabe des bisherigen Passworts ein neues festgelegt werden.
- Nach dem erstmaligen Einrichten des Passworts ist der Tresor nach dem Neustart der App aus Sicherheitsgründen immer geschlossen. Während der laufenden Sitzung kann er geöffnet bleiben, bis das Schloss wieder geschlossen wird.
- Die Tresor-Markierung wird beim ZIP-Export in `theme.json` mitgegeben und beim ZIP-Import berücksichtigt.

## Speicherung und Datenschutz

Custom-Themes und ihre Tresor-Markierung verbleiben wie bisher in `localStorage` / `IndexedDB` des Browsers. Gespeichert wird **kein Klartextpasswort**, sondern ein mit PBKDF2-SHA-256 und zufälligem Salt abgeleiteter Prüfwert.

**Wichtig:** Der Tresor ist ein Sichtschutz innerhalb der App, **keine Verschlüsselung der Bild- und Ergebnisdaten**. Personen mit Zugriff auf Browserdaten oder Entwicklertools können sie weiterhin auslesen. Bei Verlust des Passworts gibt es keine eingebaute Wiederherstellung.

## Ausführung / Kompatibilität

- `index.html` in einem aktuellen Browser öffnen; für die zuverlässige lokale Datenspeicherung und Installation als PWA vorzugsweise via HTTPS oder `localhost` bereitstellen.
- Bestehende Custom-Themes, Bilder, Ergebnisse und Highscores bleiben erhalten. Bisherige Themen sind standardmäßig nicht im Tresor.
- Die PWA-Cacheversion wurde auf `v2.0.0` erhöht.
- Im aktuellen Paket sind die Standardbilder, Icons und Schriften vorhanden.

## Boiler Room – Paketstand 2026-11-26 (2.0.1)

- Simpsons: 24 vorhandene Bilder, keine Bilddateien entfernt.
- Schnittstellendateien: `manifest.webmanifest`, `boiler-room.json`, `sw.js`.
- Technische Boiler-Room-Version erstmals `1`, da keine frühere technische Boiler-Room-Versionsnummer im Ausgangspaket vorhanden ist. Die bestehende Projektversion v2 wird mit dem Paketstand 2.0.1 fortgeführt; der Service-Worker-Cache wird auf `v2.0.1` erhöht. Bei weiteren veröffentlichten Paketständen muss `version` steigen.
- Erstveröffentlichungsdatum unbekannt (`created: null`); `updated` ist das Datum dieses vorbereiteten Paketstands. Bei späterer Veröffentlichung das tatsächliche Veröffentlichungsdatum eintragen.
- Die explizite Manifest-ID `""` übernimmt gemäß Web-App-Manifest-Standard die bisher implizite, aufgelöste `start_url` (auch bei Bereitstellung in einem Unterverzeichnis). Start-URL und Scope sind unverändert.
- `offline.mode: full` setzt vollständig bereitgestellte lokale Offline-Ressourcen voraus. Der vorhandene Service Worker lädt Themenbilder weiterhin bei Bedarf; er installiert nicht automatisch alle Bilder vorab. Die Symbolschrift-URLs sind ohne Query-String an die tatsächlich vorhandenen Dateien angepasst. Die Ressourcenliste enthält alle 167 Standardbilder sowie die verwendeten Skripte, Schriften, CSS-, HTML-, Manifest-, Worker- und Icon-Dateien.
- Browser-Speicher, Tresor, Theme-Editor und Spiellogik bleiben unverändert. Ein iframe benötigt eine geeignete Origin und die erforderlichen Browser-Berechtigungen (z. B. für Zugriff auf die Zwischenablage und ZIP-Downloads). Die tatsächliche Boiler-Room-Konfiguration muss separat geprüft werden.

### Integrationsprüfung

- Bestanden: v2-JSON-Schema einschließlich Datumsformat; Manifest-Pflichtfelder und unveränderte bisherige Manifestwerte; JavaScript-Syntax (inkl. Inline-Skript und Service Worker); alle 184 gelisteten Dateien und die zusätzliche `boiler-room.json` lokal über HTTP mit unverändertem Dateiinhalt abrufbar; alle 167 Bilder dekodierbar; Simpsons-Bildliste im JavaScript enthält genau die Pfade 1 bis 24.
- Nicht bestätigt: interaktiver Browser-, iframe- und Offline-Test. Die lokale Testnavigation in Chromium wurde durch die Umgebung mit `ERR_BLOCKED_BY_ADMINISTRATOR` blockiert. Die Offline-Einstufung basiert deshalb auf der statischen Prüfung der vollständig lokalen Abhängigkeiten; der eigentliche Boiler-Room-Workspace und die öffentliche Bereitstellung sind noch zu prüfen.
- Bestehende Abweichung außerhalb des Integrationsumfangs: Die Grid-Konfiguration für `harder` hat unterschiedliche Rastergrößen (40 bzw. 42 Plätze bei 40 Karten); unverändert belassen.
