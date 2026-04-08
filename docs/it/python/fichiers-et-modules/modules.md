# Moduli e pip

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai importare moduli dalla libreria standard Python, installare librerie di terze parti con pip e organizzare il tuo codice in moduli.

## Cos'è un modulo ?

Un **modulo** è semplicemente un file Python (`.py`) che contiene funzioni, classi e variabili. Invece di riscrivere tutto, importiamo e riutilizziamo ciò che altri hanno già scritto.

Python viene fornito con una **libreria standard** molto ricca — centinaia di moduli disponibili senza installare nulla.

---

## Importare un modulo

```python
import math

print(math.pi)          # 3.141592653589793
print(math.sqrt(16))    # 4.0
print(math.ceil(4.2))   # 5 — arrotondamento per eccesso
print(math.floor(4.8))  # 4 — arrotondamento per difetto
```

### Importare con un alias

```python
import datetime as dt

oggi = dt.date.today()
print(oggi)   # 2024-03-15 (o la data di oggi)
```

### Importare elementi specifici

```python
from math import sqrt, pi

# Possiamo usare sqrt e pi direttamente, senza prefisso
print(sqrt(25))   # 5.0
print(pi)         # 3.141592653589793
```

!!! warning "Evita `from modulo import *`"
    `from math import *` importa tutto dal modulo nel tuo spazio dei nomi. Può sovrascrivere le tue variabili esistenti senza che tu te ne accorga. Importa sempre solo ciò di cui hai bisogno esplicitamente.

---

## Moduli utili della libreria standard

### `datetime` — date e ore

```python
from datetime import datetime, date, timedelta

adesso = datetime.now()
print(adesso)                # 2024-03-15 14:30:00.123456
print(adesso.year)           # 2024
print(adesso.strftime("%d/%m/%Y %H:%M"))  # 15/03/2024 14:30

ieri = date.today() - timedelta(days=1)
print(f"Ieri era il {ieri.strftime('%d %B %Y')}")
```

### `random` — numeri casuali

```python
import random

print(random.randint(1, 6))         # un numero tra 1 e 6 (dado)
print(random.random())               # un float tra 0 e 1
print(random.choice(["testa", "croce"]))  # sceglie da una lista

carte = ["Asso", "Re", "Regina", "Fante", "10"]
random.shuffle(carte)               # mescola la lista in loco
print(carte)
```

### `os` — interazione con il sistema

```python
import os

print(os.getcwd())                    # directory corrente
file = os.listdir(".")            # elenca i file della directory corrente
print(file)

os.makedirs("mia_cartella", exist_ok=True)   # crea una cartella (senza errore se esiste)
```

### `json` — leggere e scrivere JSON

```python
import json

# Serializzare (Python → JSON)
dati = {"nome": "Alice", "eta": 28, "linguaggi": ["Python", "JavaScript"]}
testo_json = json.dumps(dati, indent=2, ensure_ascii=False)
print(testo_json)

# Salvare in un file
with open("profilo.json", "w", encoding="utf-8") as f:
    json.dump(dati, f, indent=2, ensure_ascii=False)

# Caricare da un file
with open("profilo.json", "r", encoding="utf-8") as f:
    profilo = json.load(f)
print(profilo["nome"])   # Alice
```

---

## pip — installare librerie di terze parti

La libreria standard è già molto fornita, ma la vera potenza di Python viene dal suo ecosistema di librerie di terze parti. **pip** è il gestore di pacchetti Python.

### Installare un pacchetto

```bash
pip install requests          # libreria HTTP molto popolare
pip install pandas            # analisi dei dati
pip install pillow            # elaborazione delle immagini
```

### Elencare i pacchetti installati

```bash
pip list
pip show requests             # informazioni su un pacchetto specifico
```

### Disinstallare

```bash
pip uninstall requests
```

### Il file `requirements.txt`

Per condividere il tuo progetto, elenca le dipendenze in un file `requirements.txt` :

```
requests==2.31.0
pandas>=2.0.0
pillow
```

Qualcuno che recupera il tuo progetto può installare tutto in una volta :

```bash
pip install -r requirements.txt
```

---

## Creare il tuo modulo

Un modulo è semplicemente un file `.py`. Creiamo `calcoli.py` :

```python
# calcoli.py

def superficie_rettangolo(lunghezza, larghezza):
    """Calcola la superficie di un rettangolo."""
    return lunghezza * larghezza

def perimetro_rettangolo(lunghezza, larghezza):
    """Calcola il perimetro di un rettangolo."""
    return 2 * (lunghezza + larghezza)

PI = 3.14159
```

In un altro file della stessa cartella, lo importiamo :

```python
# mio_programma.py
import calcoli

superficie = calcoli.superficie_rettangolo(5, 3)
print(f"Superficie : {superficie} m²")   # Superficie : 15 m²
print(f"Pi vale circa {calcoli.PI}")
```

---

## Gli ambienti virtuali

Ogni progetto può avere le proprie dipendenze, potenzialmente in conflitto con altri progetti. Gli **ambienti virtuali** isolano i pacchetti per progetto.

```bash
# Creare un ambiente virtuale
python -m venv venv

# Attivarlo (Linux/Mac)
source venv/bin/activate

# Attivarlo (Windows)
venv\Scripts\activate

# Disattivare
deactivate
```

Una volta attivato, `pip install` installa i pacchetti nell'ambiente virtuale, non globalmente.

!!! tip "Buona pratica"
    Crea sempre un ambiente virtuale per ogni nuovo progetto. Aggiungi la cartella `venv/` al tuo `.gitignore`.

!!! note "Da ricordare"
    - `import modulo` carica un modulo
    - `from modulo import funzione` importa un elemento specifico
    - La libreria standard include `datetime`, `random`, `os`, `json` e molti altri
    - `pip install nome_pacchetto` installa una libreria di terze parti
    - `requirements.txt` elenca le dipendenze del progetto
    - Un file `.py` nella tua cartella è già un modulo importabile
    - Gli ambienti virtuali isolano le dipendenze per progetto
