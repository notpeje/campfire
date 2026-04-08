# Fonctions

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras créer tes propres fonctions pour organiser ton code, éviter les répétitions, et rendre ton programme plus lisible et maintenable.

## Pourquoi les fonctions ?

Imagine un programme qui calcule plusieurs fois la surface d'un rectangle. Sans fonction, tu réécris la même formule à chaque fois. Si tu fais une erreur, tu dois la corriger partout.

Avec une fonction, tu écris la logique **une seule fois** et tu l'appelles autant de fois que tu veux.

---

## Définir une fonction

```python
def dire_bonjour():
    print("Bonjour !")
    print("Comment vas-tu ?")
```

- `def` signifie "définir une fonction"
- `dire_bonjour` est le nom de la fonction (mêmes règles que les variables)
- `()` contient les paramètres (ici, aucun)
- `:` et l'indentation délimitent le corps de la fonction

**Définir une fonction ne l'exécute pas.** Pour l'exécuter, on l'**appelle** :

```python
dire_bonjour()   # Affiche : Bonjour ! \n Comment vas-tu ?
dire_bonjour()   # On peut l'appeler autant de fois qu'on veut
```

---

## Les paramètres

Les paramètres permettent de passer des informations à la fonction :

```python
def saluer(prenom):
    print(f"Bonjour, {prenom} !")

saluer("Alice")   # Affiche : Bonjour, Alice !
saluer("Bob")     # Affiche : Bonjour, Bob !
```

### Plusieurs paramètres

```python
def calculer_surface(longueur, largeur):
    surface = longueur * largeur
    print(f"Surface : {surface} m²")

calculer_surface(5, 3)    # Surface : 15 m²
calculer_surface(10, 2.5) # Surface : 25.0 m²
```

### Paramètres avec valeur par défaut

```python
def saluer(prenom, langue="fr"):
    if langue == "fr":
        print(f"Bonjour, {prenom} !")
    elif langue == "en":
        print(f"Hello, {prenom}!")
    elif langue == "es":
        print(f"¡Hola, {prenom}!")

saluer("Alice")          # Bonjour, Alice ! (valeur par défaut : "fr")
saluer("Bob", "en")      # Hello, Bob!
saluer("Carlos", "es")   # ¡Hola, Carlos!
```

---

## La valeur de retour (`return`)

Une fonction peut **retourner** un résultat, qu'on peut ensuite utiliser :

```python
def calculer_surface(longueur, largeur):
    surface = longueur * largeur
    return surface   # renvoie la valeur au lieu de l'afficher

# On récupère le résultat dans une variable
ma_surface = calculer_surface(5, 3)
print(f"La surface est {ma_surface} m²")

# Ou on l'utilise directement dans une expression
if calculer_surface(4, 4) > 20:
    print("Grande pièce !")
```

!!! tip "print() vs return"
    `print()` affiche quelque chose à l'écran pour l'humain.
    `return` renvoie une valeur au code qui a appelé la fonction.

    En général, préfère `return` — ton code sera plus réutilisable.

    ```python
    # ❌ Moins réutilisable — affiche mais ne retourne rien
    def doubler(n):
        print(n * 2)

    # ✅ Plus réutilisable — on peut utiliser le résultat
    def doubler(n):
        return n * 2

    resultat = doubler(5)
    print(resultat)           # 10
    print(doubler(3) + 1)     # 7
    ```

---

## La portée des variables

Les variables créées **à l'intérieur** d'une fonction n'existent que dans cette fonction :

```python
def calculer():
    resultat = 42   # variable locale
    return resultat

# print(resultat)   # ❌ NameError — "resultat" n'existe pas ici
valeur = calculer()
print(valeur)       # ✅ 42
```

---

## Exemple complet

```python
def calculer_prix_ttc(prix_ht, taux_tva=20):
    """Calcule le prix TTC à partir du prix HT et du taux de TVA."""
    coefficient = 1 + taux_tva / 100
    return round(prix_ht * coefficient, 2)

def afficher_facture(articles):
    """Affiche une facture simple avec le total TTC."""
    print("=== FACTURE ===")
    total = 0
    for nom, prix_ht in articles:
        prix_ttc = calculer_prix_ttc(prix_ht)
        print(f"  {nom} : {prix_ht:.2f} € HT → {prix_ttc:.2f} € TTC")
        total += prix_ttc
    print(f"  TOTAL : {total:.2f} € TTC")
    print("===============")

# Liste d'articles (nom, prix HT)
mes_achats = [
    ("Livre Python", 25.00),
    ("Clavier", 79.99),
    ("Souris", 34.50),
]

afficher_facture(mes_achats)
```

Les **docstrings** (les textes entre `"""`) servent à documenter les fonctions. C'est une bonne pratique.

---

!!! note "À retenir"
    - `def nom():` définit une fonction
    - Les paramètres permettent de passer des données à la fonction
    - Les paramètres avec valeur par défaut sont optionnels à l'appel
    - `return` renvoie un résultat
    - Les variables locales n'existent que dans la fonction où elles sont créées
    - Préfère `return` à `print()` pour des fonctions réutilisables
