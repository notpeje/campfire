# Dateien lesen und schreiben

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du eine Textdatei öffnest, ihren Inhalt liest, Daten hineinschreibst und häufige dateibezogene Fehler behandelst.

## Warum Dateien ?

Bisher verlieren deine Programme alle ihre Daten, wenn sie beendet werden. Dateien ermöglichen es, **Daten zu persistieren**: sie auf der Festplatte zu speichern, um sie beim nächsten Start wiederzufinden.

---

## Eine Datei öffnen

In Python öffnet man eine Datei mit der Funktion `open()` und dem Kontextmanager `with`:

```python
with open("tagebuch.txt", "r") as datei:
    inhalt = datei.read()
    print(inhalt)
```

Das `with` stellt sicher, dass die Datei am Ende des Blocks **automatisch geschlossen** wird, auch wenn ein Fehler auftritt. Das ist die empfohlene Methode.

### Die Öffnungsmodi

| Modus | Bedeutung |
|---|---|
| `"r"` | Nur Lesen (die Datei muss existieren) |
| `"w"` | Schreiben (erstellt die Datei, löscht falls vorhanden) |
| `"a"` | Am Ende anfügen (erstellt die Datei, falls nicht vorhanden) |
| `"x"` | Exklusives Erstellen (Fehler, wenn die Datei existiert) |
| `"r+"` | Lesen und Schreiben |

---

## Eine Datei lesen

### Alles auf einmal lesen

```python
with open("gedicht.txt", "r", encoding="utf-8") as f:
    text = f.read()   # der gesamte Inhalt in einer einzigen Zeichenkette
    print(text)
```

### Zeile für Zeile lesen

```python
with open("einkaufsliste.txt", "r", encoding="utf-8") as f:
    for zeile in f:
        # .strip() entfernt Leerzeichen/Zeilenumbrüche am Anfang und Ende
        artikel = zeile.strip()
        print(f"- {artikel}")
```

### Alle Zeilen in eine Liste lesen

```python
with open("namen.txt", "r", encoding="utf-8") as f:
    zeilen = f.readlines()   # Liste von Zeichenketten, eine pro Zeile

for i, zeile in enumerate(zeilen, 1):
    print(f"Zeile {i}: {zeile.strip()}")
```

!!! tip "Immer die Kodierung angeben"
    Füge immer `encoding="utf-8"` zu `open()` hinzu. Ohne das hängt das Verhalten vom System ab (Windows verwendet oft eine andere Kodierung), was zu Fehlern bei Sonderzeichen und Umlauten führen kann.

---

## In eine Datei schreiben

### Eine Datei erstellen oder überschreiben

```python
noten = [
    ("Alice", 17),
    ("Bob", 14),
    ("Charlie", 19),
]

with open("ergebnisse.txt", "w", encoding="utf-8") as f:
    f.write("=== Ergebnisse ===\n")
    for name, note in noten:
        f.write(f"{name}: {note}/20\n")

print("Datei erstellt!")
```

!!! warning "Modus 'w' löscht alles"
    Der Modus `"w"` **löscht den vorhandenen Inhalt**, bevor er schreibt. Wenn du Daten hinzufügen möchtest, ohne zu löschen, verwende `"a"`.

### An eine Datei anfügen

```python
import datetime

# Einen Eintrag zum Tagebuch hinzufügen, ohne vorherige zu löschen
with open("tagebuch.txt", "a", encoding="utf-8") as f:
    heute = datetime.date.today()
    f.write(f"\n[{heute}] Neuer Eintrag im Tagebuch.\n")
```

---

## Fehler behandeln

Was passiert, wenn die Datei nicht existiert?

```python
# ❌ Ohne Fehlerbehandlung
with open("nicht_vorhanden.txt", "r") as f:   # FileNotFoundError!
    inhalt = f.read()
```

```python
# ✅ Mit Fehlerbehandlung
try:
    with open("config.txt", "r", encoding="utf-8") as f:
        inhalt = f.read()
        print(inhalt)
except FileNotFoundError:
    print("Die Datei config.txt existiert nicht.")
    print("Standardparameter werden verwendet.")
except PermissionError:
    print("Datei kann nicht gelesen werden: Zugriff verweigert.")
```

---

## Mit Pfaden arbeiten

```python
import os

# Prüfen, ob eine Datei existiert, bevor man sie öffnet
if os.path.exists("daten.txt"):
    with open("daten.txt", "r") as f:
        print(f.read())
else:
    print("Die Datei existiert noch nicht.")

# Das aktuelle Verzeichnis abrufen
print(os.getcwd())

# Plattformübergreifende Pfade erstellen
pfad = os.path.join("ordner", "unterordner", "datei.txt")
# Auf Linux/Mac: "ordner/unterordner/datei.txt"
# Auf Windows:   "ordner\unterordner\datei.txt"
```

---

## Vollständiges Beispiel: ein Kontaktbuch

```python
import os

DATEI = "kontakte.txt"

def kontakte_speichern(kontakte):
    """Speichert die Kontaktliste in eine Datei."""
    with open(DATEI, "w", encoding="utf-8") as f:
        for name, telefon in kontakte.items():
            f.write(f"{name}:{telefon}\n")

def kontakte_laden():
    """Lädt die Kontakte aus der Datei. Gibt ein leeres Dict zurück, wenn nicht vorhanden."""
    kontakte = {}
    if not os.path.exists(DATEI):
        return kontakte
    with open(DATEI, "r", encoding="utf-8") as f:
        for zeile in f:
            zeile = zeile.strip()
            if ":" in zeile:
                name, telefon = zeile.split(":", 1)
                kontakte[name] = telefon
    return kontakte

# Verwendung
kontakte = kontakte_laden()
kontakte["Alice"] = "0176 12345678"
kontakte["Bob"] = "0179 87654321"
kontakte_speichern(kontakte)

# Neu laden und anzeigen
kontakte = kontakte_laden()
for name, tel in kontakte.items():
    print(f"{name} → {tel}")
```

!!! note "Zum Merken"
    - Dateien mit `with open(pfad, modus, encoding="utf-8")` öffnen
    - Modi: `"r"` (lesen), `"w"` (schreiben), `"a"` (anfügen)
    - `read()` liest alles, `readlines()` gibt eine Liste von Zeilen zurück
    - `write()` schreibt eine Zeichenkette; vergiss nicht `\n` für Zeilenumbrüche
    - Fehler mit `try/except FileNotFoundError` behandeln
    - `os.path.exists()` verwenden, um vor dem Öffnen zu prüfen
