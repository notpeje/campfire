# Lire et écrire des fichiers

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras ouvrir un fichier texte, lire son contenu, y écrire des données, et gérer les erreurs courantes liées aux fichiers.

## Pourquoi les fichiers ?

Jusqu'ici, tes programmes perdent toutes leurs données quand ils s'arrêtent. Les fichiers permettent de **persister des données** : les sauvegarder sur le disque pour les retrouver au prochain lancement.

---

## Ouvrir un fichier

En Python, on ouvre un fichier avec la fonction `open()` et le gestionnaire de contexte `with` :

```python
with open("journal.txt", "r") as fichier:
    contenu = fichier.read()
    print(contenu)
```

Le `with` s'assure que le fichier est **automatiquement fermé** à la fin du bloc, même si une erreur survient. C'est la méthode recommandée.

### Les modes d'ouverture

| Mode | Signification |
|---|---|
| `"r"` | Lecture seule (le fichier doit exister) |
| `"w"` | Écriture (crée le fichier, efface s'il existe) |
| `"a"` | Ajout à la fin (crée le fichier s'il n'existe pas) |
| `"x"` | Création exclusive (erreur si le fichier existe) |
| `"r+"` | Lecture et écriture |

---

## Lire un fichier

### Lire tout d'un coup

```python
with open("poeme.txt", "r", encoding="utf-8") as f:
    texte = f.read()   # tout le contenu dans une seule chaîne
    print(texte)
```

### Lire ligne par ligne

```python
with open("liste_courses.txt", "r", encoding="utf-8") as f:
    for ligne in f:
        # .strip() supprime les espaces/retours à la ligne en début et fin
        article = ligne.strip()
        print(f"- {article}")
```

### Lire toutes les lignes dans une liste

```python
with open("noms.txt", "r", encoding="utf-8") as f:
    lignes = f.readlines()   # liste de chaînes, une par ligne

for i, ligne in enumerate(lignes, 1):
    print(f"Ligne {i} : {ligne.strip()}")
```

!!! tip "Toujours préciser l'encodage"
    Ajoute toujours `encoding="utf-8"` à `open()`. Sans ça, le comportement dépend du système (Windows utilise souvent un autre encodage), ce qui peut causer des erreurs avec les accents et caractères spéciaux.

---

## Écrire dans un fichier

### Créer ou écraser un fichier

```python
notes = [
    ("Alice", 17),
    ("Bob", 14),
    ("Charlie", 19),
]

with open("resultats.txt", "w", encoding="utf-8") as f:
    f.write("=== Résultats ===\n")
    for nom, note in notes:
        f.write(f"{nom} : {note}/20\n")

print("Fichier créé !")
```

!!! warning "Mode 'w' efface tout"
    Le mode `"w"` **efface le contenu existant** avant d'écrire. Si tu veux ajouter des données sans effacer, utilise `"a"`.

### Ajouter à la suite d'un fichier

```python
import datetime

# Ajouter une entrée au journal sans effacer les précédentes
with open("journal.txt", "a", encoding="utf-8") as f:
    aujourd_hui = datetime.date.today()
    f.write(f"\n[{aujourd_hui}] Nouvelle entrée dans le journal.\n")
```

---

## Gérer les erreurs

Que se passe-t-il si le fichier n'existe pas ?

```python
# ❌ Sans gestion d'erreur
with open("inexistant.txt", "r") as f:   # FileNotFoundError !
    contenu = f.read()
```

```python
# ✅ Avec gestion d'erreur
try:
    with open("config.txt", "r", encoding="utf-8") as f:
        contenu = f.read()
        print(contenu)
except FileNotFoundError:
    print("Le fichier config.txt n'existe pas.")
    print("Utilisation des paramètres par défaut.")
except PermissionError:
    print("Impossible de lire le fichier : accès refusé.")
```

---

## Travailler avec des chemins

```python
import os

# Vérifier si un fichier existe avant de l'ouvrir
if os.path.exists("donnees.txt"):
    with open("donnees.txt", "r") as f:
        print(f.read())
else:
    print("Le fichier n'existe pas encore.")

# Obtenir le répertoire courant
print(os.getcwd())

# Construire des chemins compatibles multiplateforme
chemin = os.path.join("dossier", "sous-dossier", "fichier.txt")
# Sur Linux/Mac : "dossier/sous-dossier/fichier.txt"
# Sur Windows   : "dossier\sous-dossier\fichier.txt"
```

---

## Exemple complet : un carnet de contacts

```python
import os

FICHIER = "contacts.txt"

def sauvegarder_contacts(contacts):
    """Sauvegarde la liste de contacts dans un fichier."""
    with open(FICHIER, "w", encoding="utf-8") as f:
        for nom, telephone in contacts.items():
            f.write(f"{nom}:{telephone}\n")

def charger_contacts():
    """Charge les contacts depuis le fichier. Retourne un dict vide si absent."""
    contacts = {}
    if not os.path.exists(FICHIER):
        return contacts
    with open(FICHIER, "r", encoding="utf-8") as f:
        for ligne in f:
            ligne = ligne.strip()
            if ":" in ligne:
                nom, telephone = ligne.split(":", 1)
                contacts[nom] = telephone
    return contacts

# Utilisation
contacts = charger_contacts()
contacts["Alice"] = "06 12 34 56 78"
contacts["Bob"] = "07 98 76 54 32"
sauvegarder_contacts(contacts)

# Recharger et afficher
contacts = charger_contacts()
for nom, tel in contacts.items():
    print(f"{nom} → {tel}")
```

!!! note "À retenir"
    - Ouvre les fichiers avec `with open(chemin, mode, encoding="utf-8")`
    - Modes : `"r"` (lecture), `"w"` (écriture), `"a"` (ajout)
    - `read()` lit tout, `readlines()` retourne une liste de lignes
    - `write()` écrit une chaîne ; pense à ajouter `\n` pour les retours à la ligne
    - Gère les erreurs avec `try/except FileNotFoundError`
    - Utilise `os.path.exists()` pour vérifier avant d'ouvrir
