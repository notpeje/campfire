# Module und pip

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du Module aus der Python-Standardbibliothek importierst, Drittanbieter-Bibliotheken mit pip installierst und deinen eigenen Code in Module organisierst.

## Was ist ein Modul ?

Ein **Modul** ist einfach eine Python-Datei (`.py`), die Funktionen, Klassen und Variablen enthält. Statt alles neu zu schreiben, importiert und verwendet man, was andere bereits geschrieben haben.

Python wird mit einer sehr umfangreichen **Standardbibliothek** geliefert — Hunderte von Modulen, die ohne Installation verfügbar sind.

---

## Ein Modul importieren

```python
import math

print(math.pi)          # 3.141592653589793
print(math.sqrt(16))    # 4.0
print(math.ceil(4.2))   # 5 — aufrunden
print(math.floor(4.8))  # 4 — abrunden
```

### Mit einem Alias importieren

```python
import datetime as dt

heute = dt.date.today()
print(heute)   # 2024-03-15 (oder das heutige Datum)
```

### Bestimmte Elemente importieren

```python
from math import sqrt, pi

# Man kann sqrt und pi direkt verwenden, ohne Präfix
print(sqrt(25))   # 5.0
print(pi)         # 3.141592653589793
```

!!! warning "Vermeide `from modul import *`"
    `from math import *` importiert alles aus dem Modul in deinen Namensraum. Das kann deine vorhandenen Variablen überschreiben, ohne dass du es merkst. Importiere immer nur das, was du explizit benötigst.

---

## Nützliche Module der Standardbibliothek

### `datetime` — Datum und Uhrzeit

```python
from datetime import datetime, date, timedelta

jetzt = datetime.now()
print(jetzt)                # 2024-03-15 14:30:00.123456
print(jetzt.year)           # 2024
print(jetzt.strftime("%d.%m.%Y %H:%M"))  # 15.03.2024 14:30

gestern = date.today() - timedelta(days=1)
print(f"Gestern war der {gestern.strftime('%d. %B %Y')}")
```

### `random` — Zufallszahlen

```python
import random

print(random.randint(1, 6))              # eine Zahl zwischen 1 und 6 (Würfel)
print(random.random())                   # ein Float zwischen 0 und 1
print(random.choice(["Kopf", "Zahl"]))  # wählt aus einer Liste

karten = ["Ass", "König", "Dame", "Bube", "10"]
random.shuffle(karten)                   # mischt die Liste in-place
print(karten)
```

### `os` — Systeminteraktion

```python
import os

print(os.getcwd())                       # aktuelles Verzeichnis
dateien = os.listdir(".")               # listet Dateien im aktuellen Verzeichnis
print(dateien)

os.makedirs("mein_ordner", exist_ok=True)  # erstellt einen Ordner (kein Fehler, wenn er existiert)
```

### `json` — JSON lesen und schreiben

```python
import json

# Serialisieren (Python → JSON)
daten = {"name": "Alice", "alter": 28, "sprachen": ["Python", "JavaScript"]}
json_text = json.dumps(daten, indent=2, ensure_ascii=False)
print(json_text)

# In eine Datei speichern
with open("profil.json", "w", encoding="utf-8") as f:
    json.dump(daten, f, indent=2, ensure_ascii=False)

# Aus einer Datei laden
with open("profil.json", "r", encoding="utf-8") as f:
    profil = json.load(f)
print(profil["name"])   # Alice
```

---

## pip — Drittanbieter-Bibliotheken installieren

Die Standardbibliothek ist bereits sehr umfangreich, aber die wahre Stärke von Python kommt aus seinem Ökosystem von Drittanbieter-Bibliotheken. **pip** ist der Python-Paketmanager.

### Ein Paket installieren

```bash
pip install requests          # sehr beliebte HTTP-Bibliothek
pip install pandas            # Datenanalyse
pip install pillow            # Bildbearbeitung
```

### Installierte Pakete auflisten

```bash
pip list
pip show requests             # Informationen zu einem bestimmten Paket
```

### Deinstallieren

```bash
pip uninstall requests
```

### Die `requirements.txt`-Datei

Um dein Projekt zu teilen, liste deine Abhängigkeiten in einer `requirements.txt`-Datei:

```
requests==2.31.0
pandas>=2.0.0
pillow
```

Jemand, der dein Projekt erhält, kann alles auf einmal installieren:

```bash
pip install -r requirements.txt
```

---

## Dein eigenes Modul erstellen

Ein Modul ist einfach eine `.py`-Datei. Erstellen wir `berechnungen.py`:

```python
# berechnungen.py

def fläche_rechteck(länge, breite):
    """Berechnet die Fläche eines Rechtecks."""
    return länge * breite

def umfang_rechteck(länge, breite):
    """Berechnet den Umfang eines Rechtecks."""
    return 2 * (länge + breite)

PI = 3.14159
```

In einer anderen Datei im gleichen Ordner importiert man es:

```python
# mein_programm.py
import berechnungen

fläche = berechnungen.fläche_rechteck(5, 3)
print(f"Fläche: {fläche} m²")   # Fläche: 15 m²
print(f"Pi ist ungefähr {berechnungen.PI}")
```

---

## Virtuelle Umgebungen

Jedes Projekt kann seine eigenen Abhängigkeiten haben, die möglicherweise mit anderen Projekten in Konflikt stehen. **Virtuelle Umgebungen** isolieren die Pakete pro Projekt.

```bash
# Eine virtuelle Umgebung erstellen
python -m venv venv

# Aktivieren (Linux/Mac)
source venv/bin/activate

# Aktivieren (Windows)
venv\Scripts\activate

# Deaktivieren
deactivate
```

Sobald aktiviert, installiert `pip install` die Pakete in der virtuellen Umgebung, nicht global.

!!! tip "Beste Praxis"
    Erstelle immer eine virtuelle Umgebung für jedes neue Projekt. Füge den `venv/`-Ordner zu deiner `.gitignore` hinzu.

!!! note "Zum Merken"
    - `import modul` lädt ein Modul
    - `from modul import funktion` importiert ein bestimmtes Element
    - Die Standardbibliothek enthält `datetime`, `random`, `os`, `json` und viele andere
    - `pip install paketname` installiert eine Drittanbieter-Bibliothek
    - `requirements.txt` listet die Abhängigkeiten des Projekts
    - Eine `.py`-Datei in deinem Ordner ist bereits ein importierbares Modul
    - Virtuelle Umgebungen isolieren die Abhängigkeiten pro Projekt
