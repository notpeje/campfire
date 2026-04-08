# Dizionari

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai creare e usare i dizionari Python per associare dati per chiave/valore, come una rubrica o una scheda prodotto.

## Cos'è un dizionario ?

Un dizionario è una collezione di coppie **chiave → valore**. A differenza di una lista dove si accede agli elementi per posizione (indice 0, 1, 2...), in un dizionario si accede agli elementi tramite la loro **chiave**.

Esempio concreto : una scheda contatto.

```python
contatto = {
    "cognome": "Rossi",
    "nome": "Alice",
    "eta": 28,
    "citta": "Milano"
}
```

Ogni chiave è unica e punta a un valore.

---

## Accedere ai valori

```python
contatto = {"cognome": "Rossi", "nome": "Alice", "eta": 28}

print(contatto["cognome"])     # Rossi
print(contatto["eta"])     # 28
```

!!! warning "KeyError"
    Se accedi a una chiave che non esiste, Python genera un errore :

    ```python
    print(contatto["telefono"])   # ❌ KeyError: 'telefono'
    ```

    Usa `.get()` per evitarlo :

    ```python
    print(contatto.get("telefono"))            # None (nessun errore)
    print(contatto.get("telefono", "sconosciuto")) # sconosciuto (valore di default)
    ```

---

## Aggiungere e modificare voci

```python
persona = {"cognome": "Bianchi", "nome": "Bob"}

# Aggiungere una nuova chiave
persona["eta"] = 35
persona["citta"] = "Torino"

# Modificare un valore esistente
persona["citta"] = "Napoli"

print(persona)
# {"cognome": "Bianchi", "nome": "Bob", "eta": 35, "citta": "Napoli"}
```

---

## Rimuovere voci

```python
prodotto = {"nome": "Caffè", "prezzo": 4.99, "stock": 50, "promozione": False}

# Rimuovere una chiave
del prodotto["promozione"]

# Rimuovere e recuperare il valore
stock_rimasto = prodotto.pop("stock")
print(f"Stock rimosso : {stock_rimasto}")  # Stock rimosso : 50
print(prodotto)   # {"nome": "Caffè", "prezzo": 4.99}
```

---

## Verificare se una chiave esiste

```python
utente = {"nome": "Alice", "email": "alice@example.com"}

if "email" in utente:
    print(f"Email : {utente['email']}")

if "telefono" not in utente:
    print("Nessun telefono registrato.")
```

---

## Scorrere un dizionario

```python
voti = {"Alice": 17, "Bob": 14, "Carlo": 19}

# Scorrere le chiavi
for nome in voti:
    print(nome)

# Scorrere i valori
for voto in voti.values():
    print(voto)

# Scorrere le coppie chiave/valore (il più comune)
for nome, voto in voti.items():
    print(f"{nome} : {voto}/20")

# Visualizza :
# Alice : 17/20
# Bob : 14/20
# Carlo : 19/20
```

---

## Dizionari annidati

Un dizionario può contenere altri dizionari — pratico per rappresentare strutture complesse :

```python
studenti = {
    "alice": {
        "eta": 22,
        "voti": [15, 17, 14, 18],
        "citta": "Roma"
    },
    "bob": {
        "eta": 24,
        "voti": [12, 11, 16, 13],
        "citta": "Milano"
    }
}

# Accedere a un valore annidato
print(studenti["alice"]["citta"])          # Roma
print(studenti["bob"]["voti"][2])         # 16

# Calcolare la media di ogni studente
for nome, info in studenti.items():
    voti = info["voti"]
    media = sum(voti) / len(voti)
    print(f"{nome.capitalize()} : {media:.1f}/20")
```

---

## Metodi utili

```python
config = {"host": "localhost", "porta": 5432, "nome_db": "campfire"}

# Lista delle chiavi
print(list(config.keys()))    # ["host", "porta", "nome_db"]

# Lista dei valori
print(list(config.values()))  # ["localhost", 5432, "campfire"]

# Numero di voci
print(len(config))   # 3

# Unire due dizionari (Python 3.9+)
defaults = {"porta": 5432, "timeout": 30}
custom = {"host": "prod-server", "porta": 3306}
merged = defaults | custom   # custom sovrascrive i duplicati
print(merged)   # {"porta": 3306, "timeout": 30, "host": "prod-server"}
```

---

## Esempio completo : un piccolo inventario

```python
inventario = {
    "mele": {"quantita": 50, "prezzo_unitario": 0.30},
    "banane": {"quantita": 30, "prezzo_unitario": 0.20},
    "ciliegie": {"quantita": 200, "prezzo_unitario": 0.05},
}

print("=== Inventario ===")
valore_totale = 0

for prodotto, dettagli in inventario.items():
    valore = dettagli["quantita"] * dettagli["prezzo_unitario"]
    valore_totale += valore
    print(f"  {prodotto.capitalize()} : {dettagli['quantita']} unità → {valore:.2f} €")

print(f"Valore totale dello stock : {valore_totale:.2f} €")
```

!!! note "Da ricordare"
    - Un dizionario associa **chiavi** a **valori** : `{chiave: valore}`
    - Si accede ai valori tramite la loro chiave : `d["chiave"]`
    - `.get("chiave")` evita i KeyError se la chiave è assente
    - `del d["chiave"]` o `.pop("chiave")` per rimuovere
    - `.items()` per scorrere le coppie chiave/valore
    - I dizionari possono essere annidati
