# Héritage

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras créer des classes qui héritent d'autres classes, réutiliser et spécialiser des comportements, et comprendre la hiérarchie de classes.

## Qu'est-ce que l'héritage ?

L'héritage permet de créer une nouvelle classe **basée sur une classe existante**. La nouvelle classe (classe fille) hérite automatiquement de tous les attributs et méthodes de la classe parente, et peut les compléter ou les modifier.

C'est le principe du "est un" : un `Chien` **est un** `Animal`. Un `VoitureElectrique` **est une** `Voiture`.

---

## Une classe parente simple

Commençons par une classe `Animal` qui représente des caractéristiques communes :

```python
class Animal:
    def __init__(self, nom, age):
        self.nom = nom
        self.age = age

    def manger(self):
        print(f"{self.nom} mange.")

    def dormir(self):
        print(f"{self.nom} dort.")

    def __str__(self):
        return f"{self.nom} ({self.age} ans)"
```

---

## Créer une classe fille

```python
class Chien(Animal):   # Chien hérite de Animal
    def __init__(self, nom, age, race):
        super().__init__(nom, age)   # appelle le __init__ du parent
        self.race = race             # attribut spécifique au Chien

    def aboyer(self):
        print(f"{self.nom} : Ouaf !")

    def __str__(self):
        return f"{self.nom} — {self.race} ({self.age} ans)"


class Chat(Animal):
    def __init__(self, nom, age, couleur):
        super().__init__(nom, age)
        self.couleur = couleur

    def miauler(self):
        print(f"{self.nom} : Miaou !")

    def ronronner(self):
        print(f"{self.nom} ronronne...")
```

`super()` permet d'appeler la méthode de la classe parente. Ici, on réutilise le `__init__` de `Animal` pour ne pas dupliquer le code.

---

## Utiliser les classes filles

```python
rex = Chien("Rex", 3, "Berger Allemand")
luna = Chat("Luna", 5, "grise")

# Méthodes héritées de Animal
rex.manger()    # Rex mange.
luna.dormir()   # Luna dort.

# Méthodes spécifiques
rex.aboyer()      # Rex : Ouaf !
luna.miauler()    # Luna : Miaou !
luna.ronronner()  # Luna ronronne...

# __str__ surchargé
print(rex)    # Rex — Berger Allemand (3 ans)
print(luna)   # Luna (5 ans) — utilise __str__ de Animal car pas surchargé dans Chat
```

---

## Surcharger une méthode (override)

On peut **redéfinir** une méthode héritée pour adapter son comportement :

```python
class Animal:
    def faire_du_bruit(self):
        print("...")   # comportement générique

class Chien(Animal):
    def faire_du_bruit(self):
        print("Ouaf !")   # comportement spécifique

class Chat(Animal):
    def faire_du_bruit(self):
        print("Miaou !")

class Poisson(Animal):
    pass   # pas de surcharge → utilise le comportement de Animal

animaux = [Chien(), Chat(), Poisson()]
for animal in animaux:
    animal.faire_du_bruit()

# Affiche :
# Ouaf !
# Miaou !
# ...
```

C'est le **polymorphisme** : le même appel (`faire_du_bruit()`) produit des résultats différents selon le type de l'objet. Python choisit automatiquement la bonne méthode.

---

## Héritage en chaîne

L'héritage peut s'enchaîner sur plusieurs niveaux :

```python
class Vehicule:
    def __init__(self, marque, vitesse_max):
        self.marque = marque
        self.vitesse_max = vitesse_max

    def decrire(self):
        print(f"{self.marque} — vitesse max : {self.vitesse_max} km/h")


class Voiture(Vehicule):
    def __init__(self, marque, vitesse_max, nb_portes):
        super().__init__(marque, vitesse_max)
        self.nb_portes = nb_portes

    def klaxonner(self):
        print("Pouet !")


class VoitureElectrique(Voiture):
    def __init__(self, marque, vitesse_max, nb_portes, autonomie):
        super().__init__(marque, vitesse_max, nb_portes)
        self.autonomie = autonomie   # km d'autonomie

    def recharger(self):
        print(f"Recharge de la {self.marque} en cours...")

    def decrire(self):
        super().decrire()   # appelle la méthode du parent
        print(f"  Autonomie : {self.autonomie} km — Voiture électrique")


tesla = VoitureElectrique("Tesla Model 3", 225, 4, 500)
tesla.decrire()    # hérite de Vehicule, surchargée ici
tesla.klaxonner()  # hérite de Voiture
tesla.recharger()  # propre à VoitureElectrique
```

---

## Vérifier l'héritage

```python
rex = Chien("Rex", 3, "Berger")

print(isinstance(rex, Chien))    # True
print(isinstance(rex, Animal))   # True — un Chien est aussi un Animal
print(isinstance(rex, Chat))     # False

print(issubclass(Chien, Animal))  # True — Chien hérite de Animal
print(issubclass(Animal, Chien))  # False — l'inverse n'est pas vrai
```

---

## Exemple complet : système de paiement

```python
class Paiement:
    """Classe de base pour tous les moyens de paiement."""

    def __init__(self, montant):
        self.montant = montant

    def valider(self):
        raise NotImplementedError("Les sous-classes doivent implémenter valider()")

    def __str__(self):
        return f"Paiement de {self.montant:.2f} €"


class PaiementCarteBancaire(Paiement):
    def __init__(self, montant, numero_carte):
        super().__init__(montant)
        self.numero_carte = numero_carte[-4:]  # on garde seulement les 4 derniers chiffres

    def valider(self):
        print(f"Paiement de {self.montant:.2f} € validé par carte (****{self.numero_carte})")


class PaiementPaypal(Paiement):
    def __init__(self, montant, email):
        super().__init__(montant)
        self.email = email

    def valider(self):
        print(f"Paiement de {self.montant:.2f} € validé via PayPal ({self.email})")


# Traitement générique — fonctionne avec tous les types de paiement
def traiter_commande(paiement):
    print(f"Traitement de la commande...")
    paiement.valider()
    print("Commande confirmée !")


traiter_commande(PaiementCarteBancaire(59.99, "1234567890123456"))
traiter_commande(PaiementPaypal(29.99, "alice@example.com"))
```

!!! note "À retenir"
    - `class Fille(Parent):` crée une classe qui hérite de `Parent`
    - `super().__init__(...)` appelle le constructeur du parent
    - Les méthodes héritées peuvent être **surchargées** (redéfinies)
    - `isinstance(obj, Classe)` vérifie si un objet est une instance d'une classe
    - Le polymorphisme : même appel → comportement différent selon le type
    - Principe : une classe fille "est un" de la classe parente
