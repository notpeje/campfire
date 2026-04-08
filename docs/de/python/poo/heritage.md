# Vererbung

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du Klassen erstellst, die von anderen Klassen erben, Verhalten wiederverwendest und spezialisierst, und die Klassenhierarchie verstehst.

## Was ist Vererbung ?

Vererbung ermöglicht es, eine neue Klasse **basierend auf einer bestehenden Klasse** zu erstellen. Die neue Klasse (Kindklasse) erbt automatisch alle Attribute und Methoden der Elternklasse und kann sie ergänzen oder ändern.

Es ist das "ist ein"-Prinzip: ein `Hund` **ist ein** `Tier`. Ein `Elektroauto` **ist ein** `Auto`.

---

## Eine einfache Elternklasse

Beginnen wir mit einer `Tier`-Klasse, die gemeinsame Eigenschaften darstellt:

```python
class Tier:
    def __init__(self, name, alter):
        self.name = name
        self.alter = alter

    def fressen(self):
        print(f"{self.name} frisst.")

    def schlafen(self):
        print(f"{self.name} schläft.")

    def __str__(self):
        return f"{self.name} ({self.alter} Jahre)"
```

---

## Eine Kindklasse erstellen

```python
class Hund(Tier):   # Hund erbt von Tier
    def __init__(self, name, alter, rasse):
        super().__init__(name, alter)   # ruft den __init__ des Elternteils auf
        self.rasse = rasse              # spezifisches Attribut für Hund

    def bellen(self):
        print(f"{self.name}: Wuff!")

    def __str__(self):
        return f"{self.name} — {self.rasse} ({self.alter} Jahre)"


class Katze(Tier):
    def __init__(self, name, alter, farbe):
        super().__init__(name, alter)
        self.farbe = farbe

    def miauen(self):
        print(f"{self.name}: Miau!")

    def schnurren(self):
        print(f"{self.name} schnurrt...")
```

`super()` ermöglicht es, die Methode der Elternklasse aufzurufen. Hier wird der `__init__` von `Tier` wiederverwendet, um den Code nicht zu duplizieren.

---

## Die Kindklassen verwenden

```python
rex = Hund("Rex", 3, "Schäferhund")
luna = Katze("Luna", 5, "grau")

# Von Tier geerbte Methoden
rex.fressen()   # Rex frisst.
luna.schlafen() # Luna schläft.

# Spezifische Methoden
rex.bellen()       # Rex: Wuff!
luna.miauen()      # Luna: Miau!
luna.schnurren()   # Luna schnurrt...

# Überschriebenes __str__
print(rex)    # Rex — Schäferhund (3 Jahre)
print(luna)   # Luna (5 Jahre) — verwendet __str__ von Tier, da nicht in Katze überschrieben
```

---

## Eine Methode überschreiben (Override)

Man kann eine geerbte Methode **neu definieren**, um ihr Verhalten anzupassen:

```python
class Tier:
    def lärm_machen(self):
        print("...")   # generisches Verhalten

class Hund(Tier):
    def lärm_machen(self):
        print("Wuff!")   # spezifisches Verhalten

class Katze(Tier):
    def lärm_machen(self):
        print("Miau!")

class Fisch(Tier):
    pass   # keine Überschreibung → verwendet das Verhalten von Tier

tiere = [Hund(), Katze(), Fisch()]
for tier in tiere:
    tier.lärm_machen()

# Gibt aus:
# Wuff!
# Miau!
# ...
```

Das ist **Polymorphismus**: der gleiche Aufruf (`lärm_machen()`) erzeugt je nach Objekttyp unterschiedliche Ergebnisse. Python wählt automatisch die richtige Methode.

---

## Verkettete Vererbung

Die Vererbung kann über mehrere Ebenen verkettet werden:

```python
class Fahrzeug:
    def __init__(self, marke, höchstgeschwindigkeit):
        self.marke = marke
        self.höchstgeschwindigkeit = höchstgeschwindigkeit

    def beschreiben(self):
        print(f"{self.marke} — Höchstgeschwindigkeit: {self.höchstgeschwindigkeit} km/h")


class Auto(Fahrzeug):
    def __init__(self, marke, höchstgeschwindigkeit, türen):
        super().__init__(marke, höchstgeschwindigkeit)
        self.türen = türen

    def hupen(self):
        print("Huup!")


class Elektroauto(Auto):
    def __init__(self, marke, höchstgeschwindigkeit, türen, reichweite):
        super().__init__(marke, höchstgeschwindigkeit, türen)
        self.reichweite = reichweite   # km Reichweite

    def aufladen(self):
        print(f"{self.marke} wird aufgeladen...")

    def beschreiben(self):
        super().beschreiben()   # ruft die Methode des Elternteils auf
        print(f"  Reichweite: {self.reichweite} km — Elektroauto")


tesla = Elektroauto("Tesla Model 3", 225, 4, 500)
tesla.beschreiben()   # geerbt von Fahrzeug, hier überschrieben
tesla.hupen()         # geerbt von Auto
tesla.aufladen()      # spezifisch für Elektroauto
```

---

## Vererbung prüfen

```python
rex = Hund("Rex", 3, "Schäferhund")

print(isinstance(rex, Hund))    # True
print(isinstance(rex, Tier))    # True — ein Hund ist auch ein Tier
print(isinstance(rex, Katze))   # False

print(issubclass(Hund, Tier))   # True — Hund erbt von Tier
print(issubclass(Tier, Hund))   # False — das Umgekehrte gilt nicht
```

---

## Vollständiges Beispiel: Zahlungssystem

```python
class Zahlung:
    """Basisklasse für alle Zahlungsmittel."""

    def __init__(self, betrag):
        self.betrag = betrag

    def validieren(self):
        raise NotImplementedError("Unterklassen müssen validieren() implementieren")

    def __str__(self):
        return f"Zahlung von {self.betrag:.2f} €"


class KreditkarteZahlung(Zahlung):
    def __init__(self, betrag, kartennummer):
        super().__init__(betrag)
        self.kartennummer = kartennummer[-4:]  # wir behalten nur die letzten 4 Ziffern

    def validieren(self):
        print(f"Zahlung von {self.betrag:.2f} € per Kreditkarte (****{self.kartennummer}) bestätigt")


class PaypalZahlung(Zahlung):
    def __init__(self, betrag, email):
        super().__init__(betrag)
        self.email = email

    def validieren(self):
        print(f"Zahlung von {self.betrag:.2f} € per PayPal ({self.email}) bestätigt")


# Generische Verarbeitung — funktioniert mit allen Zahlungstypen
def bestellung_verarbeiten(zahlung):
    print(f"Bestellung wird verarbeitet...")
    zahlung.validieren()
    print("Bestellung bestätigt!")


bestellung_verarbeiten(KreditkarteZahlung(59.99, "1234567890123456"))
bestellung_verarbeiten(PaypalZahlung(29.99, "alice@example.com"))
```

!!! note "Zum Merken"
    - `class Kind(Elternteil):` erstellt eine Klasse, die von `Elternteil` erbt
    - `super().__init__(...)` ruft den Konstruktor des Elternteils auf
    - Geerbte Methoden können **überschrieben** (neu definiert) werden
    - `isinstance(obj, Klasse)` prüft, ob ein Objekt eine Instanz einer Klasse ist
    - Polymorphismus: gleicher Aufruf → unterschiedliches Verhalten je nach Typ
    - Prinzip: eine Kindklasse "ist ein" von der Elternklasse
