# StemDock — FAQ & Fehlerbehebung / Troubleshooting

**Deutsch** · [English below](#english)

---

## Deutsch

### 1. Fehler beim Installieren des Zusatzpakets (Stem-Trennung)

In StemDock erscheint oben eine rote Fehlerkarte:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ ⚠️  Das hat nicht geklappt                                                   │
│                                                                              │
│ Anlegen der Umgebung fehlgeschlagen: [Fehlermeldung]                         │
│                                                                              │
│ ▼ Details                                                                    │
│   File "<frozen importlib._bootstrap_external>", line 1524, in find_spec     │
│   File "<frozen importlib._bootstrap_external>", line 1498, in _get_spec     │
│   File "<frozen importlib._bootstrap_external>", line 1601, in find_spec     │
│   File "<frozen importlib._bootstrap_external>", line 1644, in _fill_cache   │
│   OSError: [Errno 34] Result too large: ...                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Woher kommt diese Meldung?
* **"Das hat nicht geklappt"** ist die Titelzeile der StemDock-Fehlerkarte.
* **"Anlegen der Umgebung fehlgeschlagen"** meldet das StemDock-Backend, wenn der Befehl `python -m venv` fehlschlägt.
* Unter **"Details"** steht der eigentliche Systemfehler von macOS: `OSError: [Errno 34] Result too large`.

#### Ursache:
macOS blockiert das Anlegen der Python-Umgebung über ein Sicherheitsfeature namens **App Translocation** (Gatekeeper). Dies passiert, wenn StemDock:
* direkt aus der heruntergeladenen `.dmg`-Datei gestartet wird,
* direkt im Ordner **Downloads** liegt, oder
* in einem **eigenen Ordner auf einer separaten Partition oder externen Festplatte** liegt.

In diesen Fällen führt macOS die App in einer schreibgeschützten Schein-Sandbox (`/private/var/folders/.../AppTranslocation/`) aus. Beim Versuch, die Python-Umgebung einzurichten, bricht das Einlesen der Systempfade mit dem POSIX-Fehler `Errno 34 (Result too large)` ab.

#### Lösungen:

##### Lösung A: StemDock in den Programme-Ordner verschieben (Empfohlen)
1. Beende StemDock.
2. Ziehe `StemDock.app` im Finder in den Hauptordner **Programme** (`/Applications`).
3. Starte StemDock aus dem Programme-Ordner. Beim Verschieben in `/Applications` deaktiviert macOS die App Translocation automatisch und dauerhaft.

##### Lösung B: Wenn StemDock auf der separaten Partition / Festplatte bleiben soll
Auf externen Partitionen hebt macOS die Quarantäne nicht automatisch auf. Du kannst sie dort einmalig per Terminal freigeben:

1. Öffne das macOS-**Terminal** (*Programme > Dienstprogramme > Terminal*).
2. Tippe folgenden Befehl ein (mit Leerzeichen am Ende):
   ```bash
   xattr -cr 
   ```
3. Ziehe nun die **`StemDock.app` per Drag & Drop aus dem Finder direkt in das Terminalfenster** (macOS setzt den genauen Pfad zu deiner Partition automatisch ein).
4. Drücke **Enter**.

*(Im Terminal steht dann z. B.: `xattr -cr /Pfad/zu/StemDock.app`)*.

Danach hebt macOS die Blockade dauerhaft auf. Starte StemDock und klicke in den Einstellungen erneut auf **Zusatzpaket installieren**.

---

### 2. Sollte man das `xattr`-Quarantäne-Attribut später wieder aktivieren?

**Nein, das ist weder nötig noch sinnvoll:**
* **Normaler Standardzustand:** Jede Mac-App (wie Spotify, VLC, Chrome etc.) verliert das Quarantäne-Attribut bei der regulären Installation. Eine App ohne Quarantäne-Flag ist der ganz normale Standard auf jedem Mac.
* **Gefahr von Abbrüchen:** Würdest du das Flag künstlich wieder auf die App setzen, würde macOS StemDock beim nächsten Start sofort wieder in die Translocation-Sandbox sperren. Die spätere Stem-Trennung von Tracks könnte dann fehlschlagen.

---

### 3. "StemDock ist beschädigt" oder "Kein verifizierter Entwickler"

#### Erscheinungsbild:
macOS verweigert beim ersten Start das Öffnen der App mit einem Sicherheitshinweis.

#### Ursache:
StemDock ist ein kostenloses Bastelprojekt und nicht mit einem kostenpflichtigen Apple-Entwicklerzertifikat notarisiert.

#### Lösung:
* **Per Rechtsklick öffnen:** Mache einen Rechtsklick (oder `Control` + Klick) auf `StemDock.app`, wähle **Öffnen** und klicke im Dialog auf **Öffnen**.
* **Über die Systemeinstellungen:** Gehe zu **Systemeinstellungen > Datenschutz & Sicherheit**, scrolle nach unten und klicke bei StemDock auf **Dennoch öffnen**.

---

### 4. "Kein passendes Python gefunden"

#### Erscheinungsbild:
StemDock meldet, dass für das Zusatzpaket kein passendes Python gefunden wurde.

#### Ursache:
Für Demucs und PyTorch wird ein offizielles 64-Bit Python der Versionen **3.10 bis 3.12** benötigt. Das Apple-System-Python (3.9) oder neuere Versionen (3.13+) sind mit PyTorch auf macOS aktuell noch nicht kompatibel.

#### Lösung:
* Lade den offiziellen macOS-Installer für **Python 3.12** von [python.org/downloads/macos](https://www.python.org/downloads/macos/) herunter und installiere ihn.
* Starte StemDock danach neu – Python wird automatisch erkannt.

---

### 5. Fehler beim Stem-Trennen: "ffmpeg not found (install it, e.g. brew install ffmpeg, or set CDJ_FFMPEG)"

#### Erscheinungsbild:
Beim Trennen eines Songs bricht der Vorgang mit folgender Meldung ab:
`ffmpeg not found (install it, e.g. 'brew install ffmpeg', or set CDJ_FFMPEG)`.

#### Ursache:
Um komprimierte Audiodateien (MP3, AAC/M4A, FLAC, AIFF etc.) vor der KI-Trennung zeit- und phasengenau in unkomprimiertes WAV zu dekodieren, benötigt StemDock das Open-Source-Audiowerkzeug `ffmpeg`.
*(Tipp: Reine unkomprimierte `.wav`-Dateien funktionieren in StemDock auch komplett ohne ffmpeg!)*

Auf Macs ohne Entwickler-Tools ist `ffmpeg` standardmäßig nicht vorinstalliert.

#### Lösung für macOS:
* **Option A (Homebrew – empfohlen):**
  Öffne das Terminal und gib ein:
  ```bash
  brew install ffmpeg
  ```
  *(StemDock erkennt die Pfade von Homebrew auf Apple Silicon unter `/opt/homebrew/bin/ffmpeg` sowie auf Intel-Macs unter `/usr/local/bin/ffmpeg` automatisch).*

* **Option B (Manuell ohne Homebrew):**
  1. Lade eine fertige `ffmpeg`-Binary für macOS herunter (z. B. von [evermeet.cx/ffmpeg](https://evermeet.cx/ffmpeg/)).
  2. Entpacke das Archiv und lege die Datei `ffmpeg` in `/usr/local/bin/ffmpeg` ab.
  3. Mache sie im Terminal mit `chmod +x /usr/local/bin/ffmpeg` ausführbar.

* **Option C (Schnelltest ohne Installation):**
  Verwende zum Testen eine `.wav`-Datei. Diese liest StemDock direkt ohne externe Abhängigkeiten ein.

#### Lösung für Windows:
* **Option A:** Im Terminal (`cmd` oder PowerShell):
  ```cmd
  winget install Gyan.FFmpeg
  ```
* **Option B:** Lade das `ffmpeg`-ZIP von [gyan.dev/ffmpeg/builds/](https://www.gyan.dev/ffmpeg/builds/) herunter und kopiere `ffmpeg.exe` direkt in denselben Ordner wie `StemDock.exe`.

### 6. Neue Titel oder Playlisten fehlen am CDJ (STEM MODE an)

#### Ursache:
Mit **STEM MODE an** liest der Player `PIONEER/rekordbox/exstem.pdb` statt `export.pdb`. Diese Datei schreibt nur StemDock, als Momentaufnahme des damaligen Exports. Hast du danach neu aus rekordbox exportiert, fehlen neue Titel und Playlisten.

#### Lösung:
* In StemDock den Stick wählen. Ist der Stem-Export älter als der rekordbox-Export, erscheint oben auf der PREP-Seite ein Hinweis: **Stick aktualisieren** klicken. Layer und Sample-Packs bleiben, die alte `exstem.pdb` bleibt als `.bak`. Stehen Titel mit Layern nicht mehr im Export, fragt StemDock vor dem Löschen deren Layer nach. Das gilt auch für neue **FLAC-Titel** (16/24 Bit, 44,1/48 kHz, Blockgröße bis 4608, anderes FLAC wird abgelehnt). Wer mit 0.15/0.16 aktualisiert hat und am CDJ „communication error“ sieht: mit 0.17 oder neuer noch einmal **Stick aktualisieren**.
* Oder am Player in UTILITY **STEM MODE aus** (wirkt nach Neustart): dann zeigt er den normalen Export ohne Stems.

---

### 7. Alte Stem-Titel (aus 0.22 oder älter) spielen nur noch als normale Titel

#### Ursache:
Seit **StemDock 0.23** nutzt die Firmware ausschließlich das verlustfrei gepackte Format **STM5** (~30 statt 53 MB je Minute). Ältere `.cst`-Dateien (Format aus 0.22 oder älter) werden am CDJ wie normale 16-Bit-AIFF-Titel ohne Stems abgespielt.

#### Lösung:
* Wähle den Stick in StemDock (PREP) und klicke im Hinweis auf **Auf STM5 umwandeln**: die Layer werden verlustfrei umgewandelt, neu trennen ist nicht nötig. Nur sehr alte Layer (0.14 bis 0.19) müssen neu getrennt werden.

---

### 8. DISC EJECT wirft keine CD aus / TOUCH/BRAKE & RELEASE/START ändern keine Vinyl-Geschwindigkeit

#### Ursache:
In `UTILITY` ist **FX MODE = ON** aktiv. Dann schaltet **DISC EJECT** den gewählten **MASTER FX** an/aus (LED leuchtet bei aktivem Effekt), und beide Regler steuern die Effektparameter (die zuletzt eingestellten Vinyl-Brake-Werte bleiben eingefroren gespeichert).

#### Lösung:
* Schalte in `UTILITY` **FX MODE** auf **OFF**: dann arbeiten **DISC EJECT** und beide Regler wieder wie im Original (auch die Bootloader-Kombination `USB STOP + EJECT` beim Einschalten funktioniert immer). Zum Ändern der gespeicherten Vinyl-Brake-Werte kurz auf `OFF`, Regler einstellen, wieder auf `ON`.

---

<a name="english"></a>
## English

### 1. Error installing the add-on (Stem Separation)

A red/orange notice card appears in StemDock:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ ⚠️  That didn't work / Das hat nicht geklappt                                │
│                                                                              │
│ Anlegen der Umgebung fehlgeschlagen: [Error message]                         │
│                                                                              │
│ ▼ Details                                                                    │
│   File "<frozen importlib._bootstrap_external>", line 1524, in find_spec     │
│   File "<frozen importlib._bootstrap_external>", line 1498, in _get_spec     │
│   File "<frozen importlib._bootstrap_external>", line 1601, in find_spec     │
│   File "<frozen importlib._bootstrap_external>", line 1644, in _fill_cache   │
│   OSError: [Errno 34] Result too large: ...                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

#### Where does this text come from?
* **"Das hat nicht geklappt" / "That didn't work"** is the title of the StemDock error notice card.
* **"Anlegen der Umgebung fehlgeschlagen"** is produced by StemDock when `python -m venv` fails to create the virtual environment.
* Clicking **"Details"** reveals the underlying macOS exception: `OSError: [Errno 34] Result too large`.

#### Cause:
macOS isolates downloaded applications using **App Translocation** (Gatekeeper) if StemDock is:
* opened directly from the mounted `.dmg` disk image,
* opened directly inside the **Downloads** folder, or
* stored in a **custom folder on a separate partition or external drive**.

In this mode, macOS runs the application from a read-only sandboxed path (`/private/var/folders/.../AppTranslocation/`). When Python tries to initialize the environment (`python -m venv`), directory scanning fails with POSIX `Errno 34 (Result too large / ERANGE)`.

#### Solutions:

##### Solution A: Move StemDock to Applications (Recommended)
1. Quit StemDock.
2. Drag `StemDock.app` into your macOS **Applications** folder (`/Applications`).
3. Launch StemDock from Applications. Moving an app to Applications clears App Translocation automatically.

##### Solution B: If keeping the app on a separate partition or external drive
macOS only clears App Translocation automatically when moving to `/Applications`. If you want to keep StemDock on your custom partition, clear the quarantine attribute via Terminal:

1. Open **Terminal** (*Applications > Utilities > Terminal*).
2. Type the following command (include the trailing space!):
   ```bash
   xattr -cr 
   ```
3. Drag and drop **`StemDock.app` from Finder directly into the Terminal window** (macOS fills in the exact path automatically).
4. Press **Enter**.

*(Example: `xattr -cr /path/to/StemDock.app`)*.

This permanently lifts the translocation sandbox. Relaunch StemDock and click **Install Add-on** in Settings again.

---

### 2. Should I restore the `xattr` quarantine flag after installation?

**No, this is neither needed nor recommended:**
* **Standard state:** Every regular Mac application (Spotify, Chrome, VLC) loses its quarantine attribute during normal installation.
* **Risk of runtime crashes:** Restoring the flag forces macOS back into the App Translocation sandbox on the next launch, which may cause track separation to fail.

---

### 3. "StemDock is damaged" or "Unidentified Developer" warning

#### Solution:
* **Right-click open:** Right-click (or `Control`-click) `StemDock.app`, choose **Open**, and click **Open** in the dialog.
* **Via System Settings:** Go to **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to StemDock.

---

### 4. "No suitable Python found" for stem separation

#### Solution:
* Download and install **Python 3.12** from [python.org/downloads/macos](https://www.python.org/downloads/macos/).
* Relaunch StemDock; it will automatically discover the Python runtime.

---

### 5. Error during stem separation: "ffmpeg not found (install it, e.g. brew install ffmpeg, or set CDJ_FFMPEG)"

#### Cause:
To decode compressed audio files (MP3, AAC/M4A, FLAC, AIFF, etc.) to uncompressed PCM audio prior to AI stem separation, StemDock uses `ffmpeg`.
*(Tip: Uncompressed `.wav` files work in StemDock without ffmpeg!)*

On standard Mac or Windows systems, `ffmpeg` is not preinstalled.

#### Solution for macOS:
* **Option A (Homebrew - recommended):**
  Open Terminal and run:
  ```bash
  brew install ffmpeg
  ```
  *(StemDock automatically scans both Apple Silicon `/opt/homebrew/bin/ffmpeg` and Intel `/usr/local/bin/ffmpeg`)*.

* **Option B (Manual without Homebrew):**
  1. Download a prebuilt static `ffmpeg` binary for macOS (e.g. from [evermeet.cx/ffmpeg](https://evermeet.cx/ffmpeg/)).
  2. Extract and place the `ffmpeg` executable into `/usr/local/bin/ffmpeg`.
  3. Mark it executable in Terminal: `chmod +x /usr/local/bin/ffmpeg`.

* **Option C (Quick test):**
  Test stem separation with a `.wav` file; WAV audio is read natively without requiring `ffmpeg`.

#### Solution for Windows:
* **Option A:** In Terminal (`cmd` or PowerShell):
  ```cmd
  winget install Gyan.FFmpeg
  ```
* **Option B:** Download prebuilt ffmpeg from [gyan.dev/ffmpeg/builds/](https://www.gyan.dev/ffmpeg/builds/) and place `ffmpeg.exe` directly in the same folder as `StemDock.exe`.

---

### 6. New tracks or playlists are missing on the CDJ (STEM MODE on)

#### Cause:
With **STEM MODE on**, the player reads `PIONEER/rekordbox/exstem.pdb` instead of `export.pdb`. Only StemDock writes this file, as a snapshot of the export at that time. If you exported again from rekordbox afterwards, new tracks and playlists are missing.

#### Solution:
* Choose the stick in StemDock. If the stem export is older than the rekordbox export, a notice appears at the top of the PREP page: click **Update stick**. Layers and sample packs are kept, the old `exstem.pdb` stays as `.bak`. If tracks with layers are no longer in the export, StemDock asks before deleting their layers. The same applies to new **FLAC tracks** (16/24 bit, 44.1/48 kHz, block size up to 4608, other FLAC is rejected). If you updated with 0.15/0.16 and the CDJ shows "communication error": click **Update stick** once more with 0.17 or newer.
* Or switch **STEM MODE off** in UTILITY on the player (takes effect after restart): it then shows the normal export without stems.

---

### 7. Older stem tracks (from 0.22 or older) play only as normal tracks

#### Cause:
Since **StemDock 0.23**, the firmware exclusively reads the losslessly packed **STM5** format (~30 instead of 53 MB per minute). Older `.cst` files (format from 0.22 or earlier) play on the CDJ as normal 16-bit AIFF tracks without stems.

#### Solution:
* Pick the stick in StemDock (PREP) and click **Convert to STM5** in the notice: the layers are converted without loss, no new separation needed. Only very old layers (0.14 to 0.19) have to be separated again.

---

### 8. DISC EJECT does not eject CDs / TOUCH/BRAKE & RELEASE/START do not change vinyl speed

#### Cause:
`UTILITY` -> **FX MODE = ON** is active. In this mode **DISC EJECT** toggles the selected **MASTER FX** (its LED lights while active) and both knobs control the effect parameters (the vinyl brake values active when switching to ON stay saved).

#### Solution:
* Switch **FX MODE** to **OFF** in `UTILITY` to restore the original **DISC EJECT** and vinyl-brake behaviour (the power-on bootloader combo `USB STOP + EJECT` always works). To update the saved vinyl-brake levels, switch to `OFF`, adjust both knobs, and switch back to `ON`.
