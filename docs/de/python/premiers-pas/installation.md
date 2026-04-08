# Python installieren

!!! tip "Ziel"
    Am Ende dieser Lektion hast du Python auf deinem Rechner installiert und weißt, wie du ein Terminal öffnest, um zu überprüfen, dass alles funktioniert.

## Warum Python installieren ?

Python ist eine **interpretierte** Sprache: du schreibst Text in eine `.py`-Datei, und Python liest und führt sie Zeile für Zeile aus. Damit das funktioniert, muss zuerst der Python-Interpreter auf deinem Rechner installiert werden.

---

## Prüfen, ob Python bereits installiert ist

Prüfe zunächst, ob Python nicht bereits vorhanden ist. Öffne ein Terminal und gib ein:

```bash
python --version
```

Wenn du so etwas wie `Python 3.12.0` siehst, ist alles gut — Python ist bereits vorhanden. Du kannst zur nächsten Lektion übergehen.

Wenn du eine Fehlermeldung erhältst, folge den nachstehenden Anweisungen für dein System.

---

## Installation je nach System

=== "Windows"

    1. Gehe auf [python.org](https://www.python.org/downloads/)
    2. Klicke auf die Schaltfläche **Download Python 3.x.x**
    3. Starte das heruntergeladene Installationsprogramm
    4. **Wichtig**: Setze das Häkchen bei **"Add Python to PATH"**, bevor du auf *Install Now* klickst

    !!! warning "Das PATH-Häkchen ist entscheidend"
        Ohne das Häkchen bei "Add Python to PATH" kannst du Python nicht vom Terminal aus starten. Falls du es vergessen hast, deinstalliere Python und installiere es neu, diesmal mit dieser Option.

    Öffne nach Abschluss der Installation die **Eingabeaufforderung** (suche nach `cmd` im Startmenü) und überprüfe:

    ```bash
    python --version
    ```

=== "macOS"

    macOS enthält eine ältere Python-Version, aber es ist besser, die offizielle Version zu installieren.

    **Mit Homebrew (empfohlen) :**

    Wenn du [Homebrew](https://brew.sh/) installiert hast:

    ```bash
    brew install python
    ```

    **Ohne Homebrew :**

    1. Gehe auf [python.org](https://www.python.org/downloads/)
    2. Lade die `.pkg`-Datei für macOS herunter
    3. Folge dem Installationsprogramm

    Öffne das **Terminal** (Programme → Dienstprogramme → Terminal) und überprüfe:

    ```bash
    python3 --version
    ```

    !!! note "python vs python3 auf macOS"
        Auf macOS zeigt der Befehl `python` oft auf die alte Version 2. Verwende immer `python3`, um sicherzustellen, dass du Python 3 verwendest.

=== "Linux"

    Die meisten Linux-Distributionen haben Python 3 vorinstalliert. Überprüfe:

    ```bash
    python3 --version
    ```

    Falls nicht, installiere es mit deinem Paketmanager:

    ```bash
    # Ubuntu / Debian
    sudo apt update && sudo apt install python3

    # Fedora
    sudo dnf install python3

    # Arch Linux
    sudo pacman -S python
    ```

---

## Einen Texteditor auswählen

Um Python-Code zu schreiben, benötigst du einen Texteditor. Hier sind die beliebtesten Optionen:

| Editor | Für wen ? |
|---|---|
| **VS Code** | Die sichere Wahl — kostenlos, leistungsstark, mit einer hervorragenden Python-Erweiterung |
| **PyCharm Community** | Eine vollständige IDE speziell für Python |
| **Thonny** | Ideal für absolute Anfänger |

Für diesen Kurs verwenden wir **VS Code**. Lade es auf [code.visualstudio.com](https://code.visualstudio.com/) herunter und installiere dann die **Python**-Erweiterung (suche nach "Python" im Erweiterungsbereich).

---

!!! note "Zum Merken"
    - Python wird von [python.org](https://www.python.org/downloads/) installiert
    - Auf Windows: "Add Python to PATH" ankreuzen ist Pflicht
    - Auf macOS/Linux: `python3` im Terminal verwenden
    - Zum Schreiben von Code: VS Code mit der Python-Erweiterung
