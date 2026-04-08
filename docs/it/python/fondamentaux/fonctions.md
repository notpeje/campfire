# Funzioni

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai creare le tue funzioni per organizzare il codice, evitare le ripetizioni e rendere il tuo programma più leggibile e manutenibile.

## Perché le funzioni ?

Immagina un programma che calcola più volte la superficie di un rettangolo. Senza funzione, riscrivi la stessa formula ogni volta. Se fai un errore, devi correggerlo ovunque.

Con una funzione, scrivi la logica **una volta sola** e la chiami quante volte vuoi.

---

## Definire una funzione

```python
def dire_ciao():
    print("Ciao !")
    print("Come stai ?")
```

- `def` significa "definire una funzione"
- `dire_ciao` è il nome della funzione (stesse regole delle variabili)
- `()` contiene i parametri (qui, nessuno)
- `:` e l'indentazione delimitano il corpo della funzione

**Definire una funzione non la esegue.** Per eseguirla, la si **chiama** :

```python
dire_ciao()   # Visualizza : Ciao ! \n Come stai ?
dire_ciao()   # Possiamo chiamarla quante volte vogliamo
```

---

## I parametri

I parametri permettono di passare informazioni alla funzione :

```python
def salutare(nome):
    print(f"Ciao, {nome} !")

salutare("Alice")   # Visualizza : Ciao, Alice !
salutare("Bob")     # Visualizza : Ciao, Bob !
```

### Più parametri

```python
def calcolare_superficie(lunghezza, larghezza):
    superficie = lunghezza * larghezza
    print(f"Superficie : {superficie} m²")

calcolare_superficie(5, 3)    # Superficie : 15 m²
calcolare_superficie(10, 2.5) # Superficie : 25.0 m²
```

### Parametri con valore di default

```python
def salutare(nome, lingua="it"):
    if lingua == "it":
        print(f"Ciao, {nome} !")
    elif lingua == "en":
        print(f"Hello, {nome}!")
    elif lingua == "es":
        print(f"¡Hola, {nome}!")

salutare("Alice")          # Ciao, Alice ! (valore di default : "it")
salutare("Bob", "en")      # Hello, Bob!
salutare("Carlos", "es")   # ¡Hola, Carlos!
```

---

## Il valore di ritorno (`return`)

Una funzione può **restituire** un risultato, che possiamo poi utilizzare :

```python
def calcolare_superficie(lunghezza, larghezza):
    superficie = lunghezza * larghezza
    return superficie   # restituisce il valore invece di visualizzarlo

# Recuperiamo il risultato in una variabile
mia_superficie = calcolare_superficie(5, 3)
print(f"La superficie è {mia_superficie} m²")

# Oppure lo usiamo direttamente in un'espressione
if calcolare_superficie(4, 4) > 20:
    print("Stanza grande !")
```

!!! tip "print() vs return"
    `print()` visualizza qualcosa sullo schermo per l'utente.
    `return` restituisce un valore al codice che ha chiamato la funzione.

    In generale, preferisci `return` — il tuo codice sarà più riutilizzabile.

    ```python
    # ❌ Meno riutilizzabile — visualizza ma non restituisce nulla
    def raddoppiare(n):
        print(n * 2)

    # ✅ Più riutilizzabile — possiamo usare il risultato
    def raddoppiare(n):
        return n * 2

    risultato = raddoppiare(5)
    print(risultato)           # 10
    print(raddoppiare(3) + 1)  # 7
    ```

---

## L'ambito delle variabili

Le variabili create **all'interno** di una funzione esistono solo in quella funzione :

```python
def calcolare():
    risultato = 42   # variabile locale
    return risultato

# print(risultato)   # ❌ NameError — "risultato" non esiste qui
valore = calcolare()
print(valore)       # ✅ 42
```

---

## Esempio completo

```python
def calcolare_prezzo_iva(prezzo_netto, aliquota_iva=22):
    """Calcola il prezzo con IVA a partire dal prezzo netto e dall'aliquota IVA."""
    coefficiente = 1 + aliquota_iva / 100
    return round(prezzo_netto * coefficiente, 2)

def visualizzare_fattura(articoli):
    """Visualizza una fattura semplice con il totale IVA inclusa."""
    print("=== FATTURA ===")
    totale = 0
    for nome, prezzo_netto in articoli:
        prezzo_iva = calcolare_prezzo_iva(prezzo_netto)
        print(f"  {nome} : {prezzo_netto:.2f} € netto → {prezzo_iva:.2f} € IVA incl.")
        totale += prezzo_iva
    print(f"  TOTALE : {totale:.2f} € IVA incl.")
    print("===============")

# Lista di articoli (nome, prezzo netto)
miei_acquisti = [
    ("Libro Python", 25.00),
    ("Tastiera", 79.99),
    ("Mouse", 34.50),
]

visualizzare_fattura(miei_acquisti)
```

Le **docstring** (i testi tra `"""`) servono a documentare le funzioni. È una buona pratica.

---

!!! note "Da ricordare"
    - `def nome():` definisce una funzione
    - I parametri permettono di passare dati alla funzione
    - I parametri con valore di default sono opzionali al momento della chiamata
    - `return` restituisce un risultato
    - Le variabili locali esistono solo nella funzione in cui sono create
    - Preferisci `return` a `print()` per funzioni riutilizzabili
