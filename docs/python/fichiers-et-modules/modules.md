# Modules et pip

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras importer des modules de la bibliothèque standard Python, installer des bibliothèques tierces avec pip, et organiser ton propre code en modules.

## Qu'est-ce qu'un module ?

Un **module** est simplement un fichier Python (`.py`) qui contient des fonctions, des classes et des variables. Plutôt que de tout réécrire, on importe et réutilise ce que d'autres ont déjà écrit.

Python vient avec une **bibliothèque standard** très riche — des centaines de modules disponibles sans rien installer.

---

## Importer un module

```python
import math

print(math.pi)          # 3.141592653589793
print(math.sqrt(16))    # 4.0
print(math.ceil(4.2))   # 5 — arrondi au-dessus
print(math.floor(4.8))  # 4 — arrondi en dessous
```

### Importer avec un alias

```python
import datetime as dt

aujourd_hui = dt.date.today()
print(aujourd_hui)   # 2024-03-15 (ou la date du jour)
```

### Importer des éléments spécifiques

```python
from math import sqrt, pi

# On peut utiliser sqrt et pi directement, sans préfixe
print(sqrt(25))   # 5.0
print(pi)         # 3.141592653589793
```

!!! warning "Évite `from module import *`"
    `from math import *` importe tout du module dans ton espace de noms. Ça peut écraser tes variables existantes sans que tu t'en rendes compte. Importe toujours ce dont tu as besoin explicitement.

---

## Modules utiles de la bibliothèque standard

### `datetime` — dates et heures

```python
from datetime import datetime, date, timedelta

maintenant = datetime.now()
print(maintenant)                # 2024-03-15 14:30:00.123456
print(maintenant.year)           # 2024
print(maintenant.strftime("%d/%m/%Y %H:%M"))  # 15/03/2024 14:30

hier = date.today() - timedelta(days=1)
print(f"Hier, c'était le {hier.strftime('%d %B %Y')}")
```

### `random` — nombres aléatoires

```python
import random

print(random.randint(1, 6))         # un nombre entre 1 et 6 (dé)
print(random.random())               # un float entre 0 et 1
print(random.choice(["pile", "face"]))  # choisit dans une liste

cartes = ["As", "Roi", "Dame", "Valet", "10"]
random.shuffle(cartes)               # mélange la liste en place
print(cartes)
```

### `os` — interaction avec le système

```python
import os

print(os.getcwd())                    # répertoire courant
fichiers = os.listdir(".")            # liste les fichiers du répertoire courant
print(fichiers)

os.makedirs("mon_dossier", exist_ok=True)   # crée un dossier (sans erreur s'il existe)
```

### `json` — lire et écrire du JSON

```python
import json

# Sérialiser (Python → JSON)
donnees = {"nom": "Alice", "age": 28, "langages": ["Python", "JavaScript"]}
texte_json = json.dumps(donnees, indent=2, ensure_ascii=False)
print(texte_json)

# Sauvegarder dans un fichier
with open("profil.json", "w", encoding="utf-8") as f:
    json.dump(donnees, f, indent=2, ensure_ascii=False)

# Charger depuis un fichier
with open("profil.json", "r", encoding="utf-8") as f:
    profil = json.load(f)
print(profil["nom"])   # Alice
```

---

## pip — installer des bibliothèques tierces

La bibliothèque standard est déjà très fournie, mais la vraie puissance de Python vient de son écosystème de bibliothèques tierces. **pip** est le gestionnaire de paquets Python.

### Installer un paquet

```bash
pip install requests          # bibliothèque HTTP très populaire
pip install pandas            # analyse de données
pip install pillow            # traitement d'images
```

### Lister les paquets installés

```bash
pip list
pip show requests             # infos sur un paquet spécifique
```

### Désinstaller

```bash
pip uninstall requests
```

### Le fichier `requirements.txt`

Pour partager ton projet, liste tes dépendances dans un fichier `requirements.txt` :

```
requests==2.31.0
pandas>=2.0.0
pillow
```

Quelqu'un qui récupère ton projet peut tout installer d'un coup :

```bash
pip install -r requirements.txt
```

---

## Créer ton propre module

Un module, c'est simplement un fichier `.py`. Créons `calculs.py` :

```python
# calculs.py

def surface_rectangle(longueur, largeur):
    """Calcule la surface d'un rectangle."""
    return longueur * largeur

def perimetre_rectangle(longueur, largeur):
    """Calcule le périmètre d'un rectangle."""
    return 2 * (longueur + largeur)

PI = 3.14159
```

Dans un autre fichier du même dossier, on l'importe :

```python
# mon_programme.py
import calculs

surface = calculs.surface_rectangle(5, 3)
print(f"Surface : {surface} m²")   # Surface : 15 m²
print(f"Pi vaut environ {calculs.PI}")
```

---

## Les environnements virtuels

Chaque projet peut avoir ses propres dépendances, potentiellement en conflit avec d'autres projets. Les **environnements virtuels** isolent les paquets par projet.

```bash
# Créer un environnement virtuel
python -m venv venv

# L'activer (Linux/Mac)
source venv/bin/activate

# L'activer (Windows)
venv\Scripts\activate

# Désactiver
deactivate
```

Une fois activé, `pip install` installe les paquets dans l'environnement virtuel, pas globalement.

!!! tip "Bonne pratique"
    Crée toujours un environnement virtuel pour chaque nouveau projet. Ajoute le dossier `venv/` à ton `.gitignore`.

!!! note "À retenir"
    - `import module` charge un module
    - `from module import fonction` importe un élément spécifique
    - La bibliothèque standard inclut `datetime`, `random`, `os`, `json` et bien d'autres
    - `pip install nom_paquet` installe une bibliothèque tierce
    - `requirements.txt` liste les dépendances du projet
    - Un fichier `.py` dans ton dossier est déjà un module importable
    - Les environnements virtuels isolent les dépendances par projet
