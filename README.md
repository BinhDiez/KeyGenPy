<div align="center">

# 🔐 KeyGenPy

**Professioneller Passwort-Generator mit Dark-Mode-GUI**

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/PySide6-6.x-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://www.qt.io/qt-for-python)
[![Version](https://img.shields.io/badge/Version-2.0.0-blue?style=for-the-badge)](https://github.com/BinhDiez/KeyGenPy/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

**KeyGenPy** ist ein leistungsstarker Passwort-Generator mit einer
übersichtlichen Dark-Mode-GUI. Er erzeugt hochsichere Passwörter mit
einstellbarer Länge, Zeichenzusammensetzung und Sonderzeichen-Häufigkeit.
Zusätzlich bietet er einen Verlauf, Export-Funktionen und
macOS-iCloud-Integration.

<img width="910" height="759" alt="screenshot" src="https://github.com/user-attachments/assets/f4c52b64-4e3d-4d64-a72e-a067469ac0f4" />

---

<details>
<summary><b>📑 Inhaltsverzeichnis</b></summary>

- [Features](#-features)
- [Installation](#-installation)
- [Verwendung](#-verwendung)
- [Tastaturkürzel](#-tastaturkürzel)
- [Download](#-download)
- [Lizenzen](#-lizenzen)
- [Danksagung](#-danksagung)
- [Kontakt](#-kontakt)

</details>

---

## ✨ Features

<details open>
<summary><b>🎲 Passwort-Generierung</b></summary>

- **Länge** von 4 bis 2048 Zeichen
- **Zeichentypen**: Groß-/Kleinbuchstaben, Ziffern, Sonderzeichen
- **Ausschluss** bestimmter Zeichen (z. B. `0O1lI`)
- **Gruppierung** mit Trennzeichen (z. B. `ABCD-1234-EFGH`)
- **Mehrere Passwörter** gleichzeitig generieren (bis zu 20)

</details>

<details>
<summary><b>🔣 Sonderzeichen-Steuerung</b></summary>

Wählen Sie die Häufigkeit der Sonderzeichen im Passwort:

| Modus | Beschreibung |
|---|---|
| `viele (Standard)` | Gleichmäßige Verteilung |
| `wenige` | Ca. 10 % Sonderzeichen |
| `einzelne` | Ca. 5 % Sonderzeichen |
| `eins pro Gruppe` | Genau ein Sonderzeichen pro Gruppe (nur bei Gruppierung > 0) |
| `nur eins` | Genau ein Sonderzeichen im gesamten Passwort |

</details>

<details>
<summary><b>📊 Sicherheits-Bewertung</b></summary>

- **Echtzeit-Berechnung** der Entropie (in Bit)
- **Farbige Stärke-Anzeige** (von 🔴 „Sehr schwach" bis 🟢 „Absolut extrem")
- **Kontextabhängige Hinweise** zur Passwortlänge (PIN-Niveau bis Maximalschutz)
- **Detaillierte Längeninfo** mit Empfehlung zur Nutzung

</details>

<details>
<summary><b>📜 Verlauf & Export</b></summary>

- Alle generierten Passwörter mit **Zeitstempel**
- **Export** als JSON, TXT oder CSV
- **Verlauf löschen** mit Sicherheitsabfrage
- **Manuelles Hinzufügen** über Kontextmenü

</details>

<details>
<summary><b>🍎 macOS-Integration</b></summary>

- **iCloud-Schlüsselbund-Export** als Apple-kompatible CSV
- Import in die macOS-App **„Passwörter"** (für Websites und Apps)
- **Website-Validierung** mit IPv4/IPv6-Unterstützung
- **Benutzername-Merker** für wiederholte Exporte

</details>

<details>
<summary><b>🎨 Oberfläche & Komfort</b></summary>

- **Dark Theme** – augenschonend und modern
- **Automatisches Kopieren** in die Zwischenablage (optional)
- **Update-Prüfung** gegen die GitHub-API
- **Einstellungen** werden automatisch gespeichert (Fenstergeometrie, Länge, Auswahl)
- **Info-Dialog** mit Versionsnummer, Copyright und Lizenz-Übersicht

</details>

<details>
<summary><b>⌨️ Tastaturkürzel</b></summary>

| Kürzel | Aktion |
|---|---|
| `Ctrl+G` | Neues Passwort generieren |
| `Ctrl+Shift+C` | Passwort in Zwischenablage kopieren |
| `Esc` | Fenster schließen |

</details>

---

## 📥 Installation

<details>
<summary><b>Option 1: Fertige Binaries (empfohlen)</b></summary>

Laden Sie die passende Version für Ihr System unter
[**Releases**](https://github.com/BinhDiez/KeyGenPy/releases) herunter.
Siehe auch [Download-Info](#-download).

<details id="download">
<summary>🖥️ Download-Info</summary>

### Download-Versionen 

| Suffix | Betriebssystem / Operating system / Hệ điều hành |
|--------|--------------------------------------------------|
| `_macOS_arm64` | 🍎 Apple Silicon (M1–M4) |
| `_macOS_x86_64` | 🍎 Intel Macs |
| `_windows_x64` | 🪟 Windows 64 Bit |

> ⚠️ **Windows on ARM** wird derzeit nicht unterstützt / not supported / hiện chưa được hỗ trợ.

</details>


<details>
<summary><b>7z-Archive entpacken</b></summary>

Betriebssystem Empfohlene App
🍎 macOS Keka – https://www.keka.io/
🪟 Windows 7-Zip – https://www.7-zip.org/

</details>

<details>
<summary><b>🔑 7z-Passwort</b></summary>

```text
BinhDiez
```

</details>

<details>
<summary><b>🔒 macOS Gatekeeper-Info</b></summary>

KeyGenPy ist derzeit nicht mit einem Apple-Developer-Zertifikat signiert.
Beim ersten Start kann macOS Gatekeeper die Ausführung blockieren.

Vorgehen:

1. App einmal öffnen
2. Warnung schließen
3. Systemeinstellungen → Datenschutz & Sicherheit
4. Ganz nach unten bis zur Warnung „KeyGenPy wurde blockiert…" scrollen
5. „Dennoch öffnen" auswählen
6. Falls erneut gewarnt: nochmal „Dennoch öffnen" + Passwort bestätigen

Alternativ (Terminal):

Falls kein „Dennoch öffnen"-Button erscheint, kann das Quarantäne-Attribut
entfernt werden:

```bash
# App im Programme-Ordner
xattr -d com.apple.quarantine "/Applications/KeyGenPy.app"

# App im Downloads-Ordner
xattr -d com.apple.quarantine "$HOME/Downloads/KeyGenPy.app"

# Allgemein (Pfad anpassen)
xattr -d com.apple.quarantine /Pfad/zu/KeyGenPy.app
```

Danach die App erneut starten.

</details>

---

</details>

<details>
<summary><b>Option 2: Aus dem Quellcode</b></summary>

**Voraussetzungen:** Python 3.9 oder neuer

```bash
# Repository klonen
git clone https://github.com/BinhDiez/KeyGenPy.git
cd KeyGenPy

# Abhängigkeiten installieren
pip install PySide6 requests

# App starten
python KeyGenPy_PySide6.py
```

</details>

---

<details id="Verwendung">
<summary>🚀 Verwendung</summary>
  


<details>
<summary><b>Grundlegende Bedienung</b></summary>

1. Länge und Gruppierung in den Passwort-Einstellungen festlegen
2. Zeichentypen per Checkbox aktivieren/deaktivieren
3. Sonderzeichen-Modus in der Combobox wählen
4. Auf „Neu generieren" klicken (oder Ctrl+G)
5. Passwort erscheint im Anzeigefeld – Klick kopiert es automatisch
6. Optional: „In Zwischenablage"-Button oder automatisches Kopieren aktivieren

</details>

<details>
<summary><b>Erweiterte Optionen</b></summary>

· Ausgeschlossene Zeichen: Bestimmte Zeichen vom Passwort ausschließen (z. B. 0O1lI gegen Verwechslung)
· Mehrere generieren: Bis zu 20 Passwörter gleichzeitig erstellen
· Automatisch kopieren: Passwort direkt nach Generierung in die Zwischenablage

</details>

<details>
<summary><b>Verlauf & Export</b></summary>

Jedes generierte oder manuell übernommene Passwort landet im rechten Bereich
„Passwort-Verlauf". Über den Button „Exportieren" können Sie den
Verlauf als JSON, TXT oder CSV speichern.

Über das Kontextmenü (Rechtsklick auf das Passwort-Feld) können Sie
jedes Passwort manuell in den Verlauf übernehmen.

</details>

<details>
<summary><b>🍎 iCloud-Schlüsselbund (macOS)</b></summary>

Über „In Schlüsselbund" erzeugt KeyGenPy eine Apple-kompatible
CSV-Datei auf dem Desktop:

1. Art des Eintrags wählen: Website / App / WLAN
2. Website-URL eingeben (mit automatischer Validierung)
3. Benutzername angeben
4. CSV wird auf dem Desktop gespeichert
5. Import in „Passwörter"-App: Ablage → Passwörter aus einer Datei importieren

Hinweis: Der Export enthält das Passwort im Klartext. Löschen Sie
die CSV-Datei nach dem Import und leeren Sie den Papierkorb.

</details>

<details>
<summary><b>🔄 Update-Prüfung</b></summary>

Im Info-Dialog (ⓘ-Button oben rechts) können Sie über
„Nach Updates suchen" die neueste Version von GitHub abrufen.
Bei einer neueren Version öffnet sich die Release-Seite im Browser.

</details>
</details>

---

<details id="download">
<summary>🖥️ Download-Info</summary>

### Download-Versionen 

| Suffix | Betriebssystem / Operating system / Hệ điều hành |
|--------|--------------------------------------------------|
| `_macOS_arm64` | 🍎 Apple Silicon (M1–M4) |
| `_macOS_x86_64` | 🍎 Intel Macs |
| `_windows_x64` | 🪟 Windows 64 Bit |

> ⚠️ **Windows on ARM** wird derzeit nicht unterstützt / not supported / hiện chưa được hỗ trợ.

</details>

<details>
<summary><b>7z-Archive entpacken</b></summary>

Betriebssystem Empfohlene App
🍎 macOS Keka – https://www.keka.io/
🪟 Windows 7-Zip – https://www.7-zip.org/

</details>

<details>
<summary><b>🔑 7z-Passwort</b></summary>

```text
BinhDiez
```

</details>

<details>
<summary><b>🔒 macOS Gatekeeper-Info</b></summary>

KeyGenPy ist derzeit nicht mit einem Apple-Developer-Zertifikat signiert.
Beim ersten Start kann macOS Gatekeeper die Ausführung blockieren.

Vorgehen:

1. App einmal öffnen
2. Warnung schließen
3. Systemeinstellungen → Datenschutz & Sicherheit
4. Ganz nach unten bis zur Warnung „KeyGenPy wurde blockiert…" scrollen
5. „Dennoch öffnen" auswählen
6. Falls erneut gewarnt: nochmal „Dennoch öffnen" + Passwort bestätigen

Alternativ (Terminal):

Falls kein „Dennoch öffnen"-Button erscheint, kann das Quarantäne-Attribut
entfernt werden:

```bash
# App im Programme-Ordner
xattr -d com.apple.quarantine "/Applications/KeyGenPy.app"

# App im Downloads-Ordner
xattr -d com.apple.quarantine "$HOME/Downloads/KeyGenPy.app"

# Allgemein (Pfad anpassen)
xattr -d com.apple.quarantine /Pfad/zu/KeyGenPy.app
```

Danach die App erneut starten.

</details>

---

<details id="Lizenzen">
<summary>🛡️ Lizenzen</summary>

  
<details>
<summary><b>MIT-Lizenz (KeyGenPy)</b></summary>

```text
MIT License

Copyright (c) 2026 BinhDiez

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Der vollständige Text liegt außerdem in LICENSE.

</details>

<details>
<summary><b>PySide6 – LGPLv3</b></summary>

KeyGenPy verwendet PySide6, das offizielle Python-Binding für das
Qt-Framework.

· Hersteller: The Qt Company Ltd.
· Lizenz: GNU Lesser General Public License v3 (LGPLv3)
· Projektseite: https://www.qt.io/qt-for-python
· Quellcode: https://code.qt.io/cgit/pyside/pyside-setup.git/
· Vollständiger Lizenztext: licenses/LICENSE_LGPLv3.txt
· Online: https://www.gnu.org/licenses/lgpl-3.0.txt

Da PySide6 dynamisch eingebunden wird (nicht in KeyGenPy hineinkompiliert),
kann KeyGenPy selbst unter der MIT-Lizenz veröffentlicht werden. Nutzer haben
die Möglichkeit, PySide6 durch eine eigene, kompatible Version zu ersetzen.

</details>

<details>
<summary><b>requests – Apache License 2.0</b></summary>

KeyGenPy verwendet requests für die optionale Update-Prüfung gegen die
GitHub-API.

· Autor: Kenneth Reitz und Mitwirkende
· Lizenz: Apache License 2.0
· Projektseite: https://requests.readthedocs.io/
· Quellcode: https://github.com/psf/requests
· Vollständiger Lizenztext: licenses/LICENSE_APACHE2.txt
· Online: https://www.apache.org/licenses/LICENSE-2.0

Die Apache-2.0-Lizenz verlangt, dass der vollständige Lizenztext beigefügt
wird. Bei fehlender Internetverbindung oder wenn die Update-Funktion nicht
genutzt wird, findet keine Datenübertragung statt.

</details>

<details>
<summary><b>Übersicht aller Drittanbieter</b></summary>

Bibliothek Lizenz Verwendung in KeyGenPy
PySide6 LGPLv3 GUI-Framework
requests Apache 2.0 HTTP-Client für Update-Check

Die vollständigen Lizenztexte liegen im Verzeichnis
licenses/ und sind in
THIRD_PARTY_LICENSES.md dokumentiert.

</details>
</details>

---

<details id="Danksagung">
<summary>🙏 Danksagung</summary>


KeyGenPy wäre ohne die folgenden Open-Source-Projekte und die Community
nicht möglich:

<details>
<summary><b>Abhängigkeiten</b></summary>

· PySide6 — The Qt Company Ltd.
  Das offizielle Python-Binding für das Qt-Framework. Bildet die Grundlage
  der gesamten Benutzeroberfläche. Lizenziert unter LGPLv3.
· requests — Kenneth Reitz &
  Mitwirkende. HTTP-Bibliothek für Python, die für die Update-Prüfung
  gegen die GitHub-API verwendet wird. Lizenziert unter Apache 2.0.

</details>

<details>
<summary><b>Inspiration & Vorbilder</b></summary>

· Der Open-Source-Gemeinschaft für zahlreiche Passwortgeneratoren, deren
  Funktionsumfang und Gestaltung als Inspiration dienten.
· Der Qt-Community für Beispiele, Dokumentation und Hilfestellung im Forum.

</details>

<details>
<summary><b>Besonderer Dank</b></summary>

· Allen Nutzerinnen und Nutzern, die durch Feedback, Bug-Reports und
  Verbesserungsvorschläge zur Weiterentwicklung beigetragen haben.
· Den Mitwirkenden an Python, Qt und der Open-Source-Bewegung im
  Allgemeinen — ohne deren Arbeit wäre dieses Projekt nicht möglich.

</details>

<details>
<summary><b>Lizenz-Hinweis</b></summary>

Die vollständigen Lizenztexte aller verwendeten Bibliotheken befinden sich
im Verzeichnis licenses/ und in der Datei
THIRD_PARTY_LICENSES.md.

</details>
</details>

---

📞 Kontakt

<details>
<summary><b>Fragen oder Anregungen?</b></summary>

Bei Fragen, Ideen oder Fehlermeldungen öffnen Sie bitte ein
Issue auf GitHub.

</details>

---

<div align="center">

Viel Spaß mit KeyGenPy – sichere Passwörter leicht gemacht! 🔐

</div>
