# Incapsulamento

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai proteggere i dati interni di un oggetto, controllarne l'accesso tramite proprietà e capire le convenzioni di visibilità in Python.

## Cos'è l'incapsulamento ?

L'**incapsulamento** consiste nel **nascondere i dettagli interni** di un oggetto ed esporre solo ciò che è necessario. È come una macchina del caffè : premi un pulsante (interfaccia pubblica) senza preoccuparti dei meccanismi interni (dettagli nascosti).

Senza incapsulamento, qualsiasi parte del codice può modificare direttamente i dati di un oggetto, il che può portare a stati incoerenti.

---

## Il problema senza incapsulamento

```python
class ContoBancario:
    def __init__(self, titolare, saldo):
        self.titolare = titolare
        self.saldo = saldo

conto = ContoBancario("Alice", 1000)

# Nulla impedisce di fare questo :
conto.saldo = -99999   # ❌ Un saldo negativo senza prelievo... incoerente !
print(conto.saldo)     # -99999
```

---

## Le convenzioni di visibilità in Python

Python non blocca davvero l'accesso agli attributi (a differenza di Java o C++), ma usa **convenzioni di denominazione** per segnalare la visibilità desiderata.

### Attributo pubblico

```python
self.nome = "Alice"   # accessibile ovunque, senza restrizioni
```

### Attributo "protetto" — un underscore `_`

```python
self._saldo = 1000   # convenzione : "uso interno, non modificare direttamente"
```

Un solo underscore è una **convenzione** — Python non impedisce l'accesso, ma è un segnale per gli sviluppatori.

### Attributo "privato" — due underscore `__`

```python
self.__saldo = 1000   # Python applica il name mangling
```

Con due underscore, Python rinomina l'attributo internamente (`_ContoBancario__saldo`), rendendo l'accesso diretto difficile (ma non impossibile).

---

## Le proprietà con `@property`

Il modo pythonico di controllare l'accesso agli attributi : le **proprietà**. Permettono di accedere a un attributo come se fosse pubblico, eseguendo però del codice in background.

```python
class ContoBancario:
    def __init__(self, titolare, saldo_iniziale=0):
        self.titolare = titolare
        self._saldo = saldo_iniziale   # attributo "protetto"

    @property
    def saldo(self):
        """Getter — restituisce il saldo."""
        return self._saldo

    @saldo.setter
    def saldo(self, nuovo_saldo):
        """Setter — valida prima di modificare."""
        if nuovo_saldo < 0:
            raise ValueError("Il saldo non può essere negativo.")
        self._saldo = nuovo_saldo

    def depositare(self, importo):
        if importo <= 0:
            raise ValueError("L'importo deve essere positivo.")
        self._saldo += importo
        print(f"Deposito di {importo:.2f} €. Nuovo saldo : {self._saldo:.2f} €")

    def prelevare(self, importo):
        if importo <= 0:
            raise ValueError("L'importo deve essere positivo.")
        if importo > self._saldo:
            raise ValueError("Saldo insufficiente.")
        self._saldo -= importo
        print(f"Prelievo di {importo:.2f} €. Nuovo saldo : {self._saldo:.2f} €")

    def __str__(self):
        return f"Conto di {self.titolare} — saldo : {self._saldo:.2f} €"


# Utilizzo
conto = ContoBancario("Alice", 1000)

# Accesso come un attributo normale (passa per il getter)
print(conto.saldo)   # 1000

# Modifica controllata (passa per il setter)
conto.saldo = 500    # ✅ valido
print(conto.saldo)   # 500

try:
    conto.saldo = -100   # ❌ ValueError
except ValueError as e:
    print(f"Errore : {e}")

conto.depositare(250)
conto.prelevare(100)
```

---

## Proprietà in sola lettura

```python
class Cerchio:
    def __init__(self, raggio):
        self._raggio = raggio

    @property
    def raggio(self):
        return self._raggio

    @raggio.setter
    def raggio(self, valore):
        if valore <= 0:
            raise ValueError("Il raggio deve essere positivo.")
        self._raggio = valore

    @property
    def area(self):
        """Proprietà calcolata — nessun setter."""
        import math
        return round(math.pi * self._raggio ** 2, 2)

    @property
    def perimetro(self):
        import math
        return round(2 * math.pi * self._raggio, 2)


c = Cerchio(5)
print(c.raggio)      # 5
print(c.area)       # 78.54
print(c.perimetro)  # 31.42

c.raggio = 10
print(c.area)       # 314.16 — ricalcolata automaticamente

# c.area = 100    # ❌ AttributeError — nessun setter per area
```

`area` e `perimetro` sono proprietà **in sola lettura** — non hanno un setter.

---

## Metodi privati

Si possono anche "privatizzare" i metodi :

```python
class GestionePassword:
    def __init__(self, password):
        self._hash = self.__hashare(password)   # metodo privato

    def __hashare(self, mdp):
        """Metodo interno — non dovrebbe essere chiamato dall'esterno."""
        # Simulazione semplificata di un hash
        return sum(ord(c) for c in mdp)

    def verificare(self, tentativo):
        return self.__hashare(tentativo) == self._hash


gestore = GestionePassword("mia_super_password")
print(gestore.verificare("password_sbagliata"))      # False
print(gestore.verificare("mia_super_password"))    # True
# gestore.__hashare("test")   # ❌ AttributeError
```

---

## Riepilogo delle convenzioni

```python
class Esempio:
    def __init__(self):
        self.pubblico = "accessibile ovunque"
        self._protetto = "convenzione : uso interno"
        self.__privato = "name mangling — difficile accedervi"

    def metodo_pubblico(self):
        pass

    def _metodo_interno(self):
        pass

    def __metodo_privato(self):
        pass
```

| Convenzione | Significato |
|---|---|
| `attributo` | Pubblico — accessibile ovunque |
| `_attributo` | Protetto — convenzione, uso interno |
| `__attributo` | Privato — name mangling, accesso difficile |
| `@property` | Getter controllato |
| `@attr.setter` | Setter con validazione |

---

!!! warning "Python si fida degli sviluppatori"
    Python non vieta davvero l'accesso agli attributi privati. Gli underscore sono **convenzioni** e un segnale di buona fede. La filosofia Python : "siamo tutti adulti responsabili".

    Se vedi `_attributo` in un codice, rispetta la convenzione e non accedervi direttamente dall'esterno della classe.

!!! note "Da ricordare"
    - L'incapsulamento protegge i dati interni di un oggetto
    - `_attr` : convenzione "protetto", uso interno
    - `__attr` : name mangling, "privato" in pratica
    - `@property` crea un getter — accesso come un attributo
    - `@attr.setter` crea un setter — valida prima di modificare
    - Una proprietà senza setter è in sola lettura
    - Python si fida delle convenzioni piuttosto che alle restrizioni dure
