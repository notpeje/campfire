# Installation de Python

!!! tip "Objectif"
    À la fin de cette leçon, tu auras Python installé sur ta machine et tu sauras ouvrir un terminal pour vérifier que tout fonctionne.

## Pourquoi installer Python ?

Python est un langage **interprété** : tu écris du texte dans un fichier `.py`, et Python le lit et l'exécute ligne par ligne. Pour que ça fonctionne, il faut d'abord installer l'interpréteur Python sur ta machine.

---

## Vérifier si Python est déjà installé

Avant tout, vérifie si Python n'est pas déjà présent. Ouvre un terminal et tape :

```bash
python --version
```

Si tu vois quelque chose comme `Python 3.12.0`, c'est bon — Python est déjà là. Tu peux passer à la leçon suivante.

Si tu obtiens une erreur, suis les instructions ci-dessous selon ton système.

---

## Installation selon ton système

=== "Windows"

    1. Va sur [python.org](https://www.python.org/downloads/)
    2. Clique sur le bouton **Download Python 3.x.x**
    3. Lance l'installateur téléchargé
    4. **Attention** : coche la case **"Add Python to PATH"** avant de cliquer sur *Install Now*

    !!! warning "La case PATH est cruciale"
        Sans cocher "Add Python to PATH", tu ne pourras pas lancer Python depuis le terminal. Si tu l'as oublié, désinstalle et réinstalle Python en cochant bien cette option.

    Une fois l'installation terminée, ouvre le **Invite de commandes** (cherche `cmd` dans le menu Démarrer) et vérifie :

    ```bash
    python --version
    ```

=== "macOS"

    macOS inclut une ancienne version de Python, mais il vaut mieux installer la version officielle.

    **Avec Homebrew (recommandé) :**

    Si tu as [Homebrew](https://brew.sh/) installé :

    ```bash
    brew install python
    ```

    **Sans Homebrew :**

    1. Va sur [python.org](https://www.python.org/downloads/)
    2. Télécharge le fichier `.pkg` pour macOS
    3. Suis l'installateur

    Ouvre le **Terminal** (Applications → Utilitaires → Terminal) et vérifie :

    ```bash
    python3 --version
    ```

    !!! note "python vs python3 sur macOS"
        Sur macOS, la commande `python` pointe souvent sur l'ancienne version 2. Utilise toujours `python3` pour être sûr d'utiliser Python 3.

=== "Linux"

    La plupart des distributions Linux ont Python 3 préinstallé. Vérifie :

    ```bash
    python3 --version
    ```

    Si ce n'est pas le cas, installe-le avec ton gestionnaire de paquets :

    ```bash
    # Ubuntu / Debian
    sudo apt update && sudo apt install python3

    # Fedora
    sudo dnf install python3

    # Arch Linux
    sudo pacman -S python
    ```

---

## Choisir un éditeur de texte

Pour écrire du code Python, tu as besoin d'un éditeur de texte. Voici les options les plus populaires :

| Éditeur | Pour qui ? |
|---|---|
| **VS Code** | La valeur sûre — gratuit, puissant, avec une excellente extension Python |
| **PyCharm Community** | Un IDE complet dédié à Python |
| **Thonny** | Idéal pour les débutants absolus |

Pour ce cours, nous utiliserons **VS Code**. Télécharge-le sur [code.visualstudio.com](https://code.visualstudio.com/), puis installe l'extension **Python** (cherche "Python" dans le panneau Extensions).

---

!!! note "À retenir"
    - Python s'installe depuis [python.org](https://www.python.org/downloads/)
    - Sur Windows : cocher "Add Python to PATH" est obligatoire
    - Sur macOS/Linux : utilise `python3` dans le terminal
    - Pour écrire du code : VS Code avec l'extension Python
