# Tuple e Set

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai usare le tuple (sequenze immutabili) e i set (insiemi unici) — due strutture dati complementari alle liste e ai dizionari.

---

## Le Tuple

### Cos'è una tupla ?

Una **tupla** è una sequenza ordinata di elementi, come una lista, ma **immutabile** : una volta creata, non può essere modificata.

```python
coordinate = (48.8566, 2.3522)   # latitudine, longitudine di Parigi
colori_primari = ("rosso", "verde", "blu")
punto = (10, 20)
```

Le tuple si scrivono con **parentesi tonde** (o anche senza).

### Accedere agli elementi

Come per le liste, si usano gli indici :

```python
colori = ("rosso", "verde", "blu")

print(colori[0])   # rosso
print(colori[-1])  # blu
print(len(colori)) # 3
```

### Perché usare una tupla invece di una lista ?

L'**immutabilità** è un vantaggio in alcuni casi :

```python
# ❌ Tentativo di modifica di una tupla
punto = (10, 20)
punto[0] = 99   # TypeError: 'tuple' object does not support item assignment

# ✅ Si può leggere ma non modificare
x, y = punto   # spacchettamento (unpacking)
print(f"x = {x}, y = {y}")   # x = 10, y = 20
```

**Casi d'uso delle tuple :**

- Coordinate geografiche (non cambiano)
- Chiavi di dizionario (le liste non possono servire da chiavi, le tuple sì)
- Restituire più valori da una funzione
- Dati che non devono essere accidentalmente modificati

### Restituire più valori da una funzione

```python
def calcolare_statistiche(voti):
    return min(voti), max(voti), sum(voti) / len(voti)

minimo, massimo, media = calcolare_statistiche([14, 17, 11, 19, 13])
print(f"Min : {minimo}, Max : {massimo}, Media : {media:.1f}")
# Min : 11, Max : 19, Media : 14.8
```

### Tupla come chiave di dizionario

```python
# Le tuple possono servire da chiavi di dizionario
distanze = {
    ("Roma", "Milano"): 570,
    ("Roma", "Napoli"): 219,
    ("Milano", "Torino"): 140,
}

print(distanze[("Roma", "Milano")])   # 570
```

---

## I Set

### Cos'è un set ?

Un **set** (insieme) è una collezione **non ordinata** di elementi **unici**. È impossibile avere duplicati.

```python
frutti = {"mela", "banana", "ciliegia", "banana", "mela"}
print(frutti)   # {"mela", "banana", "ciliegia"} — i duplicati sono eliminati
```

!!! warning "Attenzione all'ordine"
    Un set non ha un ordine definito. Non puoi accedere ai suoi elementi tramite un indice. Se l'ordine conta, usa una lista.

### Creare un set

```python
# Con le parentesi graffe
tag = {"python", "dev", "programmazione"}

# Da una lista (elimina i duplicati automaticamente)
numeri = [1, 2, 2, 3, 3, 3, 4]
unici = set(numeri)
print(unici)   # {1, 2, 3, 4}

# Set vuoto (attenzione : {} crea un dizionario vuoto, non un set !)
set_vuoto = set()
```

### Operazioni sui set

```python
a = {"python", "java", "javascript"}
b = {"javascript", "rust", "go", "python"}

# Unione — tutti gli elementi dei due set
print(a | b)   # {"python", "java", "javascript", "rust", "go"}

# Intersezione — elementi presenti in entrambi
print(a & b)   # {"python", "javascript"}

# Differenza — elementi di a assenti in b
print(a - b)   # {"java"}

# Differenza simmetrica — elementi presenti in uno O nell'altro, ma non in entrambi
print(a ^ b)   # {"java", "rust", "go"}
```

### Aggiungere e rimuovere elementi

```python
linguaggi = {"python", "java"}

linguaggi.add("rust")          # aggiungere un elemento
linguaggi.discard("java")      # rimuovere (senza errore se assente)
linguaggi.remove("python")     # rimuovere (errore se assente)

print(linguaggi)   # {"rust"}
```

### Verificare l'appartenenza

```python
autorizzati = {"Alice", "Bob", "Carlo"}

utente = "Alice"
if utente in autorizzati:
    print(f"{utente} ha accesso.")
else:
    print("Accesso negato.")
```

La verifica `in` è molto più rapida in un set che in una lista — molto utile per le grandi collezioni.

---

## Quando usare cosa ?

| Struttura | Ordinata | Modificabile | Duplicati | Caso d'uso |
|---|---|---|---|---|
| `list` | Sì | Sì | Sì | Sequenza generale |
| `tuple` | Sì | No | Sì | Dati fissi, ritorno multiplo |
| `set` | No | Sì | No | Unicità, operazioni insiemistiche |
| `dict` | Sì* | Sì | Chiavi no | Associazioni chiave/valore |

*I dizionari preservano l'ordine di inserimento da Python 3.7.

---

## Esempio concreto : trovare i tag comuni

```python
# Due articoli di blog con i loro tag
articolo1_tag = {"python", "programmazione", "principiante", "tutorial"}
articolo2_tag = {"python", "data-science", "pandas", "principiante"}

# Tag in comune
comuni = articolo1_tag & articolo2_tag
print(f"Tag comuni : {comuni}")   # {"python", "principiante"}

# Tutti i tag unici
tutti = articolo1_tag | articolo2_tag
print(f"Tutti i tag : {tutti}")

# Tag esclusivi all'articolo 1
esclusivi = articolo1_tag - articolo2_tag
print(f"Tag esclusivi all'articolo 1 : {esclusivi}")   # {"programmazione", "tutorial"}
```

!!! note "Da ricordare"
    - **Tupla** : sequenza ordinata e immutabile, tra `()`
    - **Set** : collezione non ordinata senza duplicati, tra `{}`
    - La tupla è utile per i dati fissi e il ritorno multiplo di funzioni
    - Il set è utile per l'unicità e le operazioni insiemistiche (`|`, `&`, `-`)
    - `set()` su una lista elimina i duplicati automaticamente
