# Encapsulation

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras protéger les données internes d'un objet, contrôler leur accès via des propriétés, et comprendre les conventions de visibilité en Python.

## Qu'est-ce que l'encapsulation ?

L'**encapsulation** consiste à **cacher les détails internes** d'un objet et à n'exposer que ce qui est nécessaire. C'est comme une machine à café : tu appuies sur un bouton (interface publique) sans te préoccuper des mécanismes internes (détails cachés).

Sans encapsulation, n'importe quelle partie du code peut modifier directement les données d'un objet, ce qui peut mener à des états incohérents.

---

## Le problème sans encapsulation

```python
class CompteBancaire:
    def __init__(self, titulaire, solde):
        self.titulaire = titulaire
        self.solde = solde

compte = CompteBancaire("Alice", 1000)

# Rien n'empêche de faire ça :
compte.solde = -99999   # ❌ Un solde négatif sans retrait... incohérent !
print(compte.solde)     # -99999
```

---

## Les conventions de visibilité en Python

Python ne bloque pas vraiment l'accès aux attributs (contrairement à Java ou C++), mais il utilise des **conventions de nommage** pour signaler la visibilité souhaitée.

### Attribut public

```python
self.nom = "Alice"   # accessible partout, sans restriction
```

### Attribut "protégé" — un underscore `_`

```python
self._solde = 1000   # convention : "usage interne, ne pas modifier directement"
```

Un seul underscore est une **convention** — Python n'empêche pas l'accès, mais c'est un signal aux développeurs.

### Attribut "privé" — deux underscores `__`

```python
self.__solde = 1000   # Python applique le name mangling
```

Avec deux underscores, Python renomme l'attribut en interne (`_CompteBancaire__solde`), rendant l'accès direct difficile (mais pas impossible).

---

## Les propriétés avec `@property`

La façon pythonique de contrôler l'accès aux attributs : les **propriétés**. Elles permettent d'accéder à un attribut comme s'il était public, tout en exécutant du code en coulisses.

```python
class CompteBancaire:
    def __init__(self, titulaire, solde_initial=0):
        self.titulaire = titulaire
        self._solde = solde_initial   # attribut "protégé"

    @property
    def solde(self):
        """Getter — retourne le solde."""
        return self._solde

    @solde.setter
    def solde(self, nouveau_solde):
        """Setter — valide avant de modifier."""
        if nouveau_solde < 0:
            raise ValueError("Le solde ne peut pas être négatif.")
        self._solde = nouveau_solde

    def deposer(self, montant):
        if montant <= 0:
            raise ValueError("Le montant doit être positif.")
        self._solde += montant
        print(f"Dépôt de {montant:.2f} €. Nouveau solde : {self._solde:.2f} €")

    def retirer(self, montant):
        if montant <= 0:
            raise ValueError("Le montant doit être positif.")
        if montant > self._solde:
            raise ValueError("Solde insuffisant.")
        self._solde -= montant
        print(f"Retrait de {montant:.2f} €. Nouveau solde : {self._solde:.2f} €")

    def __str__(self):
        return f"Compte de {self.titulaire} — solde : {self._solde:.2f} €"


# Utilisation
compte = CompteBancaire("Alice", 1000)

# Accès comme un attribut normal (passe par le getter)
print(compte.solde)   # 1000

# Modification contrôlée (passe par le setter)
compte.solde = 500    # ✅ valide
print(compte.solde)   # 500

try:
    compte.solde = -100   # ❌ ValueError
except ValueError as e:
    print(f"Erreur : {e}")

compte.deposer(250)
compte.retirer(100)
```

---

## Propriété en lecture seule

```python
class Cercle:
    def __init__(self, rayon):
        self._rayon = rayon

    @property
    def rayon(self):
        return self._rayon

    @rayon.setter
    def rayon(self, valeur):
        if valeur <= 0:
            raise ValueError("Le rayon doit être positif.")
        self._rayon = valeur

    @property
    def aire(self):
        """Propriété calculée — pas de setter."""
        import math
        return round(math.pi * self._rayon ** 2, 2)

    @property
    def perimetre(self):
        import math
        return round(2 * math.pi * self._rayon, 2)


c = Cercle(5)
print(c.rayon)      # 5
print(c.aire)       # 78.54
print(c.perimetre)  # 31.42

c.rayon = 10
print(c.aire)       # 314.16 — recalculée automatiquement

# c.aire = 100    # ❌ AttributeError — pas de setter pour aire
```

`aire` et `perimetre` sont des propriétés **en lecture seule** — elles n'ont pas de setter.

---

## Méthodes privées

On peut aussi "privatiser" des méthodes :

```python
class GestionMotDePasse:
    def __init__(self, mot_de_passe):
        self._hash = self.__hasher(mot_de_passe)   # méthode privée

    def __hasher(self, mdp):
        """Méthode interne — ne devrait pas être appelée de l'extérieur."""
        # Simulation simplifiée d'un hash
        return sum(ord(c) for c in mdp)

    def verifier(self, tentative):
        return self.__hasher(tentative) == self._hash


gestionnaire = GestionMotDePasse("mon_super_mdp")
print(gestionnaire.verifier("mauvais_mdp"))      # False
print(gestionnaire.verifier("mon_super_mdp"))    # True
# gestionnaire.__hasher("test")   # ❌ AttributeError
```

---

## Récapitulatif des conventions

```python
class Exemple:
    def __init__(self):
        self.public = "accessible partout"
        self._protege = "convention : usage interne"
        self.__prive = "name mangling — difficile d'y accéder"

    def methode_publique(self):
        pass

    def _methode_interne(self):
        pass

    def __methode_privee(self):
        pass
```

| Convention | Signification |
|---|---|
| `attribut` | Public — accessible de partout |
| `_attribut` | Protégé — convention, usage interne |
| `__attribut` | Privé — name mangling, accès difficile |
| `@property` | Getter contrôlé |
| `@attr.setter` | Setter avec validation |

---

!!! warning "Python fait confiance aux développeurs"
    Python n'interdit pas vraiment l'accès aux attributs privés. Les underscores sont des **conventions** et un signal de bonne foi. La philosophie Python : "nous sommes tous des adultes responsables".

    Si tu vois `_attribut` dans un code, respecte la convention et n'y touche pas directement depuis l'extérieur de la classe.

!!! note "À retenir"
    - L'encapsulation protège les données internes d'un objet
    - `_attr` : convention "protégé", usage interne
    - `__attr` : name mangling, "privé" en pratique
    - `@property` crée un getter — accès comme un attribut
    - `@attr.setter` crée un setter — valide avant de modifier
    - Une propriété sans setter est en lecture seule
    - Python fait confiance aux conventions plutôt qu'aux restrictions dures
