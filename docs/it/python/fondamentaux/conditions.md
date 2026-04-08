# Condizioni

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai scrivere programmi che prendono decisioni in base a condizioni : fare una cosa se una condizione è vera, un'altra altrimenti.

## Perché le condizioni ?

Un programma che fa sempre la stessa cosa è limitato. Le condizioni permettono di adattare il comportamento alla situazione.

Esempio : un'app che visualizza "Buonanotte !" dopo le 22 e "Buongiorno !" prima. Senza condizioni, impossibile.

---

## La struttura `if`

```python
eta = 20

if eta >= 18:
    print("Sei maggiorenne.")
```

**Come si legge :** "Se `eta` è maggiore o uguale a 18, allora visualizza 'Sei maggiorenne.'"

Due cose importanti da notare :
1. La condizione termina con `:` (due punti)
2. Il codice da eseguire è **indentato** — spostato di 4 spazi a destra

!!! warning "L'indentazione è obbligatoria in Python"
    Python usa l'indentazione (gli spazi all'inizio della riga) per delimitare i blocchi di codice. Se dimentichi gli spazi, Python genererà un errore.

    ```python
    if eta >= 18:
    print("Errore !")      # ❌ IndentationError
    
    if eta >= 18:
        print("Corretto.")  # ✅
    ```

---

## `if` / `else`

E se la condizione è falsa ? È qui che interviene `else` :

```python
eta = 15

if eta >= 18:
    print("Sei maggiorenne.")
else:
    print("Sei minorenne.")
```

`else` viene eseguito quando la condizione dell'`if` è falsa. Non ha una propria condizione — è il "altrimenti" del programma.

---

## `if` / `elif` / `else`

Per testare più condizioni in cascata, si usa `elif` (contrazione di "else if") :

```python
voto = 14

if voto >= 16:
    print("Ottimo !")
elif voto >= 12:
    print("Buono.")
elif voto >= 10:
    print("Sufficiente.")
else:
    print("Insufficiente.")
```

Python testa le condizioni dall'alto in basso e si ferma alla prima che è vera.

---

## Gli operatori di confronto

| Operatore | Significato | Esempio |
|---|---|---|
| `==` | Uguale a | `eta == 18` |
| `!=` | Diverso da | `citta != "Roma"` |
| `>` | Strettamente maggiore | `punteggio > 100` |
| `<` | Strettamente minore | `temperatura < 0` |
| `>=` | Maggiore o uguale | `eta >= 18` |
| `<=` | Minore o uguale | `prezzo <= 50` |

!!! warning "= vs =="
    `=` serve ad **assegnare** un valore a una variabile.
    `==` serve a **confrontare** due valori.

    ```python
    eta = 18       # assegna 18 alla variabile eta
    eta == 18      # confronta eta con 18 → True
    ```

    Confonderli è un errore molto comune tra i principianti !

---

## Gli operatori logici

Si possono combinare più condizioni con `and`, `or`, e `not` :

```python
eta = 25
ha_un_biglietto = True

# AND — entrambe le condizioni devono essere vere
if eta >= 18 and ha_un_biglietto:
    print("Ingresso autorizzato.")

# OR — almeno una condizione deve essere vera
ora = 8
if ora < 7 or ora > 22:
    print("Il negozio è chiuso.")

# NOT — inverte la condizione
è_chiuso = False
if not è_chiuso:
    print("Il negozio è aperto.")
```

---

## Esempio completo

```python
# Simulare un distributore di bevande
saldo = 2.50
prezzo_caffe = 1.20
prezzo_acqua = 0.50

bevanda = "caffè"  # quello che l'utente sceglie

if bevanda == "caffè":
    if saldo >= prezzo_caffe:
        resto = saldo - prezzo_caffe
        print(f"Ecco il tuo caffè. Resto : {resto:.2f} €")
    else:
        print(f"Saldo insufficiente. Mancano {prezzo_caffe - saldo:.2f} €")
elif bevanda == "acqua":
    if saldo >= prezzo_acqua:
        resto = saldo - prezzo_acqua
        print(f"Ecco la tua acqua. Resto : {resto:.2f} €")
    else:
        print(f"Saldo insufficiente.")
else:
    print("Bevanda non disponibile.")
```

!!! note "Da ricordare"
    - `if` testa una condizione ; il blocco indentato viene eseguito se è vera
    - `else` gestisce il caso contrario
    - `elif` permette di testare più condizioni in cascata
    - Operatori di confronto : `==`, `!=`, `>`, `<`, `>=`, `<=`
    - Operatori logici : `and`, `or`, `not`
    - L'indentazione (4 spazi) è **obbligatoria** per delimitare i blocchi
