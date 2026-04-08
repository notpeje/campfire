# Ereditarietà

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai creare classi che ereditano da altre classi, riutilizzare e specializzare comportamenti, e capire la gerarchia di classi.

## Cos'è l'ereditarietà ?

L'ereditarietà permette di creare una nuova classe **basata su una classe esistente**. La nuova classe (classe figlia) eredita automaticamente tutti gli attributi e i metodi della classe genitore, e può completarli o modificarli.

È il principio dell'"è un" : un `Cane` **è un** `Animale`. Una `AutoElettrica` **è un'** `Auto`.

---

## Una classe genitore semplice

Iniziamo con una classe `Animale` che rappresenta caratteristiche comuni :

```python
class Animale:
    def __init__(self, nome, eta):
        self.nome = nome
        self.eta = eta

    def mangiare(self):
        print(f"{self.nome} mangia.")

    def dormire(self):
        print(f"{self.nome} dorme.")

    def __str__(self):
        return f"{self.nome} ({self.eta} anni)"
```

---

## Creare una classe figlia

```python
class Cane(Animale):   # Cane eredita da Animale
    def __init__(self, nome, eta, razza):
        super().__init__(nome, eta)   # chiama il __init__ del genitore
        self.razza = razza             # attributo specifico del Cane

    def abbaiare(self):
        print(f"{self.nome} : Bau !")

    def __str__(self):
        return f"{self.nome} — {self.razza} ({self.eta} anni)"


class Gatto(Animale):
    def __init__(self, nome, eta, colore):
        super().__init__(nome, eta)
        self.colore = colore

    def miagolare(self):
        print(f"{self.nome} : Miao !")

    def fare_le_fusa(self):
        print(f"{self.nome} fa le fusa...")
```

`super()` permette di chiamare il metodo della classe genitore. Qui, riutilizziamo il `__init__` di `Animale` per non duplicare il codice.

---

## Usare le classi figlie

```python
rex = Cane("Rex", 3, "Pastore Tedesco")
luna = Gatto("Luna", 5, "grigio")

# Metodi ereditati da Animale
rex.mangiare()    # Rex mangia.
luna.dormire()   # Luna dorme.

# Metodi specifici
rex.abbaiare()      # Rex : Bau !
luna.miagolare()    # Luna : Miao !
luna.fare_le_fusa()  # Luna fa le fusa...

# __str__ sovrascritto
print(rex)    # Rex — Pastore Tedesco (3 anni)
print(luna)   # Luna (5 anni) — usa __str__ di Animale perché non sovrascritto in Gatto
```

---

## Sovrascrivere un metodo (override)

Si può **ridefinire** un metodo ereditato per adattarne il comportamento :

```python
class Animale:
    def fare_rumore(self):
        print("...")   # comportamento generico

class Cane(Animale):
    def fare_rumore(self):
        print("Bau !")   # comportamento specifico

class Gatto(Animale):
    def fare_rumore(self):
        print("Miao !")

class Pesce(Animale):
    pass   # nessuna sovrascrittura → usa il comportamento di Animale

animali = [Cane(), Gatto(), Pesce()]
for animale in animali:
    animale.fare_rumore()

# Visualizza :
# Bau !
# Miao !
# ...
```

Questo è il **polimorfismo** : la stessa chiamata (`fare_rumore()`) produce risultati diversi secondo il tipo dell'oggetto. Python sceglie automaticamente il metodo giusto.

---

## Ereditarietà a catena

L'ereditarietà può concatenarsi su più livelli :

```python
class Veicolo:
    def __init__(self, marca, velocita_max):
        self.marca = marca
        self.velocita_max = velocita_max

    def descrivere(self):
        print(f"{self.marca} — velocità max : {self.velocita_max} km/h")


class Auto(Veicolo):
    def __init__(self, marca, velocita_max, num_porte):
        super().__init__(marca, velocita_max)
        self.num_porte = num_porte

    def clacsonare(self):
        print("Beep !")


class AutoElettrica(Auto):
    def __init__(self, marca, velocita_max, num_porte, autonomia):
        super().__init__(marca, velocita_max, num_porte)
        self.autonomia = autonomia   # km di autonomia

    def ricaricare(self):
        print(f"Ricarica della {self.marca} in corso...")

    def descrivere(self):
        super().descrivere()   # chiama il metodo del genitore
        print(f"  Autonomia : {self.autonomia} km — Auto elettrica")


tesla = AutoElettrica("Tesla Model 3", 225, 4, 500)
tesla.descrivere()    # eredita da Veicolo, sovrascritto qui
tesla.clacsonare()  # eredita da Auto
tesla.ricaricare()  # proprio di AutoElettrica
```

---

## Verificare l'ereditarietà

```python
rex = Cane("Rex", 3, "Pastore")

print(isinstance(rex, Cane))    # True
print(isinstance(rex, Animale))   # True — un Cane è anche un Animale
print(isinstance(rex, Gatto))     # False

print(issubclass(Cane, Animale))  # True — Cane eredita da Animale
print(issubclass(Animale, Cane))  # False — il contrario non è vero
```

---

## Esempio completo : sistema di pagamento

```python
class Pagamento:
    """Classe base per tutti i mezzi di pagamento."""

    def __init__(self, importo):
        self.importo = importo

    def validare(self):
        raise NotImplementedError("Le sottoclassi devono implementare validare()")

    def __str__(self):
        return f"Pagamento di {self.importo:.2f} €"


class PagamentoCartaBancaria(Pagamento):
    def __init__(self, importo, numero_carta):
        super().__init__(importo)
        self.numero_carta = numero_carta[-4:]  # teniamo solo le ultime 4 cifre

    def validare(self):
        print(f"Pagamento di {self.importo:.2f} € validato con carta (****{self.numero_carta})")


class PagamentoPaypal(Pagamento):
    def __init__(self, importo, email):
        super().__init__(importo)
        self.email = email

    def validare(self):
        print(f"Pagamento di {self.importo:.2f} € validato tramite PayPal ({self.email})")


# Elaborazione generica — funziona con tutti i tipi di pagamento
def elaborare_ordine(pagamento):
    print(f"Elaborazione dell'ordine...")
    pagamento.validare()
    print("Ordine confermato !")


elaborare_ordine(PagamentoCartaBancaria(59.99, "1234567890123456"))
elaborare_ordine(PagamentoPaypal(29.99, "alice@example.com"))
```

!!! note "Da ricordare"
    - `class Figlia(Genitore):` crea una classe che eredita da `Genitore`
    - `super().__init__(...)` chiama il costruttore del genitore
    - I metodi ereditati possono essere **sovrascritti** (ridefiniti)
    - `isinstance(obj, Classe)` verifica se un oggetto è un'istanza di una classe
    - Il polimorfismo : stessa chiamata → comportamento diverso secondo il tipo
    - Principio : una classe figlia "è un" della classe genitore
