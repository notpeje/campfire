# Variables et types de données

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras créer des variables, comprendre les différents types de données en Python, et effectuer des opérations de base.

## Qu'est-ce qu'une variable ?

Une variable, c'est une **boîte avec une étiquette**. Tu ranges une valeur dedans, tu lui donnes un nom, et tu peux la retrouver plus tard.

```python
# On crée une variable "prenom" qui contient la valeur "Alice"
prenom = "Alice"

# On peut l'utiliser partout ensuite
print(prenom)       # Affiche : Alice
print("Bonjour, " + prenom + " !")  # Affiche : Bonjour, Alice !
```

Le signe `=` ne signifie pas "est égal à" au sens mathématique — il signifie **"assigne la valeur à droite à la variable à gauche"**.

---

## Les types de données principaux

Python reconnaît automatiquement le type d'une valeur. Tu n'as pas besoin de le préciser.

### Les nombres entiers (`int`)

```python
age = 28
annee_naissance = 1996
nombre_de_chats = 3

print(age + 10)    # 38
print(annee_naissance + age)  # 2024
```

### Les nombres décimaux (`float`)

```python
prix = 4.99
temperature = -3.5
pi = 3.14159

print(prix * 2)    # 9.98
```

### Les chaînes de caractères (`str`)

Une chaîne, c'est du texte. Elle est toujours entourée de guillemets simples `'...'` ou doubles `"..."`.

```python
ville = "Paris"
message = 'Bienvenue à bord !'
phrase_longue = "Python est un langage de programmation très polyvalent."

print(len(ville))    # 5 — longueur de la chaîne
print(ville.upper()) # PARIS — tout en majuscules
print(ville.lower()) # paris — tout en minuscules
```

### Les booléens (`bool`)

Un booléen ne peut valoir que deux choses : `True` (vrai) ou `False` (faux).

```python
est_majeur = True
a_un_chien = False

print(est_majeur)   # True
```

---

## Opérations courantes

### Sur les nombres

```python
a = 10
b = 3

print(a + b)   # 13 — addition
print(a - b)   # 7  — soustraction
print(a * b)   # 30 — multiplication
print(a / b)   # 3.333... — division (toujours un float)
print(a // b)  # 3  — division entière (sans la virgule)
print(a % b)   # 1  — modulo (reste de la division)
print(a ** b)  # 1000 — puissance (10³)
```

### Sur les chaînes

```python
prenom = "Alice"
nom = "Dupont"

# Concaténation (coller deux chaînes)
nom_complet = prenom + " " + nom
print(nom_complet)   # Alice Dupont

# Répétition
print("ha" * 3)      # hahaha

# f-strings — la façon moderne d'insérer des variables dans du texte
age = 28
message = f"Bonjour, je m'appelle {prenom} et j'ai {age} ans."
print(message)       # Bonjour, je m'appelle Alice et j'ai 28 ans.
```

!!! tip "Les f-strings sont tes amis"
    Les **f-strings** (chaînes préfixées par `f`) sont la méthode recommandée pour construire du texte avec des variables. Mets simplement tes variables entre `{}` dans la chaîne.

---

## Connaître le type d'une variable

```python
age = 28
prix = 4.99
ville = "Lyon"
actif = True

print(type(age))    # <class 'int'>
print(type(prix))   # <class 'float'>
print(type(ville))  # <class 'str'>
print(type(actif))  # <class 'bool'>
```

---

## Modifier une variable

Une variable peut changer de valeur au cours du programme :

```python
score = 0
print(score)   # 0

score = score + 10   # on ajoute 10 au score actuel
print(score)   # 10

score += 5     # raccourci pour score = score + 5
print(score)   # 15
```

!!! warning "Noms de variables"
    Les noms de variables ont des règles :
    - Commence par une lettre ou `_` (pas un chiffre)
    - Contient uniquement des lettres, chiffres, et `_`
    - Pas de caractères spéciaux (pas d'accents, pas d'espaces)
    - Pas de mots-clés Python réservés (`for`, `if`, `class`...)

    ```python
    age_utilisateur = 25    # ✅ valide
    2eme_essai = "non"      # ❌ commence par un chiffre
    mon prénom = "Alice"    # ❌ contient un espace
    ```

    Par convention, on utilise le `snake_case` en Python : des mots en minuscules séparés par des underscores.

!!! note "À retenir"
    - Une variable stocke une valeur et porte un nom
    - Les 4 types de base : `int`, `float`, `str`, `bool`
    - Les f-strings permettent d'insérer des variables dans du texte : `f"Bonjour {prenom}"`
    - `type()` permet de connaître le type d'une valeur
    - Convention de nommage : `snake_case`
