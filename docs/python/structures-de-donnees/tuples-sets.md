# Tuples et Sets

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras utiliser les tuples (séquences immuables) et les sets (ensembles uniques) — deux structures de données complémentaires aux listes et dictionnaires.

---

## Les Tuples

### Qu'est-ce qu'un tuple ?

Un **tuple** est une séquence ordonnée d'éléments, comme une liste, mais **immuable** : une fois créé, on ne peut pas le modifier.

```python
coordonnees = (48.8566, 2.3522)   # latitude, longitude de Paris
couleurs_primaires = ("rouge", "vert", "bleu")
point = (10, 20)
```

Les tuples s'écrivent avec des **parenthèses** (ou même sans).

### Accéder aux éléments

Comme pour les listes, on utilise les indices :

```python
couleurs = ("rouge", "vert", "bleu")

print(couleurs[0])   # rouge
print(couleurs[-1])  # bleu
print(len(couleurs)) # 3
```

### Pourquoi utiliser un tuple plutôt qu'une liste ?

L'**immuabilité** est un avantage dans certains cas :

```python
# ❌ Tentative de modification d'un tuple
point = (10, 20)
point[0] = 99   # TypeError: 'tuple' object does not support item assignment

# ✅ On peut le lire mais pas le modifier
x, y = point   # déballage (unpacking)
print(f"x = {x}, y = {y}")   # x = 10, y = 20
```

**Cas d'usage des tuples :**

- Coordonnées géographiques (ne changent pas)
- Clés de dictionnaire (les listes ne peuvent pas servir de clés, les tuples oui)
- Retourner plusieurs valeurs depuis une fonction
- Données qui ne doivent pas être accidentellement modifiées

### Retourner plusieurs valeurs d'une fonction

```python
def calculer_stats(notes):
    return min(notes), max(notes), sum(notes) / len(notes)

minimum, maximum, moyenne = calculer_stats([14, 17, 11, 19, 13])
print(f"Min : {minimum}, Max : {maximum}, Moyenne : {moyenne:.1f}")
# Min : 11, Max : 19, Moyenne : 14.8
```

### Tuple comme clé de dictionnaire

```python
# Les tuples peuvent servir de clés de dictionnaire
distances = {
    ("Paris", "Lyon"): 465,
    ("Paris", "Bordeaux"): 580,
    ("Lyon", "Marseille"): 315,
}

print(distances[("Paris", "Lyon")])   # 465
```

---

## Les Sets

### Qu'est-ce qu'un set ?

Un **set** (ensemble) est une collection **non ordonnée** d'éléments **uniques**. Impossible d'y avoir des doublons.

```python
fruits = {"pomme", "banane", "cerise", "banane", "pomme"}
print(fruits)   # {"pomme", "banane", "cerise"} — les doublons sont éliminés
```

!!! warning "Attention à l'ordre"
    Un set n'a pas d'ordre défini. Tu ne peux pas accéder à ses éléments par un index. Si l'ordre compte, utilise une liste.

### Créer un set

```python
# Depuis des accolades
tags = {"python", "dev", "programmation"}

# Depuis une liste (élimine les doublons automatiquement)
nombres = [1, 2, 2, 3, 3, 3, 4]
uniques = set(nombres)
print(uniques)   # {1, 2, 3, 4}

# Set vide (attention : {} crée un dictionnaire vide, pas un set !)
set_vide = set()
```

### Opérations sur les sets

```python
a = {"python", "java", "javascript"}
b = {"javascript", "rust", "go", "python"}

# Union — tous les éléments des deux sets
print(a | b)   # {"python", "java", "javascript", "rust", "go"}

# Intersection — éléments présents dans les deux
print(a & b)   # {"python", "javascript"}

# Différence — éléments de a absents dans b
print(a - b)   # {"java"}

# Différence symétrique — éléments présents dans l'un OU l'autre, mais pas les deux
print(a ^ b)   # {"java", "rust", "go"}
```

### Ajouter et supprimer des éléments

```python
langages = {"python", "java"}

langages.add("rust")          # ajouter un élément
langages.discard("java")      # supprimer (sans erreur si absent)
langages.remove("python")     # supprimer (erreur si absent)

print(langages)   # {"rust"}
```

### Vérifier l'appartenance

```python
autorisés = {"Alice", "Bob", "Charlie"}

utilisateur = "Alice"
if utilisateur in autorisés:
    print(f"{utilisateur} a accès.")
else:
    print("Accès refusé.")
```

La vérification `in` est beaucoup plus rapide dans un set que dans une liste — très utile pour les grandes collections.

---

## Quand utiliser quoi ?

| Structure | Ordonnée | Modifiable | Doublons | Cas d'usage |
|---|---|---|---|---|
| `list` | Oui | Oui | Oui | Séquence générale |
| `tuple` | Oui | Non | Oui | Données fixes, retour multiple |
| `set` | Non | Oui | Non | Unicité, opérations ensemblistes |
| `dict` | Oui* | Oui | Clés non | Associations clé/valeur |

*Les dictionnaires préservent l'ordre d'insertion depuis Python 3.7.

---

## Exemple concret : trouver les tags communs

```python
# Deux articles de blog avec leurs tags
article1_tags = {"python", "programmation", "débutant", "tutorial"}
article2_tags = {"python", "data-science", "pandas", "débutant"}

# Tags en commun
communs = article1_tags & article2_tags
print(f"Tags communs : {communs}")   # {"python", "débutant"}

# Tous les tags uniques
tous = article1_tags | article2_tags
print(f"Tous les tags : {tous}")

# Tags exclusifs à l'article 1
exclusifs = article1_tags - article2_tags
print(f"Tags exclusifs à l'article 1 : {exclusifs}")   # {"programmation", "tutorial"}
```

!!! note "À retenir"
    - **Tuple** : séquence ordonnée et immuable, entre `()`
    - **Set** : collection non ordonnée sans doublons, entre `{}`
    - Le tuple est utile pour les données fixes et le retour multiple de fonctions
    - Le set est utile pour l'unicité et les opérations ensemblistes (`|`, `&`, `-`)
    - `set()` sur une liste élimine les doublons automatiquement
