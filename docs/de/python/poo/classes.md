# Klassen und Objekte

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du eigene Klassen in Python erstellst, Objekte instanziierst und den Unterschied zwischen Attributen und Methoden verstehst.

## Warum OOP ?

Bisher hast du separate Funktionen und Variablen verwendet. Aber im echten Leben gehören Daten und die damit verbundenen Aktionen zusammen.

Ein Bankkonto besteht aus einem **Kontostand** (Daten) + Aktionen wie **einzahlen** und **abheben** (Verhalten). OOP ermöglicht es, all das in einem einzigen kohärenten Objekt zu bündeln.

---

## Klassen — Baupläne

Eine **Klasse** ist ein Plan, eine Form. Ein **Objekt** (oder Instanz) ist das, was aus diesem Plan erstellt wird.

```python
class Hund:
    """Repräsentiert einen Hund."""

    def __init__(self, name, rasse, alter):
        # __init__ wird automatisch bei der Erstellung des Objekts aufgerufen
        self.name = name      # Instanzattribut
        self.rasse = rasse
        self.alter = alter

    def bellen(self):
        print(f"{self.name}: Wuff!")

    def sich_vorstellen(self):
        print(f"Ich bin {self.name}, ein {self.rasse} mit {self.alter} Jahren.")
```

**Erklärung:**
- `class Hund:` definiert die Klasse
- `__init__` ist der **Konstruktor** — er wird bei der Erstellung eines Objekts ausgeführt
- `self` repräsentiert das Objekt selbst — immer der erste Parameter von Methoden
- `self.name = name` erstellt ein **Attribut** am Objekt

---

## Objekte erstellen (Instanziierung)

```python
# Wir erstellen Instanzen der Klasse Hund
rex = Hund("Rex", "Schäferhund", 3)
bella = Hund("Bella", "Labrador", 5)

# Auf Attribute zugreifen
print(rex.name)    # Rex
print(bella.alter) # 5

# Methoden aufrufen
rex.bellen()                 # Rex: Wuff!
bella.sich_vorstellen()      # Ich bin Bella, ein Labrador mit 5 Jahren.
```

Jedes Objekt ist **unabhängig** — eine Änderung an `rex` beeinflusst `bella` nicht.

---

## Die Attribute

### Instanzattribute vs Klassenattribute

```python
class Bankkonto:

    zinssatz = 0.02   # Klassenattribut — von allen Konten geteilt

    def __init__(self, inhaber, anfangsguthaben=0):
        self.inhaber = inhaber         # Instanzattribut — eigenes für jedes Konto
        self.guthaben = anfangsguthaben

    def einzahlen(self, betrag):
        if betrag > 0:
            self.guthaben += betrag
            print(f"Einzahlung von {betrag:.2f} €. Neues Guthaben: {self.guthaben:.2f} €")

    def abheben(self, betrag):
        if betrag > self.guthaben:
            print("Guthaben unzureichend.")
        elif betrag > 0:
            self.guthaben -= betrag
            print(f"Abhebung von {betrag:.2f} €. Neues Guthaben: {self.guthaben:.2f} €")

    def zinsen_anwenden(self):
        zinsen = self.guthaben * Bankkonto.zinssatz
        self.guthaben += zinsen
        print(f"Zinsen angewendet: +{zinsen:.2f} €")

    def guthaben_anzeigen(self):
        print(f"Guthaben von {self.inhaber}: {self.guthaben:.2f} €")


# Verwendung
konto_alice = Bankkonto("Alice", 1000)
konto_bob = Bankkonto("Bob", 500)

konto_alice.einzahlen(250)      # Einzahlung von 250.00 €. Neues Guthaben: 1250.00 €
konto_bob.abheben(200)          # Abhebung von 200.00 €. Neues Guthaben: 300.00 €
konto_alice.zinsen_anwenden()
konto_alice.guthaben_anzeigen() # Guthaben von Alice: 1275.00 €
konto_bob.guthaben_anzeigen()   # Guthaben von Bob: 300.00 €
```

---

## Die `__str__`-Methode

Die spezielle Methode `__str__` definiert, was ausgegeben wird, wenn man `print(objekt)` macht:

```python
class Buch:
    def __init__(self, titel, autor, jahr):
        self.titel = titel
        self.autor = autor
        self.jahr = jahr

    def __str__(self):
        return f'"{self.titel}" von {self.autor} ({self.jahr})'


mein_buch = Buch("Der Steppenwolf", "Hermann Hesse", 1927)
print(mein_buch)   # "Der Steppenwolf" von Hermann Hesse (1927)
```

Ohne `__str__` würde `print(mein_buch)` so etwas wie `<__main__.Buch object at 0x...>` ausgeben.

---

## Attribute nach der Erstellung ändern

```python
class Person:
    def __init__(self, name, alter):
        self.name = name
        self.alter = alter

    def altern(self):
        self.alter += 1
        print(f"{self.name} ist jetzt {self.alter} Jahre alt.")


alice = Person("Alice", 28)
alice.altern()         # Alice ist jetzt 29 Jahre alt.
alice.alter = 30       # direkte Änderung ist möglich
print(alice.alter)     # 30
```

!!! warning "Direkter Zugriff vs Methoden"
    `alice.alter = 30` direkt zu ändern funktioniert, ist aber nicht immer wünschenswert. In der nächsten Lektion über Kapselung werden wir sehen, wie man diesen Zugriff kontrolliert.

---

## Vollständiges Beispiel: eine Bücherbibliothek

```python
class Buch:
    def __init__(self, titel, autor, jahr, verfügbar=True):
        self.titel = titel
        self.autor = autor
        self.jahr = jahr
        self.verfügbar = verfügbar

    def ausleihen(self):
        if self.verfügbar:
            self.verfügbar = False
            print(f'"{self.titel}" wurde ausgeliehen.')
        else:
            print(f'"{self.titel}" ist bereits ausgeliehen.')

    def zurückgeben(self):
        self.verfügbar = True
        print(f'"{self.titel}" wurde zurückgegeben.')

    def __str__(self):
        status = "verfügbar" if self.verfügbar else "ausgeliehen"
        return f'"{self.titel}" ({self.autor}, {self.jahr}) — {status}'


class Bibliothek:
    def __init__(self, name):
        self.name = name
        self.bücher = []

    def hinzufügen(self, buch):
        self.bücher.append(buch)
        print(f'"{buch.titel}" zur Bibliothek hinzugefügt.')

    def katalog_anzeigen(self):
        print(f"\n=== Katalog von {self.name} ===")
        for buch in self.bücher:
            print(f"  {buch}")


# Verwendung
biblio = Bibliothek("Meine Bibliothek")
biblio.hinzufügen(Buch("Dune", "Frank Herbert", 1965))
biblio.hinzufügen(Buch("1984", "George Orwell", 1949))
biblio.hinzufügen(Buch("Foundation", "Isaac Asimov", 1951))

biblio.katalog_anzeigen()
biblio.bücher[0].ausleihen()
biblio.katalog_anzeigen()
```

!!! note "Zum Merken"
    - Eine **Klasse** ist ein Plan; ein **Objekt** ist eine Instanz dieses Plans
    - `__init__` ist der Konstruktor, der bei der Erstellung des Objekts aufgerufen wird
    - `self` repräsentiert die Instanz selbst in Methoden
    - **Attribute** (`self.name`) speichern die Daten des Objekts
    - **Methoden** sind Funktionen, die in einer Klasse definiert sind
    - `__str__` definiert die textuelle Darstellung des Objekts
