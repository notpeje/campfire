# Leggere e scrivere file

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai aprire un file di testo, leggerne il contenuto, scriverci dati e gestire gli errori comuni legati ai file.

## Perché i file ?

Finora, i tuoi programmi perdono tutti i loro dati quando si fermano. I file permettono di **persistere dati** : salvarli sul disco per ritrovarli al prossimo avvio.

---

## Aprire un file

In Python, si apre un file con la funzione `open()` e il gestore di contesto `with` :

```python
with open("diario.txt", "r") as file:
    contenuto = file.read()
    print(contenuto)
```

Il `with` assicura che il file sia **automaticamente chiuso** alla fine del blocco, anche se si verifica un errore. È il metodo raccomandato.

### Le modalità di apertura

| Modalità | Significato |
|---|---|
| `"r"` | Sola lettura (il file deve esistere) |
| `"w"` | Scrittura (crea il file, cancella se esiste) |
| `"a"` | Aggiunta alla fine (crea il file se non esiste) |
| `"x"` | Creazione esclusiva (errore se il file esiste) |
| `"r+"` | Lettura e scrittura |

---

## Leggere un file

### Leggere tutto in una volta

```python
with open("poesia.txt", "r", encoding="utf-8") as f:
    testo = f.read()   # tutto il contenuto in una singola stringa
    print(testo)
```

### Leggere riga per riga

```python
with open("lista_spesa.txt", "r", encoding="utf-8") as f:
    for riga in f:
        # .strip() rimuove gli spazi/ritorni a capo all'inizio e alla fine
        articolo = riga.strip()
        print(f"- {articolo}")
```

### Leggere tutte le righe in una lista

```python
with open("nomi.txt", "r", encoding="utf-8") as f:
    righe = f.readlines()   # lista di stringhe, una per riga

for i, riga in enumerate(righe, 1):
    print(f"Riga {i} : {riga.strip()}")
```

!!! tip "Specificare sempre la codifica"
    Aggiungi sempre `encoding="utf-8"` a `open()`. Senza di esso, il comportamento dipende dal sistema (Windows usa spesso un'altra codifica), il che può causare errori con le lettere accentate e i caratteri speciali.

---

## Scrivere in un file

### Creare o sovrascrivere un file

```python
voti = [
    ("Alice", 17),
    ("Bob", 14),
    ("Carlo", 19),
]

with open("risultati.txt", "w", encoding="utf-8") as f:
    f.write("=== Risultati ===\n")
    for nome, voto in voti:
        f.write(f"{nome} : {voto}/20\n")

print("File creato !")
```

!!! warning "La modalità 'w' cancella tutto"
    La modalità `"w"` **cancella il contenuto esistente** prima di scrivere. Se vuoi aggiungere dati senza cancellare, usa `"a"`.

### Aggiungere alla fine di un file

```python
import datetime

# Aggiungere una voce al diario senza cancellare le precedenti
with open("diario.txt", "a", encoding="utf-8") as f:
    oggi = datetime.date.today()
    f.write(f"\n[{oggi}] Nuova voce nel diario.\n")
```

---

## Gestire gli errori

Cosa succede se il file non esiste ?

```python
# ❌ Senza gestione degli errori
with open("inesistente.txt", "r") as f:   # FileNotFoundError !
    contenuto = f.read()
```

```python
# ✅ Con gestione degli errori
try:
    with open("config.txt", "r", encoding="utf-8") as f:
        contenuto = f.read()
        print(contenuto)
except FileNotFoundError:
    print("Il file config.txt non esiste.")
    print("Utilizzo dei parametri predefiniti.")
except PermissionError:
    print("Impossibile leggere il file : accesso negato.")
```

---

## Lavorare con i percorsi

```python
import os

# Verificare se un file esiste prima di aprirlo
if os.path.exists("dati.txt"):
    with open("dati.txt", "r") as f:
        print(f.read())
else:
    print("Il file non esiste ancora.")

# Ottenere la directory corrente
print(os.getcwd())

# Costruire percorsi compatibili multipiattaforma
percorso = os.path.join("cartella", "sotto-cartella", "file.txt")
# Su Linux/Mac : "cartella/sotto-cartella/file.txt"
# Su Windows   : "cartella\sotto-cartella\file.txt"
```

---

## Esempio completo : una rubrica

```python
import os

FILE = "contatti.txt"

def salvare_contatti(contatti):
    """Salva la lista contatti in un file."""
    with open(FILE, "w", encoding="utf-8") as f:
        for nome, telefono in contatti.items():
            f.write(f"{nome}:{telefono}\n")

def caricare_contatti():
    """Carica i contatti dal file. Restituisce un dict vuoto se assente."""
    contatti = {}
    if not os.path.exists(FILE):
        return contatti
    with open(FILE, "r", encoding="utf-8") as f:
        for riga in f:
            riga = riga.strip()
            if ":" in riga:
                nome, telefono = riga.split(":", 1)
                contatti[nome] = telefono
    return contatti

# Utilizzo
contatti = caricare_contatti()
contatti["Alice"] = "333 123 456 78"
contatti["Bob"] = "347 987 654 32"
salvare_contatti(contatti)

# Ricaricare e visualizzare
contatti = caricare_contatti()
for nome, tel in contatti.items():
    print(f"{nome} → {tel}")
```

!!! note "Da ricordare"
    - Apri i file con `with open(percorso, modalita, encoding="utf-8")`
    - Modalità : `"r"` (lettura), `"w"` (scrittura), `"a"` (aggiunta)
    - `read()` legge tutto, `readlines()` restituisce una lista di righe
    - `write()` scrive una stringa ; ricorda di aggiungere `\n` per i ritorni a capo
    - Gestisci gli errori con `try/except FileNotFoundError`
    - Usa `os.path.exists()` per verificare prima di aprire
