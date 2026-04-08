# Mein erstes Python-Skript

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du eine Python-Datei erstellst, Code hineinschreibst und sie vom Terminal aus ausführst.

## Deine erste Datei erstellen

1. Erstelle einen Ordner auf deinem Desktop namens `campfire`
2. Öffne diesen Ordner in VS Code (Datei → Ordner öffnen)
3. Erstelle eine neue Datei: Rechtsklick im Explorer → *Neue Datei* → benenne sie `hallo.py`

Die `.py`-Endung zeigt Python (und deinem Editor), dass es sich um eine Python-Datei handelt.

---

## Dein erstes Programm

Schreibe in die Datei `hallo.py` Folgendes:

```python
print("Hallo, Welt!")
```

`print()` ist eine **Funktion** — ein Befehl, den man Python gibt. Hier weisen wir Python an, Text auf dem Bildschirm auszugeben. Der Text steht in Anführungszeichen, weil er eine **Zeichenkette** ist (das werden wir in der nächsten Lektion im Detail behandeln).

---

## Das Skript ausführen

Öffne das Terminal in VS Code (Terminal → Neues Terminal) und gib ein:

```bash
python hallo.py
```

Du solltest sehen:

```
Hallo, Welt!
```

Glückwunsch — du hast gerade dein erstes Python-Programm geschrieben und ausgeführt!

!!! note "Auf macOS/Linux"
    Wenn `python` nicht funktioniert, versuche `python3 hallo.py`.

---

## Verstehen, was passiert

```python
print("Hallo, Welt!")
# ↑ Funktion  ↑ Argument (was ihr übergeben wird)
```

Python liest deine Datei von oben nach unten. Jede Zeile ist eine Anweisung. Hier gibt es nur eine Anweisung: `print()` mit dem Text `"Hallo, Welt!"` aufrufen.

---

## Etwas weiter gehen

Ändere dein Skript, um mehrere Zeilen auszugeben:

```python
print("Hallo, Welt!")
print("Mein Name ist Python.")
print("Ich wurde 1991 von Guido van Rossum erschaffen.")
```

Speichere die Datei (Strg+S) und starte neu:

```bash
python hallo.py
```

Du wirst sehen, wie die drei Zeilen der Reihe nach ausgegeben werden. Python führt jede Anweisung von oben nach unten aus.

---

## Kommentare hinzufügen

**Kommentare** sind Zeilen, die Python vollständig ignoriert. Sie dienen dazu, den Code für Menschen zu erklären (für dich und für diejenigen, die deinen Code später lesen werden).

```python
# Dies ist ein Kommentar — Python ignoriert ihn
print("Hallo, Welt!")  # Man kann auch am Zeilenende kommentieren

# Eine Information über Python ausgeben
print("Python wurde 1991 geboren.")
```

Ein Kommentar beginnt immer mit `#`. Gewöhne dir an, Kommentare zu schreiben: in ein paar Wochen wirst du froh sein, zu verstehen, was du geschrieben hattest!

---

!!! warning "Achtung bei Groß- und Kleinschreibung"
    Python unterscheidet zwischen Groß- und Kleinschreibung. `Print` mit einem großen P wird nicht funktionieren — es muss `print` in Kleinbuchstaben sein.

    ```python
    Print("Hallo")  # ❌ NameError: name 'Print' is not defined
    print("Hallo")  # ✅ funktioniert
    ```

!!! note "Zum Merken"
    - Eine Python-Datei hat die Endung `.py`
    - Ein Skript wird mit `python dateiname.py` gestartet
    - `print()` gibt Text auf dem Bildschirm aus
    - Kommentare beginnen mit `#` und werden von Python ignoriert
    - Python unterscheidet zwischen Groß- und Kleinschreibung
