# Liste

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai creare e manipolare le liste Python : aggiungere, rimuovere, ordinare e scorrere elementi.

## Cos'è una lista ?

Una lista è una **collezione ordinata di elementi**. Immagina una lista della spesa, una playlist, una classifica di punteggi — ecco cosa rappresenta una lista in Python.

```python
spesa = ["latte", "pane", "uova", "formaggio"]
punteggi = [150, 230, 89, 312, 45]
vuota = []   # una lista può essere vuota
```

Una lista può contenere qualsiasi tipo di dati, anche misti :

```python
misto = ["Alice", 28, True, 3.14]
```

---

## Accedere agli elementi

Gli elementi di una lista sono numerati a partire da **0** (non da 1).

```python
frutti = ["mela", "banana", "ciliegia", "dattero"]
#           [0]      [1]       [2]         [3]

print(frutti[0])   # mela
print(frutti[2])   # ciliegia
print(frutti[-1])  # dattero — l'ultimo elemento
print(frutti[-2])  # ciliegia — il penultimo
```

!!! warning "IndexError"
    Se chiedi un indice che non esiste, Python genera un errore :

    ```python
    frutti = ["mela", "banana"]
    print(frutti[5])   # ❌ IndexError: list index out of range
    ```

---

## Modificare una lista

### Aggiungere elementi

```python
spesa = ["latte", "pane"]

spesa.append("burro")      # aggiunge alla fine
print(spesa)   # ["latte", "pane", "burro"]

spesa.insert(1, "caffè")     # inserisce alla posizione 1
print(spesa)   # ["latte", "caffè", "pane", "burro"]
```

### Rimuovere elementi

```python
frutti = ["mela", "banana", "ciliegia", "banana"]

frutti.remove("banana")   # rimuove la prima occorrenza
print(frutti)   # ["mela", "ciliegia", "banana"]

del frutti[0]             # rimuove l'elemento all'indice 0
print(frutti)   # ["ciliegia", "banana"]

ultimo = frutti.pop()    # rimuove E restituisce l'ultimo elemento
print(ultimo)  # banana
print(frutti)   # ["ciliegia"]
```

### Modificare un elemento

```python
spesa = ["latte", "pane", "uova"]
spesa[1] = "baguette"   # sostituisce "pane" con "baguette"
print(spesa)   # ["latte", "baguette", "uova"]
```

---

## Informazioni su una lista

```python
voti = [14, 17, 11, 19, 13, 15]

print(len(voti))    # 6 — numero di elementi
print(min(voti))    # 11 — valore minimo
print(max(voti))    # 19 — valore massimo
print(sum(voti))    # 89 — somma di tutti gli elementi

media = sum(voti) / len(voti)
print(f"Media : {media:.1f}")   # Media : 14.8
```

### Verificare se un elemento è nella lista

```python
spesa = ["latte", "pane", "uova"]

if "latte" in spesa:
    print("Il latte è nella lista.")

if "burro" not in spesa:
    print("Abbiamo dimenticato il burro !")
```

---

## Ordinare una lista

```python
punteggi = [150, 230, 89, 312, 45]

# Ordinare in loco (modifica la lista)
punteggi.sort()
print(punteggi)   # [45, 89, 150, 230, 312]

# Ordinamento inverso
punteggi.sort(reverse=True)
print(punteggi)   # [312, 230, 150, 89, 45]

# Creare una versione ordinata senza modificare l'originale
nomi = ["Carlo", "Alice", "Bob"]
nomi_ordinati = sorted(nomi)
print(nomi)         # ["Carlo", "Alice", "Bob"] — invariato
print(nomi_ordinati)   # ["Alice", "Bob", "Carlo"]
```

---

## Slicing (affettamento)

Lo slicing permette di estrarre una porzione di una lista :

```python
frutti = ["mela", "banana", "ciliegia", "dattero", "fico"]
#           [0]      [1]       [2]         [3]       [4]

print(frutti[1:3])   # ["banana", "ciliegia"] — indice 1 incluso, 3 escluso
print(frutti[:2])    # ["mela", "banana"] — dall'inizio all'indice 2 (escluso)
print(frutti[3:])    # ["dattero", "fico"] — dall'indice 3 fino alla fine
print(frutti[::2])   # ["mela", "ciliegia", "fico"] — un elemento su due
```

---

## Scorrere una lista

```python
nomi = ["Alice", "Bob", "Carlo"]

# Scorrere gli elementi
for nome in nomi:
    print(f"Ciao, {nome} !")

# Scorrere con l'indice
for i, nome in enumerate(nomi):
    print(f"{i + 1}. {nome}")
# Visualizza :
# 1. Alice
# 2. Bob
# 3. Carlo
```

---

## Le liste in comprensione

Un modo elegante di creare liste :

```python
# Senza comprensione
quadrati = []
for i in range(1, 6):
    quadrati.append(i ** 2)

# Con comprensione (più pythonico)
quadrati = [i ** 2 for i in range(1, 6)]
print(quadrati)   # [1, 4, 9, 16, 25]

# Con un filtro
pari = [i for i in range(20) if i % 2 == 0]
print(pari)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

!!! note "Da ricordare"
    - Una lista è una collezione ordinata tra parentesi quadre `[]`
    - Gli indici iniziano da 0 ; `-1` accede all'ultimo elemento
    - `append()` aggiunge alla fine, `insert()` a una posizione precisa
    - `remove()` rimuove per valore, `del` e `pop()` per indice
    - `len()`, `min()`, `max()`, `sum()` per le statistiche
    - `sort()` ordina in loco, `sorted()` restituisce una nuova lista
    - Lo slicing `[start:stop]` estrae una porzione di lista
