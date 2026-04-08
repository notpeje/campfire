# Conditions

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras écrire des programmes qui prennent des décisions selon des conditions : faire une chose si une condition est vraie, une autre sinon.

## Pourquoi les conditions ?

Un programme qui fait toujours la même chose, c'est limité. Les conditions permettent d'adapter le comportement selon la situation.

Exemple : une appli qui affiche "Bonne nuit !" après 22h et "Bonjour !" avant. Sans conditions, impossible.

---

## La structure `if`

```python
age = 20

if age >= 18:
    print("Tu es majeur.")
```

**Comment ça se lit :** "Si `age` est supérieur ou égal à 18, alors affiche 'Tu es majeur.'"

Deux choses importantes à noter :
1. La condition se termine par `:` (deux points)
2. Le code à exécuter est **indenté** — décalé de 4 espaces vers la droite

!!! warning "L'indentation est obligatoire en Python"
    Python utilise l'indentation (les espaces en début de ligne) pour délimiter les blocs de code. Si tu oublies les espaces, Python générera une erreur.

    ```python
    if age >= 18:
    print("Erreur !")      # ❌ IndentationError
    
    if age >= 18:
        print("Correct.")  # ✅
    ```

---

## `if` / `else`

Et si la condition est fausse ? C'est là qu'intervient `else` :

```python
age = 15

if age >= 18:
    print("Tu es majeur.")
else:
    print("Tu es mineur.")
```

`else` s'exécute quand la condition du `if` est fausse. Il n'a pas de condition propre — c'est le "sinon" du programme.

---

## `if` / `elif` / `else`

Pour tester plusieurs conditions en cascade, on utilise `elif` (contraction de "else if") :

```python
note = 14

if note >= 16:
    print("Très bien !")
elif note >= 12:
    print("Bien.")
elif note >= 10:
    print("Passable.")
else:
    print("Insuffisant.")
```

Python teste les conditions de haut en bas et s'arrête à la première qui est vraie.

---

## Les opérateurs de comparaison

| Opérateur | Signification | Exemple |
|---|---|---|
| `==` | Égal à | `age == 18` |
| `!=` | Différent de | `ville != "Paris"` |
| `>` | Strictement supérieur | `score > 100` |
| `<` | Strictement inférieur | `temperature < 0` |
| `>=` | Supérieur ou égal | `age >= 18` |
| `<=` | Inférieur ou égal | `prix <= 50` |

!!! warning "= vs =="
    `=` sert à **assigner** une valeur à une variable.
    `==` sert à **comparer** deux valeurs.

    ```python
    age = 18       # assigne 18 à la variable age
    age == 18      # compare age à 18 → True
    ```

    Confondre les deux est une erreur très courante chez les débutants !

---

## Les opérateurs logiques

On peut combiner plusieurs conditions avec `and`, `or`, et `not` :

```python
age = 25
a_un_billet = True

# AND — les deux conditions doivent être vraies
if age >= 18 and a_un_billet:
    print("Entrée autorisée.")

# OR — au moins une condition doit être vraie
heure = 8
if heure < 7 or heure > 22:
    print("Le magasin est fermé.")

# NOT — inverse la condition
est_ferme = False
if not est_ferme:
    print("Le magasin est ouvert.")
```

---

## Exemple complet

```python
# Simuler un distributeur de boissons
solde = 2.50
prix_cafe = 1.20
prix_eau = 0.50

boisson = "café"  # ce que l'utilisateur choisit

if boisson == "café":
    if solde >= prix_cafe:
        monnaie = solde - prix_cafe
        print(f"Voici votre café. Monnaie : {monnaie:.2f} €")
    else:
        print(f"Solde insuffisant. Il manque {prix_cafe - solde:.2f} €")
elif boisson == "eau":
    if solde >= prix_eau:
        monnaie = solde - prix_eau
        print(f"Voici votre eau. Monnaie : {monnaie:.2f} €")
    else:
        print(f"Solde insuffisant.")
else:
    print("Boisson non disponible.")
```

!!! note "À retenir"
    - `if` teste une condition ; le bloc indenté s'exécute si elle est vraie
    - `else` gère le cas contraire
    - `elif` permet de tester plusieurs conditions en cascade
    - Opérateurs de comparaison : `==`, `!=`, `>`, `<`, `>=`, `<=`
    - Opérateurs logiques : `and`, `or`, `not`
    - L'indentation (4 espaces) est **obligatoire** pour délimiter les blocs
