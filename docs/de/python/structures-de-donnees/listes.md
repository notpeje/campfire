# Listen

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du Python-Listen erstellst und manipulierst: Elemente hinzufügen, entfernen, sortieren und durchlaufen.

## Was ist eine Liste ?

Eine Liste ist eine **geordnete Sammlung von Elementen**. Stell dir eine Einkaufsliste, eine Playlist, eine Rangliste von Punktzahlen vor — das ist es, was eine Liste in Python darstellt.

```python
einkäufe = ["Milch", "Brot", "Eier", "Käse"]
punkte = [150, 230, 89, 312, 45]
leer = []   # eine Liste kann leer sein
```

Eine Liste kann jeden Datentyp enthalten, auch gemischt:

```python
gemischt = ["Alice", 28, True, 3.14]
```

---

## Auf Elemente zugreifen

Die Elemente einer Liste werden ab **0** nummeriert (nicht ab 1).

```python
früchte = ["Apfel", "Banane", "Kirsche", "Dattel"]
#           [0]      [1]       [2]        [3]

print(früchte[0])   # Apfel
print(früchte[2])   # Kirsche
print(früchte[-1])  # Dattel — das letzte Element
print(früchte[-2])  # Kirsche — das vorletzte
```

!!! warning "IndexError"
    Wenn du einen Index anforderst, der nicht existiert, erzeugt Python einen Fehler:

    ```python
    früchte = ["Apfel", "Banane"]
    print(früchte[5])   # ❌ IndexError: list index out of range
    ```

---

## Eine Liste ändern

### Elemente hinzufügen

```python
einkäufe = ["Milch", "Brot"]

einkäufe.append("Butter")      # am Ende hinzufügen
print(einkäufe)   # ["Milch", "Brot", "Butter"]

einkäufe.insert(1, "Kaffee")   # an Position 1 einfügen
print(einkäufe)   # ["Milch", "Kaffee", "Brot", "Butter"]
```

### Elemente entfernen

```python
früchte = ["Apfel", "Banane", "Kirsche", "Banane"]

früchte.remove("Banane")   # entfernt das erste Vorkommen
print(früchte)   # ["Apfel", "Kirsche", "Banane"]

del früchte[0]             # entfernt das Element an Index 0
print(früchte)   # ["Kirsche", "Banane"]

letztes = früchte.pop()    # entfernt UND gibt das letzte Element zurück
print(letztes)  # Banane
print(früchte)   # ["Kirsche"]
```

### Ein Element ändern

```python
einkäufe = ["Milch", "Brot", "Eier"]
einkäufe[1] = "Baguette"   # ersetzt "Brot" durch "Baguette"
print(einkäufe)   # ["Milch", "Baguette", "Eier"]
```

---

## Informationen über eine Liste

```python
noten = [14, 17, 11, 19, 13, 15]

print(len(noten))    # 6 — Anzahl der Elemente
print(min(noten))    # 11 — Minimalwert
print(max(noten))    # 19 — Maximalwert
print(sum(noten))    # 89 — Summe aller Elemente

durchschnitt = sum(noten) / len(noten)
print(f"Durchschnitt: {durchschnitt:.1f}")   # Durchschnitt: 14.8
```

### Prüfen, ob ein Element in der Liste ist

```python
einkäufe = ["Milch", "Brot", "Eier"]

if "Milch" in einkäufe:
    print("Milch ist auf der Liste.")

if "Butter" not in einkäufe:
    print("Wir haben die Butter vergessen!")
```

---

## Eine Liste sortieren

```python
punkte = [150, 230, 89, 312, 45]

# In-place sortieren (ändert die Liste)
punkte.sort()
print(punkte)   # [45, 89, 150, 230, 312]

# Umgekehrt sortieren
punkte.sort(reverse=True)
print(punkte)   # [312, 230, 150, 89, 45]

# Eine sortierte Version erstellen, ohne die Original zu ändern
vornamen = ["Charlie", "Alice", "Bob"]
vornamen_sortiert = sorted(vornamen)
print(vornamen)          # ["Charlie", "Alice", "Bob"] — unverändert
print(vornamen_sortiert) # ["Alice", "Bob", "Charlie"]
```

---

## Ausschnitte (Slicing)

Slicing ermöglicht das Extrahieren eines Teils einer Liste:

```python
früchte = ["Apfel", "Banane", "Kirsche", "Dattel", "Feige"]
#           [0]      [1]       [2]        [3]       [4]

print(früchte[1:3])   # ["Banane", "Kirsche"] — Index 1 inklusive, 3 exklusive
print(früchte[:2])    # ["Apfel", "Banane"] — vom Anfang bis Index 2 (exklusiv)
print(früchte[3:])    # ["Dattel", "Feige"] — von Index 3 bis zum Ende
print(früchte[::2])   # ["Apfel", "Kirsche", "Feige"] — jedes zweite Element
```

---

## Eine Liste durchlaufen

```python
vornamen = ["Alice", "Bob", "Charlie"]

# Elemente durchlaufen
for vorname in vornamen:
    print(f"Hallo, {vorname}!")

# Mit dem Index durchlaufen
for i, vorname in enumerate(vornamen):
    print(f"{i + 1}. {vorname}")
# Gibt aus:
# 1. Alice
# 2. Bob
# 3. Charlie
```

---

## Listenkomprehensionen

Eine elegante Art, Listen zu erstellen:

```python
# Ohne Komprehension
quadrate = []
for i in range(1, 6):
    quadrate.append(i ** 2)

# Mit Komprehension (pythonischer)
quadrate = [i ** 2 for i in range(1, 6)]
print(quadrate)   # [1, 4, 9, 16, 25]

# Mit einem Filter
gerade = [i for i in range(20) if i % 2 == 0]
print(gerade)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

!!! note "Zum Merken"
    - Eine Liste ist eine geordnete Sammlung in eckigen Klammern `[]`
    - Indizes beginnen bei 0; `-1` greift auf das letzte Element zu
    - `append()` fügt am Ende hinzu, `insert()` an einer bestimmten Position
    - `remove()` entfernt nach Wert, `del` und `pop()` nach Index
    - `len()`, `min()`, `max()`, `sum()` für Statistiken
    - `sort()` sortiert in-place, `sorted()` gibt eine neue Liste zurück
    - Slicing `[start:stop]` extrahiert einen Listenausschnitt
