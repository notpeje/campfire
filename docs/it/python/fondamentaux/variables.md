# Variabili e tipi di dati

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai creare delle variabili, comprendere i diversi tipi di dati in Python ed effettuare operazioni di base.

## Cos'è una variabile ?

Una variabile è una **scatola con un'etichetta**. Ci metti dentro un valore, le dai un nome, e puoi ritrovarla in seguito.

```python
# Creiamo una variabile "nome" che contiene il valore "Alice"
nome = "Alice"

# Possiamo usarla ovunque in seguito
print(nome)       # Visualizza : Alice
print("Ciao, " + nome + " !")  # Visualizza : Ciao, Alice !
```

Il segno `=` non significa "è uguale a" in senso matematico — significa **"assegna il valore a destra alla variabile a sinistra"**.

---

## I tipi di dati principali

Python riconosce automaticamente il tipo di un valore. Non è necessario specificarlo.

### I numeri interi (`int`)

```python
eta = 28
anno_nascita = 1996
numero_di_gatti = 3

print(eta + 10)    # 38
print(anno_nascita + eta)  # 2024
```

### I numeri decimali (`float`)

```python
prezzo = 4.99
temperatura = -3.5
pi = 3.14159

print(prezzo * 2)    # 9.98
```

### Le stringhe di caratteri (`str`)

Una stringa è del testo. È sempre racchiusa da virgolette singole `'...'` o doppie `"..."`.

```python
citta = "Roma"
messaggio = 'Benvenuti a bordo !'
frase_lunga = "Python è un linguaggio di programmazione molto versatile."

print(len(citta))    # 4 — lunghezza della stringa
print(citta.upper()) # ROMA — tutto in maiuscolo
print(citta.lower()) # roma — tutto in minuscolo
```

### I booleani (`bool`)

Un booleano può valere solo due cose : `True` (vero) o `False` (falso).

```python
è_maggiorenne = True
ha_un_cane = False

print(è_maggiorenne)   # True
```

---

## Operazioni comuni

### Sui numeri

```python
a = 10
b = 3

print(a + b)   # 13 — addizione
print(a - b)   # 7  — sottrazione
print(a * b)   # 30 — moltiplicazione
print(a / b)   # 3.333... — divisione (sempre un float)
print(a // b)  # 3  — divisione intera (senza virgola)
print(a % b)   # 1  — modulo (resto della divisione)
print(a ** b)  # 1000 — potenza (10³)
```

### Sulle stringhe

```python
nome = "Alice"
cognome = "Rossi"

# Concatenazione (unire due stringhe)
nome_completo = nome + " " + cognome
print(nome_completo)   # Alice Rossi

# Ripetizione
print("ah" * 3)      # ahahah

# f-string — il modo moderno di inserire variabili nel testo
eta = 28
messaggio = f"Ciao, mi chiamo {nome} e ho {eta} anni."
print(messaggio)       # Ciao, mi chiamo Alice e ho 28 anni.
```

!!! tip "Le f-string sono i tuoi amici"
    Le **f-string** (stringhe con prefisso `f`) sono il metodo raccomandato per costruire testo con variabili. Metti semplicemente le tue variabili tra `{}` nella stringa.

---

## Conoscere il tipo di una variabile

```python
eta = 28
prezzo = 4.99
citta = "Milano"
attivo = True

print(type(eta))    # <class 'int'>
print(type(prezzo))   # <class 'float'>
print(type(citta))  # <class 'str'>
print(type(attivo))  # <class 'bool'>
```

---

## Modificare una variabile

Una variabile può cambiare valore nel corso del programma :

```python
punteggio = 0
print(punteggio)   # 0

punteggio = punteggio + 10   # aggiungiamo 10 al punteggio attuale
print(punteggio)   # 10

punteggio += 5     # abbreviazione per punteggio = punteggio + 5
print(punteggio)   # 15
```

!!! warning "Nomi delle variabili"
    I nomi delle variabili hanno delle regole :
    - Inizia con una lettera o `_` (non una cifra)
    - Contiene solo lettere, cifre e `_`
    - Nessun carattere speciale (no accenti, no spazi)
    - Nessuna parola chiave riservata Python (`for`, `if`, `class`...)

    ```python
    eta_utente = 25    # ✅ valido
    2esimo_tentativo = "no"      # ❌ inizia con una cifra
    mio nome = "Alice"    # ❌ contiene uno spazio
    ```

    Per convenzione, si usa lo `snake_case` in Python : parole in minuscolo separate da underscore.

!!! note "Da ricordare"
    - Una variabile memorizza un valore e porta un nome
    - I 4 tipi di base : `int`, `float`, `str`, `bool`
    - Le f-string permettono di inserire variabili nel testo : `f"Ciao {nome}"`
    - `type()` permette di conoscere il tipo di un valore
    - Convenzione di denominazione : `snake_case`
