# Classes et objets

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras créer tes propres classes en Python, instancier des objets, et comprendre la différence entre attributs et méthodes.

## Pourquoi la POO ?

Jusqu'ici, tu as utilisé des fonctions et des variables séparées. Mais dans la vraie vie, les données et les actions qui s'y rapportent vont ensemble.

Un compte bancaire, c'est un **solde** (donnée) + des actions comme **déposer** et **retirer** (comportements). La POO permet de regrouper tout ça dans un seul objet cohérent.

---

## Les classes — des plans de construction

Une **classe** est un plan, un moule. Un **objet** (ou instance) est ce qu'on crée à partir de ce plan.

```python
class Chien:
    """Représente un chien."""

    def __init__(self, nom, race, age):
        # __init__ est appelé automatiquement à la création de l'objet
        self.nom = nom      # attribut d'instance
        self.race = race
        self.age = age

    def aboyer(self):
        print(f"{self.nom} : Ouaf !")

    def se_presenter(self):
        print(f"Je suis {self.nom}, un {self.race} de {self.age} ans.")
```

**Décryptage :**
- `class Chien:` définit la classe
- `__init__` est le **constructeur** — il s'exécute quand on crée un objet
- `self` représente l'objet lui-même — toujours le premier paramètre des méthodes
- `self.nom = nom` crée un **attribut** sur l'objet

---

## Créer des objets (instanciation)

```python
# On crée des instances de la classe Chien
rex = Chien("Rex", "Berger Allemand", 3)
bella = Chien("Bella", "Labrador", 5)

# Accéder aux attributs
print(rex.nom)    # Rex
print(bella.age)  # 5

# Appeler des méthodes
rex.aboyer()              # Rex : Ouaf !
bella.se_presenter()      # Je suis Bella, un Labrador de 5 ans.
```

Chaque objet est **indépendant** — modifier `rex` n'affecte pas `bella`.

---

## Les attributs

### Attributs d'instance vs attributs de classe

```python
class CompteBancaire:

    taux_interet = 0.02   # attribut de classe — partagé entre tous les comptes

    def __init__(self, titulaire, solde_initial=0):
        self.titulaire = titulaire     # attribut d'instance — propre à chaque compte
        self.solde = solde_initial

    def deposer(self, montant):
        if montant > 0:
            self.solde += montant
            print(f"Dépôt de {montant:.2f} €. Nouveau solde : {self.solde:.2f} €")

    def retirer(self, montant):
        if montant > self.solde:
            print("Solde insuffisant.")
        elif montant > 0:
            self.solde -= montant
            print(f"Retrait de {montant:.2f} €. Nouveau solde : {self.solde:.2f} €")

    def appliquer_interets(self):
        interets = self.solde * CompteBancaire.taux_interet
        self.solde += interets
        print(f"Intérêts appliqués : +{interets:.2f} €")

    def afficher_solde(self):
        print(f"Solde de {self.titulaire} : {self.solde:.2f} €")


# Utilisation
compte_alice = CompteBancaire("Alice", 1000)
compte_bob = CompteBancaire("Bob", 500)

compte_alice.deposer(250)      # Dépôt de 250.00 €. Nouveau solde : 1250.00 €
compte_bob.retirer(200)        # Retrait de 200.00 €. Nouveau solde : 300.00 €
compte_alice.appliquer_interets()
compte_alice.afficher_solde()  # Solde de Alice : 1275.00 €
compte_bob.afficher_solde()    # Solde de Bob : 300.00 €
```

---

## La méthode `__str__`

La méthode spéciale `__str__` définit ce qui s'affiche quand on fait `print(objet)` :

```python
class Livre:
    def __init__(self, titre, auteur, annee):
        self.titre = titre
        self.auteur = auteur
        self.annee = annee

    def __str__(self):
        return f'"{self.titre}" par {self.auteur} ({self.annee})'


mon_livre = Livre("L'Étranger", "Albert Camus", 1942)
print(mon_livre)   # "L'Étranger" par Albert Camus (1942)
```

Sans `__str__`, `print(mon_livre)` afficherait quelque chose comme `<__main__.Livre object at 0x...>`.

---

## Modifier les attributs après création

```python
class Personne:
    def __init__(self, nom, age):
        self.nom = nom
        self.age = age

    def vieillir(self):
        self.age += 1
        print(f"{self.nom} a maintenant {self.age} ans.")


alice = Personne("Alice", 28)
alice.vieillir()         # Alice a maintenant 29 ans.
alice.age = 30           # modification directe possible
print(alice.age)         # 30
```

!!! warning "Accès direct vs méthodes"
    Modifier `alice.age = 30` directement fonctionne, mais ce n'est pas toujours souhaitable. Dans la prochaine leçon sur l'encapsulation, on verra comment contrôler cet accès.

---

## Exemple complet : une bibliothèque de livres

```python
class Livre:
    def __init__(self, titre, auteur, annee, disponible=True):
        self.titre = titre
        self.auteur = auteur
        self.annee = annee
        self.disponible = disponible

    def emprunter(self):
        if self.disponible:
            self.disponible = False
            print(f'"{self.titre}" a été emprunté.')
        else:
            print(f'"{self.titre}" est déjà emprunté.')

    def retourner(self):
        self.disponible = True
        print(f'"{self.titre}" a été retourné.')

    def __str__(self):
        statut = "disponible" if self.disponible else "emprunté"
        return f'"{self.titre}" ({self.auteur}, {self.annee}) — {statut}'


class Bibliotheque:
    def __init__(self, nom):
        self.nom = nom
        self.livres = []

    def ajouter(self, livre):
        self.livres.append(livre)
        print(f'"{livre.titre}" ajouté à la bibliothèque.')

    def afficher_catalogue(self):
        print(f"\n=== Catalogue de {self.nom} ===")
        for livre in self.livres:
            print(f"  {livre}")


# Utilisation
biblio = Bibliotheque("Ma bibliothèque")
biblio.ajouter(Livre("Dune", "Frank Herbert", 1965))
biblio.ajouter(Livre("1984", "George Orwell", 1949))
biblio.ajouter(Livre("Fondation", "Isaac Asimov", 1951))

biblio.afficher_catalogue()
biblio.livres[0].emprunter()
biblio.afficher_catalogue()
```

!!! note "À retenir"
    - Une **classe** est un plan ; un **objet** est une instance de ce plan
    - `__init__` est le constructeur, appelé à la création de l'objet
    - `self` représente l'instance elle-même dans les méthodes
    - Les **attributs** (`self.nom`) stockent les données de l'objet
    - Les **méthodes** sont des fonctions définies dans une classe
    - `__str__` définit la représentation textuelle de l'objet
