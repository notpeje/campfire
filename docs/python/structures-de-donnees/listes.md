# Listes

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras créer et manipuler des listes Python : ajouter, supprimer, trier, et parcourir des éléments.

## Qu'est-ce qu'une liste ?

Une liste est une **collection ordonnée d'éléments**. Imagine une liste de courses, une playlist, un classement de scores — voilà ce que représente une liste en Python.

```python
courses = ["lait", "pain", "œufs", "fromage"]
scores = [150, 230, 89, 312, 45]
vide = []   # une liste peut être vide
```

Une liste peut contenir n'importe quel type de données, même mixés :

```python
melange = ["Alice", 28, True, 3.14]
```

---

## Accéder aux éléments

Les éléments d'une liste sont numérotés à partir de **0** (pas de 1).

```python
fruits = ["pomme", "banane", "cerise", "datte"]
#           [0]      [1]       [2]      [3]

print(fruits[0])   # pomme
print(fruits[2])   # cerise
print(fruits[-1])  # datte — le dernier élément
print(fruits[-2])  # cerise — l'avant-dernier
```

!!! warning "IndexError"
    Si tu demandes un index qui n'existe pas, Python génère une erreur :

    ```python
    fruits = ["pomme", "banane"]
    print(fruits[5])   # ❌ IndexError: list index out of range
    ```

---

## Modifier une liste

### Ajouter des éléments

```python
courses = ["lait", "pain"]

courses.append("beurre")      # ajoute à la fin
print(courses)   # ["lait", "pain", "beurre"]

courses.insert(1, "café")     # insère à la position 1
print(courses)   # ["lait", "café", "pain", "beurre"]
```

### Supprimer des éléments

```python
fruits = ["pomme", "banane", "cerise", "banane"]

fruits.remove("banane")   # supprime la première occurrence
print(fruits)   # ["pomme", "cerise", "banane"]

del fruits[0]             # supprime l'élément à l'index 0
print(fruits)   # ["cerise", "banane"]

dernier = fruits.pop()    # supprime ET retourne le dernier élément
print(dernier)  # banane
print(fruits)   # ["cerise"]
```

### Modifier un élément

```python
courses = ["lait", "pain", "œufs"]
courses[1] = "baguette"   # remplace "pain" par "baguette"
print(courses)   # ["lait", "baguette", "œufs"]
```

---

## Informations sur une liste

```python
notes = [14, 17, 11, 19, 13, 15]

print(len(notes))    # 6 — nombre d'éléments
print(min(notes))    # 11 — valeur minimale
print(max(notes))    # 19 — valeur maximale
print(sum(notes))    # 89 — somme de tous les éléments

moyenne = sum(notes) / len(notes)
print(f"Moyenne : {moyenne:.1f}")   # Moyenne : 14.8
```

### Vérifier si un élément est dans la liste

```python
courses = ["lait", "pain", "œufs"]

if "lait" in courses:
    print("Le lait est dans la liste.")

if "beurre" not in courses:
    print("On a oublié le beurre !")
```

---

## Trier une liste

```python
scores = [150, 230, 89, 312, 45]

# Trier en place (modifie la liste)
scores.sort()
print(scores)   # [45, 89, 150, 230, 312]

# Tri inverse
scores.sort(reverse=True)
print(scores)   # [312, 230, 150, 89, 45]

# Créer une version triée sans modifier l'originale
prenoms = ["Charlie", "Alice", "Bob"]
prenoms_tries = sorted(prenoms)
print(prenoms)         # ["Charlie", "Alice", "Bob"] — inchangé
print(prenoms_tries)   # ["Alice", "Bob", "Charlie"]
```

---

## Tranches (slicing)

Le slicing permet d'extraire une portion d'une liste :

```python
fruits = ["pomme", "banane", "cerise", "datte", "figue"]
#           [0]      [1]       [2]      [3]     [4]

print(fruits[1:3])   # ["banane", "cerise"] — index 1 inclus, 3 exclu
print(fruits[:2])    # ["pomme", "banane"] — du début à l'index 2 (exclu)
print(fruits[3:])    # ["datte", "figue"] — de l'index 3 jusqu'à la fin
print(fruits[::2])   # ["pomme", "cerise", "figue"] — un élément sur deux
```

---

## Parcourir une liste

```python
prenoms = ["Alice", "Bob", "Charlie"]

# Parcourir les éléments
for prenom in prenoms:
    print(f"Bonjour, {prenom} !")

# Parcourir avec l'index
for i, prenom in enumerate(prenoms):
    print(f"{i + 1}. {prenom}")
# Affiche :
# 1. Alice
# 2. Bob
# 3. Charlie
```

---

## Les listes en compréhension

Une façon élégante de créer des listes :

```python
# Sans compréhension
carres = []
for i in range(1, 6):
    carres.append(i ** 2)

# Avec compréhension (plus pythonique)
carres = [i ** 2 for i in range(1, 6)]
print(carres)   # [1, 4, 9, 16, 25]

# Avec un filtre
pairs = [i for i in range(20) if i % 2 == 0]
print(pairs)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

!!! note "À retenir"
    - Une liste est une collection ordonnée entre crochets `[]`
    - Les indices commencent à 0 ; `-1` accède au dernier élément
    - `append()` ajoute à la fin, `insert()` à une position précise
    - `remove()` supprime par valeur, `del` et `pop()` par index
    - `len()`, `min()`, `max()`, `sum()` pour les statistiques
    - `sort()` trie en place, `sorted()` retourne une nouvelle liste
    - Le slicing `[start:stop]` extrait une portion de liste
