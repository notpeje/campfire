# Tupel und Sets

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du Tupel (unveränderliche Folgen) und Sets (einzigartige Mengen) verwendest — zwei Datenstrukturen, die Listen und Wörterbücher ergänzen.

---

## Die Tupel

### Was ist ein Tupel ?

Ein **Tupel** ist eine geordnete Folge von Elementen, wie eine Liste, aber **unveränderlich**: einmal erstellt, kann man es nicht mehr ändern.

```python
koordinaten = (48.8566, 2.3522)   # Breite- und Längengrad von Paris
primärfarben = ("rot", "grün", "blau")
punkt = (10, 20)
```

Tupel werden mit **runden Klammern** geschrieben (oder sogar ohne).

### Auf Elemente zugreifen

Wie bei Listen verwendet man Indizes:

```python
farben = ("rot", "grün", "blau")

print(farben[0])   # rot
print(farben[-1])  # blau
print(len(farben)) # 3
```

### Warum ein Tupel statt einer Liste verwenden ?

Die **Unveränderlichkeit** ist in bestimmten Fällen ein Vorteil:

```python
# ❌ Versuch, ein Tupel zu ändern
punkt = (10, 20)
punkt[0] = 99   # TypeError: 'tuple' object does not support item assignment

# ✅ Man kann es lesen, aber nicht ändern
x, y = punkt   # Entpacken (unpacking)
print(f"x = {x}, y = {y}")   # x = 10, y = 20
```

**Anwendungsfälle für Tupel:**

- Geografische Koordinaten (ändern sich nicht)
- Wörterbuchschlüssel (Listen können keine Schlüssel sein, Tupel schon)
- Mehrere Werte aus einer Funktion zurückgeben
- Daten, die nicht versehentlich geändert werden dürfen

### Mehrere Werte aus einer Funktion zurückgeben

```python
def statistiken_berechnen(noten):
    return min(noten), max(noten), sum(noten) / len(noten)

minimum, maximum, durchschnitt = statistiken_berechnen([14, 17, 11, 19, 13])
print(f"Min: {minimum}, Max: {maximum}, Durchschnitt: {durchschnitt:.1f}")
# Min: 11, Max: 19, Durchschnitt: 14.8
```

### Tupel als Wörterbuchschlüssel

```python
# Tupel können als Wörterbuchschlüssel dienen
entfernungen = {
    ("Berlin", "München"): 584,
    ("Berlin", "Hamburg"): 289,
    ("München", "Frankfurt"): 395,
}

print(entfernungen[("Berlin", "München")])   # 584
```

---

## Die Sets

### Was ist ein Set ?

Ein **Set** (Menge) ist eine **ungeordnete** Sammlung von **einzigartigen** Elementen. Es ist unmöglich, Duplikate darin zu haben.

```python
früchte = {"Apfel", "Banane", "Kirsche", "Banane", "Apfel"}
print(früchte)   # {"Apfel", "Banane", "Kirsche"} — Duplikate werden entfernt
```

!!! warning "Achtung bei der Reihenfolge"
    Ein Set hat keine definierte Reihenfolge. Man kann nicht über einen Index auf seine Elemente zugreifen. Wenn die Reihenfolge wichtig ist, verwende eine Liste.

### Ein Set erstellen

```python
# Mit geschweiften Klammern
tags = {"python", "dev", "programmierung"}

# Aus einer Liste (entfernt automatisch Duplikate)
zahlen = [1, 2, 2, 3, 3, 3, 4]
einzigartige = set(zahlen)
print(einzigartige)   # {1, 2, 3, 4}

# Leeres Set (Achtung: {} erstellt ein leeres Wörterbuch, kein Set!)
leeres_set = set()
```

### Operationen auf Sets

```python
a = {"python", "java", "javascript"}
b = {"javascript", "rust", "go", "python"}

# Vereinigung — alle Elemente beider Sets
print(a | b)   # {"python", "java", "javascript", "rust", "go"}

# Schnittmenge — in beiden vorhandene Elemente
print(a & b)   # {"python", "javascript"}

# Differenz — in a vorhandene, aber nicht in b
print(a - b)   # {"java"}

# Symmetrische Differenz — in einem ODER dem anderen, aber nicht in beiden
print(a ^ b)   # {"java", "rust", "go"}
```

### Elemente hinzufügen und entfernen

```python
sprachen = {"python", "java"}

sprachen.add("rust")          # ein Element hinzufügen
sprachen.discard("java")      # entfernen (ohne Fehler, wenn nicht vorhanden)
sprachen.remove("python")     # entfernen (Fehler, wenn nicht vorhanden)

print(sprachen)   # {"rust"}
```

### Zugehörigkeit prüfen

```python
berechtigt = {"Alice", "Bob", "Charlie"}

benutzer = "Alice"
if benutzer in berechtigt:
    print(f"{benutzer} hat Zugang.")
else:
    print("Zugang verweigert.")
```

Die `in`-Prüfung ist in einem Set viel schneller als in einer Liste — sehr nützlich für große Sammlungen.

---

## Wann was verwenden ?

| Struktur | Geordnet | Änderbar | Duplikate | Anwendungsfall |
|---|---|---|---|---|
| `list` | Ja | Ja | Ja | Allgemeine Folge |
| `tuple` | Ja | Nein | Ja | Feste Daten, Mehrfachrückgabe |
| `set` | Nein | Ja | Nein | Einzigartigkeit, Mengenoperationen |
| `dict` | Ja* | Ja | Schlüssel: Nein | Schlüssel/Wert-Zuordnungen |

*Wörterbücher behalten die Einfügereihenfolge seit Python 3.7 bei.

---

## Konkretes Beispiel: gemeinsame Tags finden

```python
# Zwei Blogartikel mit ihren Tags
artikel1_tags = {"python", "programmierung", "anfänger", "tutorial"}
artikel2_tags = {"python", "data-science", "pandas", "anfänger"}

# Gemeinsame Tags
gemeinsame = artikel1_tags & artikel2_tags
print(f"Gemeinsame Tags: {gemeinsame}")   # {"python", "anfänger"}

# Alle einzigartigen Tags
alle = artikel1_tags | artikel2_tags
print(f"Alle Tags: {alle}")

# Tags exklusiv für Artikel 1
exklusive = artikel1_tags - artikel2_tags
print(f"Exklusive Tags von Artikel 1: {exklusive}")   # {"programmierung", "tutorial"}
```

!!! note "Zum Merken"
    - **Tupel**: geordnete und unveränderliche Folge, in `()`
    - **Set**: ungeordnete Sammlung ohne Duplikate, in `{}`
    - Das Tupel ist nützlich für feste Daten und Mehrfachrückgaben aus Funktionen
    - Das Set ist nützlich für Einzigartigkeit und Mengenoperationen (`|`, `&`, `-`)
    - `set()` auf einer Liste entfernt automatisch Duplikate
