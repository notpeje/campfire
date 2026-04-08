# Classi e oggetti

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai creare le tue classi in Python, istanziare oggetti e capire la differenza tra attributi e metodi.

## Perché la POO ?

Finora hai usato funzioni e variabili separate. Ma nella vita reale, i dati e le azioni correlate vanno insieme.

Un conto bancario è un **saldo** (dato) + azioni come **depositare** e **prelevare** (comportamenti). La POO permette di raggruppare tutto questo in un singolo oggetto coerente.

---

## Le classi — dei piani di costruzione

Una **classe** è un piano, uno stampo. Un **oggetto** (o istanza) è ciò che si crea a partire da questo piano.

```python
class Cane:
    """Rappresenta un cane."""

    def __init__(self, nome, razza, eta):
        # __init__ viene chiamato automaticamente alla creazione dell'oggetto
        self.nome = nome      # attributo di istanza
        self.razza = razza
        self.eta = eta

    def abbaiare(self):
        print(f"{self.nome} : Bau !")

    def presentarsi(self):
        print(f"Sono {self.nome}, un {self.razza} di {self.eta} anni.")
```

**Spiegazione :**
- `class Cane:` definisce la classe
- `__init__` è il **costruttore** — viene eseguito quando si crea un oggetto
- `self` rappresenta l'oggetto stesso — sempre il primo parametro dei metodi
- `self.nome = nome` crea un **attributo** sull'oggetto

---

## Creare oggetti (istanziazione)

```python
# Creiamo istanze della classe Cane
rex = Cane("Rex", "Pastore Tedesco", 3)
bella = Cane("Bella", "Labrador", 5)

# Accedere agli attributi
print(rex.nome)    # Rex
print(bella.eta)  # 5

# Chiamare metodi
rex.abbaiare()              # Rex : Bau !
bella.presentarsi()      # Sono Bella, un Labrador di 5 anni.
```

Ogni oggetto è **indipendente** — modificare `rex` non influisce su `bella`.

---

## Gli attributi

### Attributi di istanza vs attributi di classe

```python
class ContoBancario:

    tasso_interesse = 0.02   # attributo di classe — condiviso tra tutti i conti

    def __init__(self, titolare, saldo_iniziale=0):
        self.titolare = titolare     # attributo di istanza — proprio di ogni conto
        self.saldo = saldo_iniziale

    def depositare(self, importo):
        if importo > 0:
            self.saldo += importo
            print(f"Deposito di {importo:.2f} €. Nuovo saldo : {self.saldo:.2f} €")

    def prelevare(self, importo):
        if importo > self.saldo:
            print("Saldo insufficiente.")
        elif importo > 0:
            self.saldo -= importo
            print(f"Prelievo di {importo:.2f} €. Nuovo saldo : {self.saldo:.2f} €")

    def applicare_interessi(self):
        interessi = self.saldo * ContoBancario.tasso_interesse
        self.saldo += interessi
        print(f"Interessi applicati : +{interessi:.2f} €")

    def visualizzare_saldo(self):
        print(f"Saldo di {self.titolare} : {self.saldo:.2f} €")


# Utilizzo
conto_alice = ContoBancario("Alice", 1000)
conto_bob = ContoBancario("Bob", 500)

conto_alice.depositare(250)      # Deposito di 250.00 €. Nuovo saldo : 1250.00 €
conto_bob.prelevare(200)        # Prelievo di 200.00 €. Nuovo saldo : 300.00 €
conto_alice.applicare_interessi()
conto_alice.visualizzare_saldo()  # Saldo di Alice : 1275.00 €
conto_bob.visualizzare_saldo()    # Saldo di Bob : 300.00 €
```

---

## Il metodo `__str__`

Il metodo speciale `__str__` definisce cosa viene visualizzato quando si fa `print(oggetto)` :

```python
class Libro:
    def __init__(self, titolo, autore, anno):
        self.titolo = titolo
        self.autore = autore
        self.anno = anno

    def __str__(self):
        return f'"{self.titolo}" di {self.autore} ({self.anno})'


mio_libro = Libro("Il Nome della Rosa", "Umberto Eco", 1980)
print(mio_libro)   # "Il Nome della Rosa" di Umberto Eco (1980)
```

Senza `__str__`, `print(mio_libro)` visualizzerebbe qualcosa come `<__main__.Libro object at 0x...>`.

---

## Modificare gli attributi dopo la creazione

```python
class Persona:
    def __init__(self, nome, eta):
        self.nome = nome
        self.eta = eta

    def invecchiare(self):
        self.eta += 1
        print(f"{self.nome} ha ora {self.eta} anni.")


alice = Persona("Alice", 28)
alice.invecchiare()         # Alice ha ora 29 anni.
alice.eta = 30           # modifica diretta possibile
print(alice.eta)         # 30
```

!!! warning "Accesso diretto vs metodi"
    Modificare `alice.eta = 30` direttamente funziona, ma non è sempre auspicabile. Nella prossima lezione sull'incapsulamento, vedremo come controllare questo accesso.

---

## Esempio completo : una biblioteca di libri

```python
class Libro:
    def __init__(self, titolo, autore, anno, disponibile=True):
        self.titolo = titolo
        self.autore = autore
        self.anno = anno
        self.disponibile = disponibile

    def prestare(self):
        if self.disponibile:
            self.disponibile = False
            print(f'"{self.titolo}" è stato prestato.')
        else:
            print(f'"{self.titolo}" è già in prestito.')

    def restituire(self):
        self.disponibile = True
        print(f'"{self.titolo}" è stato restituito.')

    def __str__(self):
        stato = "disponibile" if self.disponibile else "in prestito"
        return f'"{self.titolo}" ({self.autore}, {self.anno}) — {stato}'


class Biblioteca:
    def __init__(self, nome):
        self.nome = nome
        self.libri = []

    def aggiungere(self, libro):
        self.libri.append(libro)
        print(f'"{libro.titolo}" aggiunto alla biblioteca.')

    def visualizzare_catalogo(self):
        print(f"\n=== Catalogo di {self.nome} ===")
        for libro in self.libri:
            print(f"  {libro}")


# Utilizzo
biblioteca = Biblioteca("La mia biblioteca")
biblioteca.aggiungere(Libro("Dune", "Frank Herbert", 1965))
biblioteca.aggiungere(Libro("1984", "George Orwell", 1949))
biblioteca.aggiungere(Libro("Fondazione", "Isaac Asimov", 1951))

biblioteca.visualizzare_catalogo()
biblioteca.libri[0].prestare()
biblioteca.visualizzare_catalogo()
```

!!! note "Da ricordare"
    - Una **classe** è un piano ; un **oggetto** è un'istanza di questo piano
    - `__init__` è il costruttore, chiamato alla creazione dell'oggetto
    - `self` rappresenta l'istanza stessa nei metodi
    - Gli **attributi** (`self.nome`) memorizzano i dati dell'oggetto
    - I **metodi** sono funzioni definite in una classe
    - `__str__` definisce la rappresentazione testuale dell'oggetto
