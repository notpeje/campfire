# Boucles

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras utiliser les boucles `for` et `while` pour répéter des actions automatiquement, sans réécrire le même code plusieurs fois.

## Pourquoi les boucles ?

Imagine que tu veuilles afficher les nombres de 1 à 100. Sans boucle, tu écrirais 100 lignes `print()`. Avec une boucle, tu l'écris une seule fois.

Les boucles permettent de **répéter un bloc de code** un certain nombre de fois, ou tant qu'une condition est vraie.

---

## La boucle `for`

La boucle `for` est idéale quand tu sais à l'avance combien de fois tu veux répéter.

### Parcourir une liste

```python
fruits = ["pomme", "banane", "cerise"]

for fruit in fruits:
    print(fruit)

# Affiche :
# pomme
# banane
# cerise
```

À chaque tour de boucle, la variable `fruit` prend la valeur de l'élément suivant de la liste.

### Répéter N fois avec `range()`

`range(n)` génère une séquence de nombres de `0` à `n-1` :

```python
for i in range(5):
    print(i)

# Affiche : 0, 1, 2, 3, 4
```

Pour commencer à 1 :

```python
for i in range(1, 6):
    print(i)

# Affiche : 1, 2, 3, 4, 5
```

Pour compter de 2 en 2 :

```python
for i in range(0, 11, 2):
    print(i)

# Affiche : 0, 2, 4, 6, 8, 10
```

### Parcourir une chaîne de caractères

```python
mot = "Python"

for lettre in mot:
    print(lettre)

# Affiche : P, y, t, h, o, n (une lettre par ligne)
```

---

## La boucle `while`

La boucle `while` répète tant qu'une condition est vraie. Elle est utile quand tu ne sais pas à l'avance combien de tours il faudra.

```python
compteur = 0

while compteur < 5:
    print(f"Tour numéro {compteur}")
    compteur += 1   # très important : on incrémente le compteur !

# Affiche : Tour numéro 0, 1, 2, 3, 4
```

!!! warning "Le risque de la boucle infinie"
    Si la condition du `while` ne devient jamais fausse, le programme tourne indéfiniment. C'est une **boucle infinie** — une erreur classique.

    ```python
    # ❌ Boucle infinie — n'essaie pas ça !
    compteur = 0
    while compteur < 5:
        print("Au secours !")
        # on oublie d'incrémenter compteur → il reste toujours à 0

    # ✅ Version correcte
    while compteur < 5:
        print("Tour ok")
        compteur += 1   # la condition deviendra fausse à compteur == 5
    ```

    Si tu te retrouves dans une boucle infinie, appuie sur `Ctrl+C` dans le terminal pour arrêter le programme.

---

## `break` et `continue`

### `break` — sortir d'une boucle

```python
# Chercher un nombre dans une liste
nombres = [4, 7, 2, 9, 1, 5]

for nombre in nombres:
    if nombre == 9:
        print("Trouvé !")
        break   # on sort de la boucle immédiatement
    print(f"Pas encore... ({nombre})")

# Affiche :
# Pas encore... (4)
# Pas encore... (7)
# Pas encore... (2)
# Trouvé !
```

### `continue` — passer au tour suivant

```python
# Afficher uniquement les nombres pairs
for i in range(1, 11):
    if i % 2 != 0:
        continue    # on saute les impairs
    print(i)

# Affiche : 2, 4, 6, 8, 10
```

---

## Exemple concret : calculer la somme d'une liste

```python
depenses = [12.50, 8.00, 45.99, 3.20, 21.75]
total = 0

for depense in depenses:
    total += depense

print(f"Total des dépenses : {total:.2f} €")
# Affiche : Total des dépenses : 91.44 €
```

## Exemple concret : deviner un nombre

```python
nombre_secret = 42
tentative = 0

# Dans un vrai programme, on demanderait la saisie à l'utilisateur
# Ici on simule avec une variable
mes_essais = [10, 50, 42]

for essai in mes_essais:
    tentative += 1
    if essai < nombre_secret:
        print(f"Essai {tentative} : {essai} → trop petit")
    elif essai > nombre_secret:
        print(f"Essai {tentative} : {essai} → trop grand")
    else:
        print(f"Essai {tentative} : {essai} → Trouvé en {tentative} essais !")
        break
```

!!! note "À retenir"
    - `for x in collection` parcourt chaque élément d'une collection
    - `range(n)` génère les nombres de 0 à n-1
    - `while condition` répète tant que la condition est vraie
    - `break` sort immédiatement de la boucle
    - `continue` saute au tour suivant
    - Toujours s'assurer qu'une boucle `while` peut se terminer !
