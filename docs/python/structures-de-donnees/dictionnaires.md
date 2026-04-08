# Dictionnaires

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras créer et utiliser des dictionnaires Python pour associer des données par clé/valeur, comme un carnet d'adresses ou une fiche produit.

## Qu'est-ce qu'un dictionnaire ?

Un dictionnaire est une collection de paires **clé → valeur**. Contrairement à une liste où on accède aux éléments par leur position (index 0, 1, 2...), dans un dictionnaire on accède aux éléments par leur **clé**.

Exemple concret : une fiche contact.

```python
contact = {
    "nom": "Dupont",
    "prenom": "Alice",
    "age": 28,
    "ville": "Lyon"
}
```

Chaque clé est unique, et elle pointe vers une valeur.

---

## Accéder aux valeurs

```python
contact = {"nom": "Dupont", "prenom": "Alice", "age": 28}

print(contact["nom"])     # Dupont
print(contact["age"])     # 28
```

!!! warning "KeyError"
    Si tu accèdes à une clé qui n'existe pas, Python génère une erreur :

    ```python
    print(contact["telephone"])   # ❌ KeyError: 'telephone'
    ```

    Utilise `.get()` pour éviter ça :

    ```python
    print(contact.get("telephone"))            # None (pas d'erreur)
    print(contact.get("telephone", "inconnu")) # inconnu (valeur par défaut)
    ```

---

## Ajouter et modifier des entrées

```python
personne = {"nom": "Martin", "prenom": "Bob"}

# Ajouter une nouvelle clé
personne["age"] = 35
personne["ville"] = "Bordeaux"

# Modifier une valeur existante
personne["ville"] = "Toulouse"

print(personne)
# {"nom": "Martin", "prenom": "Bob", "age": 35, "ville": "Toulouse"}
```

---

## Supprimer des entrées

```python
produit = {"nom": "Café", "prix": 4.99, "stock": 50, "promotion": False}

# Supprimer une clé
del produit["promotion"]

# Supprimer et récupérer la valeur
stock_restant = produit.pop("stock")
print(f"Stock retiré : {stock_restant}")  # Stock retiré : 50
print(produit)   # {"nom": "Café", "prix": 4.99}
```

---

## Vérifier si une clé existe

```python
utilisateur = {"nom": "Alice", "email": "alice@example.com"}

if "email" in utilisateur:
    print(f"Email : {utilisateur['email']}")

if "telephone" not in utilisateur:
    print("Pas de téléphone enregistré.")
```

---

## Parcourir un dictionnaire

```python
notes = {"Alice": 17, "Bob": 14, "Charlie": 19}

# Parcourir les clés
for prenom in notes:
    print(prenom)

# Parcourir les valeurs
for note in notes.values():
    print(note)

# Parcourir les paires clé/valeur (le plus courant)
for prenom, note in notes.items():
    print(f"{prenom} : {note}/20")

# Affiche :
# Alice : 17/20
# Bob : 14/20
# Charlie : 19/20
```

---

## Dictionnaires imbriqués

Un dictionnaire peut contenir d'autres dictionnaires — pratique pour représenter des structures complexes :

```python
etudiants = {
    "alice": {
        "age": 22,
        "notes": [15, 17, 14, 18],
        "ville": "Paris"
    },
    "bob": {
        "age": 24,
        "notes": [12, 11, 16, 13],
        "ville": "Lyon"
    }
}

# Accéder à une valeur imbriquée
print(etudiants["alice"]["ville"])          # Paris
print(etudiants["bob"]["notes"][2])         # 16

# Calculer la moyenne de chaque étudiant
for prenom, infos in etudiants.items():
    notes = infos["notes"]
    moyenne = sum(notes) / len(notes)
    print(f"{prenom.capitalize()} : {moyenne:.1f}/20")
```

---

## Méthodes utiles

```python
config = {"host": "localhost", "port": 5432, "nom_bdd": "campfire"}

# Liste des clés
print(list(config.keys()))    # ["host", "port", "nom_bdd"]

# Liste des valeurs
print(list(config.values()))  # ["localhost", 5432, "campfire"]

# Nombre d'entrées
print(len(config))   # 3

# Fusionner deux dictionnaires (Python 3.9+)
defaults = {"port": 5432, "timeout": 30}
custom = {"host": "prod-server", "port": 3306}
merged = defaults | custom   # custom écrase les doublons
print(merged)   # {"port": 3306, "timeout": 30, "host": "prod-server"}
```

---

## Exemple complet : un petit inventaire

```python
inventaire = {
    "pommes": {"quantite": 50, "prix_unitaire": 0.30},
    "bananes": {"quantite": 30, "prix_unitaire": 0.20},
    "cerises": {"quantite": 200, "prix_unitaire": 0.05},
}

print("=== Inventaire ===")
valeur_totale = 0

for produit, details in inventaire.items():
    valeur = details["quantite"] * details["prix_unitaire"]
    valeur_totale += valeur
    print(f"  {produit.capitalize()} : {details['quantite']} unités → {valeur:.2f} €")

print(f"Valeur totale du stock : {valeur_totale:.2f} €")
```

!!! note "À retenir"
    - Un dictionnaire associe des **clés** à des **valeurs** : `{cle: valeur}`
    - On accède aux valeurs par leur clé : `d["cle"]`
    - `.get("cle")` évite les KeyError si la clé est absente
    - `del d["cle"]` ou `.pop("cle")` pour supprimer
    - `.items()` pour parcourir les paires clé/valeur
    - Les dictionnaires peuvent être imbriqués
