# Cicli

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai usare i cicli `for` e `while` per ripetere azioni automaticamente, senza riscrivere lo stesso codice più volte.

## Perché i cicli ?

Immagina di voler visualizzare i numeri da 1 a 100. Senza ciclo, scriveresti 100 righe `print()`. Con un ciclo, lo scrivi una volta sola.

I cicli permettono di **ripetere un blocco di codice** un certo numero di volte, o finché una condizione è vera.

---

## Il ciclo `for`

Il ciclo `for` è ideale quando sai in anticipo quante volte vuoi ripetere.

### Scorrere una lista

```python
frutti = ["mela", "banana", "ciliegia"]

for frutto in frutti:
    print(frutto)

# Visualizza :
# mela
# banana
# ciliegia
```

A ogni giro del ciclo, la variabile `frutto` prende il valore dell'elemento successivo della lista.

### Ripetere N volte con `range()`

`range(n)` genera una sequenza di numeri da `0` a `n-1` :

```python
for i in range(5):
    print(i)

# Visualizza : 0, 1, 2, 3, 4
```

Per iniziare da 1 :

```python
for i in range(1, 6):
    print(i)

# Visualizza : 1, 2, 3, 4, 5
```

Per contare di 2 in 2 :

```python
for i in range(0, 11, 2):
    print(i)

# Visualizza : 0, 2, 4, 6, 8, 10
```

### Scorrere una stringa di caratteri

```python
parola = "Python"

for lettera in parola:
    print(lettera)

# Visualizza : P, y, t, h, o, n (una lettera per riga)
```

---

## Il ciclo `while`

Il ciclo `while` ripete finché una condizione è vera. È utile quando non sai in anticipo quanti giri ci vorranno.

```python
contatore = 0

while contatore < 5:
    print(f"Giro numero {contatore}")
    contatore += 1   # molto importante : incrementiamo il contatore !

# Visualizza : Giro numero 0, 1, 2, 3, 4
```

!!! warning "Il rischio del ciclo infinito"
    Se la condizione del `while` non diventa mai falsa, il programma gira all'infinito. È un **ciclo infinito** — un errore classico.

    ```python
    # ❌ Ciclo infinito — non provare questo !
    contatore = 0
    while contatore < 5:
        print("Aiuto !")
        # dimentichiamo di incrementare contatore → rimane sempre a 0

    # ✅ Versione corretta
    while contatore < 5:
        print("Giro ok")
        contatore += 1   # la condizione diventerà falsa quando contatore == 5
    ```

    Se ti ritrovi in un ciclo infinito, premi `Ctrl+C` nel terminale per interrompere il programma.

---

## `break` e `continue`

### `break` — uscire da un ciclo

```python
# Cercare un numero in una lista
numeri = [4, 7, 2, 9, 1, 5]

for numero in numeri:
    if numero == 9:
        print("Trovato !")
        break   # usciamo dal ciclo immediatamente
    print(f"Non ancora... ({numero})")

# Visualizza :
# Non ancora... (4)
# Non ancora... (7)
# Non ancora... (2)
# Trovato !
```

### `continue` — passare al giro successivo

```python
# Visualizzare solo i numeri pari
for i in range(1, 11):
    if i % 2 != 0:
        continue    # saltiamo i dispari
    print(i)

# Visualizza : 2, 4, 6, 8, 10
```

---

## Esempio concreto : calcolare la somma di una lista

```python
spese = [12.50, 8.00, 45.99, 3.20, 21.75]
totale = 0

for spesa in spese:
    totale += spesa

print(f"Totale delle spese : {totale:.2f} €")
# Visualizza : Totale delle spese : 91.44 €
```

## Esempio concreto : indovinare un numero

```python
numero_segreto = 42
tentativo = 0

# In un vero programma, chiederemmo l'input all'utente
# Qui simuliamo con una variabile
miei_tentativi = [10, 50, 42]

for tentativo_val in miei_tentativi:
    tentativo += 1
    if tentativo_val < numero_segreto:
        print(f"Tentativo {tentativo} : {tentativo_val} → troppo piccolo")
    elif tentativo_val > numero_segreto:
        print(f"Tentativo {tentativo} : {tentativo_val} → troppo grande")
    else:
        print(f"Tentativo {tentativo} : {tentativo_val} → Trovato in {tentativo} tentativi !")
        break
```

!!! note "Da ricordare"
    - `for x in collezione` scorre ogni elemento di una collezione
    - `range(n)` genera i numeri da 0 a n-1
    - `while condizione` ripete finché la condizione è vera
    - `break` esce immediatamente dal ciclo
    - `continue` salta al giro successivo
    - Assicurarsi sempre che un ciclo `while` possa terminare !
