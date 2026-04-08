# Kapselung

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du die internen Daten eines Objekts schützt, ihren Zugriff über Eigenschaften kontrollierst und die Sichtbarkeitskonventionen in Python verstehst.

## Was ist Kapselung ?

**Kapselung** bedeutet, die **internen Details** eines Objekts zu **verstecken** und nur das Notwendige zu exposieren. Es ist wie eine Kaffeemaschine: du drückst einen Knopf (öffentliche Schnittstelle), ohne dich um die internen Mechanismen (verborgene Details) zu kümmern.

Ohne Kapselung kann jeder Teil des Codes die Daten eines Objekts direkt ändern, was zu inkonsistenten Zuständen führen kann.

---

## Das Problem ohne Kapselung

```python
class Bankkonto:
    def __init__(self, inhaber, guthaben):
        self.inhaber = inhaber
        self.guthaben = guthaben

konto = Bankkonto("Alice", 1000)

# Nichts hindert uns daran:
konto.guthaben = -99999   # ❌ Ein negatives Guthaben ohne Abhebung... inkonsistent!
print(konto.guthaben)     # -99999
```

---

## Sichtbarkeitskonventionen in Python

Python blockiert den Zugriff auf Attribute nicht wirklich (im Gegensatz zu Java oder C++), verwendet aber **Benennungskonventionen**, um die gewünschte Sichtbarkeit zu signalisieren.

### Öffentliches Attribut

```python
self.name = "Alice"   # überall zugänglich, ohne Einschränkung
```

### "Geschütztes" Attribut — ein Unterstrich `_`

```python
self._guthaben = 1000   # Konvention: "intern, nicht direkt ändern"
```

Ein einzelner Unterstrich ist eine **Konvention** — Python verhindert den Zugriff nicht, aber es ist ein Signal an Entwickler.

### "Privates" Attribut — zwei Unterstriche `__`

```python
self.__guthaben = 1000   # Python wendet Name Mangling an
```

Mit zwei Unterstrichen benennt Python das Attribut intern um (`_Bankkonto__guthaben`), was den direkten Zugriff erschwert (aber nicht unmöglich macht).

---

## Eigenschaften mit `@property`

Die pythonische Art, den Zugriff auf Attribute zu kontrollieren: **Eigenschaften**. Sie ermöglichen den Zugriff auf ein Attribut, als wäre es öffentlich, während im Hintergrund Code ausgeführt wird.

```python
class Bankkonto:
    def __init__(self, inhaber, anfangsguthaben=0):
        self.inhaber = inhaber
        self._guthaben = anfangsguthaben   # "geschütztes" Attribut

    @property
    def guthaben(self):
        """Getter — gibt das Guthaben zurück."""
        return self._guthaben

    @guthaben.setter
    def guthaben(self, neues_guthaben):
        """Setter — validiert vor dem Ändern."""
        if neues_guthaben < 0:
            raise ValueError("Das Guthaben kann nicht negativ sein.")
        self._guthaben = neues_guthaben

    def einzahlen(self, betrag):
        if betrag <= 0:
            raise ValueError("Der Betrag muss positiv sein.")
        self._guthaben += betrag
        print(f"Einzahlung von {betrag:.2f} €. Neues Guthaben: {self._guthaben:.2f} €")

    def abheben(self, betrag):
        if betrag <= 0:
            raise ValueError("Der Betrag muss positiv sein.")
        if betrag > self._guthaben:
            raise ValueError("Guthaben unzureichend.")
        self._guthaben -= betrag
        print(f"Abhebung von {betrag:.2f} €. Neues Guthaben: {self._guthaben:.2f} €")

    def __str__(self):
        return f"Konto von {self.inhaber} — Guthaben: {self._guthaben:.2f} €"


# Verwendung
konto = Bankkonto("Alice", 1000)

# Zugriff wie ein normales Attribut (geht über den Getter)
print(konto.guthaben)   # 1000

# Kontrollierte Änderung (geht über den Setter)
konto.guthaben = 500    # ✅ gültig
print(konto.guthaben)   # 500

try:
    konto.guthaben = -100   # ❌ ValueError
except ValueError as e:
    print(f"Fehler: {e}")

konto.einzahlen(250)
konto.abheben(100)
```

---

## Schreibgeschützte Eigenschaft

```python
class Kreis:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, wert):
        if wert <= 0:
            raise ValueError("Der Radius muss positiv sein.")
        self._radius = wert

    @property
    def fläche(self):
        """Berechnete Eigenschaft — kein Setter."""
        import math
        return round(math.pi * self._radius ** 2, 2)

    @property
    def umfang(self):
        import math
        return round(2 * math.pi * self._radius, 2)


k = Kreis(5)
print(k.radius)   # 5
print(k.fläche)   # 78.54
print(k.umfang)   # 31.42

k.radius = 10
print(k.fläche)   # 314.16 — automatisch neu berechnet

# k.fläche = 100    # ❌ AttributeError — kein Setter für fläche
```

`fläche` und `umfang` sind **schreibgeschützte** Eigenschaften — sie haben keinen Setter.

---

## Private Methoden

Man kann auch Methoden "privatisieren":

```python
class PasswortVerwaltung:
    def __init__(self, passwort):
        self._hash = self.__hashen(passwort)   # private Methode

    def __hashen(self, pwd):
        """Interne Methode — sollte nicht von außen aufgerufen werden."""
        # Vereinfachte Simulation eines Hashings
        return sum(ord(c) for c in pwd)

    def verifizieren(self, versuch):
        return self.__hashen(versuch) == self._hash


verwaltung = PasswortVerwaltung("mein_super_passwort")
print(verwaltung.verifizieren("falsches_passwort"))      # False
print(verwaltung.verifizieren("mein_super_passwort"))    # True
# verwaltung.__hashen("test")   # ❌ AttributeError
```

---

## Zusammenfassung der Konventionen

```python
class Beispiel:
    def __init__(self):
        self.öffentlich = "überall zugänglich"
        self._geschützt = "Konvention: interne Verwendung"
        self.__privat = "Name Mangling — schwer zugänglich"

    def öffentliche_methode(self):
        pass

    def _interne_methode(self):
        pass

    def __private_methode(self):
        pass
```

| Konvention | Bedeutung |
|---|---|
| `attribut` | Öffentlich — von überall zugänglich |
| `_attribut` | Geschützt — Konvention, interne Verwendung |
| `__attribut` | Privat — Name Mangling, schwer zugänglich |
| `@property` | Kontrollierter Getter |
| `@attr.setter` | Setter mit Validierung |

---

!!! warning "Python vertraut Entwicklern"
    Python blockiert den Zugriff auf private Attribute nicht wirklich. Unterstriche sind **Konventionen** und ein Zeichen des guten Willens. Pythons Philosophie: "Wir sind alle verantwortungsvolle Erwachsene".

    Wenn du `_attribut` in einem Code siehst, respektiere die Konvention und berühre es nicht direkt von außerhalb der Klasse.

!!! note "Zum Merken"
    - Kapselung schützt die internen Daten eines Objekts
    - `_attr`: Konvention "geschützt", interne Verwendung
    - `__attr`: Name Mangling, in der Praxis "privat"
    - `@property` erstellt einen Getter — Zugriff wie ein Attribut
    - `@attr.setter` erstellt einen Setter — validiert vor dem Ändern
    - Eine Eigenschaft ohne Setter ist schreibgeschützt
    - Python vertraut auf Konventionen statt auf harte Einschränkungen
