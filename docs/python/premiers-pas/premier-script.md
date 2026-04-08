# Mon premier script Python

!!! tip "Objectif"
    À la fin de cette leçon, tu sauras créer un fichier Python, y écrire du code, et l'exécuter depuis le terminal.

## Créer ton premier fichier

1. Crée un dossier sur ton bureau appelé `campfire`
2. Ouvre ce dossier dans VS Code (Fichier → Ouvrir le dossier)
3. Crée un nouveau fichier : clic droit dans l'explorateur → *Nouveau fichier* → nomme-le `bonjour.py`

Le `.py` à la fin indique à Python (et à ton éditeur) que c'est un fichier Python.

---

## Ton premier programme

Dans le fichier `bonjour.py`, écris ceci :

```python
print("Bonjour, monde !")
```

`print()` est une **fonction** — un ordre qu'on donne à Python. Ici, on lui dit d'afficher du texte à l'écran. Le texte est entre guillemets parce que c'est une **chaîne de caractères** (on verra ça en détail dans la prochaine leçon).

---

## Exécuter le script

Ouvre le terminal dans VS Code (Terminal → Nouveau terminal) et tape :

```bash
python bonjour.py
```

Tu devrais voir apparaître :

```
Bonjour, monde !
```

Félicitations — tu viens d'écrire et d'exécuter ton premier programme Python !

!!! note "Sur macOS/Linux"
    Si `python` ne fonctionne pas, essaie `python3 bonjour.py`.

---

## Comprendre ce qui se passe

```python
print("Bonjour, monde !")
# ↑ fonction  ↑ argument (ce qu'on lui passe)
```

Python lit ton fichier de haut en bas. Chaque ligne est une instruction. Ici, il n'y a qu'une instruction : appeler `print()` avec le texte `"Bonjour, monde !"`.

---

## Aller un peu plus loin

Modifie ton script pour afficher plusieurs lignes :

```python
print("Bonjour, monde !")
print("Je m'appelle Python.")
print("J'ai été créé en 1991 par Guido van Rossum.")
```

Sauvegarde le fichier (Ctrl+S) et relance :

```bash
python bonjour.py
```

Tu verras les trois lignes s'afficher dans l'ordre. Python exécute chaque instruction de haut en bas.

---

## Ajouter des commentaires

Les **commentaires** sont des lignes que Python ignore complètement. Ils servent à expliquer le code aux humains (toi, et ceux qui liront ton code plus tard).

```python
# Ceci est un commentaire — Python l'ignore
print("Bonjour, monde !")  # On peut aussi commenter en fin de ligne

# Afficher une information sur Python
print("Python est né en 1991.")
```

Un commentaire commence toujours par `#`. Prends l'habitude d'en écrire : dans quelques semaines, tu seras content de comprendre ce que tu avais écrit !

---

!!! warning "Attention aux majuscules"
    Python est sensible à la casse. `Print` avec un P majuscule ne fonctionnera pas — c'est `print` en minuscules.

    ```python
    Print("Bonjour")  # ❌ NameError: name 'Print' is not defined
    print("Bonjour")  # ✅ fonctionne
    ```

!!! note "À retenir"
    - Un fichier Python a l'extension `.py`
    - On lance un script avec `python nom_du_fichier.py`
    - `print()` affiche du texte à l'écran
    - Les commentaires commencent par `#` et sont ignorés par Python
    - Python est sensible à la casse
