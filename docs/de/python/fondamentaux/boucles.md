# Schleifen

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du `for`- und `while`-Schleifen verwendest, um Aktionen automatisch zu wiederholen, ohne denselben Code mehrmals zu schreiben.

## Warum Schleifen ?

Stell dir vor, du möchtest die Zahlen von 1 bis 100 ausgeben. Ohne Schleife würdest du 100 `print()`-Zeilen schreiben. Mit einer Schleife schreibst du es nur einmal.

Schleifen ermöglichen es, **einen Codeblock zu wiederholen** — eine bestimmte Anzahl von Malen oder solange eine Bedingung wahr ist.

---

## Die `for`-Schleife

Die `for`-Schleife ist ideal, wenn du im Voraus weißt, wie oft du wiederholen möchtest.

### Eine Liste durchlaufen

```python
früchte = ["Apfel", "Banane", "Kirsche"]

for frucht in früchte:
    print(frucht)

# Gibt aus:
# Apfel
# Banane
# Kirsche
```

Bei jedem Schleifendurchlauf nimmt die Variable `frucht` den Wert des nächsten Elements der Liste an.

### N-mal wiederholen mit `range()`

`range(n)` erzeugt eine Zahlenfolge von `0` bis `n-1`:

```python
for i in range(5):
    print(i)

# Gibt aus: 0, 1, 2, 3, 4
```

Um bei 1 zu beginnen:

```python
for i in range(1, 6):
    print(i)

# Gibt aus: 1, 2, 3, 4, 5
```

Um in 2er-Schritten zu zählen:

```python
for i in range(0, 11, 2):
    print(i)

# Gibt aus: 0, 2, 4, 6, 8, 10
```

### Eine Zeichenkette durchlaufen

```python
wort = "Python"

for buchstabe in wort:
    print(buchstabe)

# Gibt aus: P, y, t, h, o, n (einen Buchstaben pro Zeile)
```

---

## Die `while`-Schleife

Die `while`-Schleife wiederholt, solange eine Bedingung wahr ist. Sie ist nützlich, wenn du im Voraus nicht weißt, wie viele Durchläufe nötig sein werden.

```python
zähler = 0

while zähler < 5:
    print(f"Durchlauf Nummer {zähler}")
    zähler += 1   # sehr wichtig: wir erhöhen den Zähler!

# Gibt aus: Durchlauf Nummer 0, 1, 2, 3, 4
```

!!! warning "Das Risiko der Endlosschleife"
    Wenn die Bedingung des `while` niemals falsch wird, läuft das Programm endlos. Das ist eine **Endlosschleife** — ein klassischer Fehler.

    ```python
    # ❌ Endlosschleife — versuche das nicht!
    zähler = 0
    while zähler < 5:
        print("Hilfe!")
        # wir vergessen, zähler zu erhöhen → es bleibt immer 0

    # ✅ Korrekte Version
    while zähler < 5:
        print("Durchlauf ok")
        zähler += 1   # die Bedingung wird bei zähler == 5 falsch
    ```

    Wenn du dich in einer Endlosschleife befindest, drücke `Strg+C` im Terminal, um das Programm zu stoppen.

---

## `break` und `continue`

### `break` — eine Schleife verlassen

```python
# Eine Zahl in einer Liste suchen
zahlen = [4, 7, 2, 9, 1, 5]

for zahl in zahlen:
    if zahl == 9:
        print("Gefunden!")
        break   # wir verlassen die Schleife sofort
    print(f"Noch nicht... ({zahl})")

# Gibt aus:
# Noch nicht... (4)
# Noch nicht... (7)
# Noch nicht... (2)
# Gefunden!
```

### `continue` — zum nächsten Durchlauf springen

```python
# Nur gerade Zahlen ausgeben
for i in range(1, 11):
    if i % 2 != 0:
        continue    # wir überspringen die ungeraden Zahlen
    print(i)

# Gibt aus: 2, 4, 6, 8, 10
```

---

## Konkretes Beispiel: Summe einer Liste berechnen

```python
ausgaben = [12.50, 8.00, 45.99, 3.20, 21.75]
gesamt = 0

for ausgabe in ausgaben:
    gesamt += ausgabe

print(f"Gesamtausgaben: {gesamt:.2f} €")
# Gibt aus: Gesamtausgaben: 91.44 €
```

## Konkretes Beispiel: eine Zahl erraten

```python
geheimzahl = 42
versuch = 0

# In einem echten Programm würde man die Benutzereingabe abfragen
# Hier simulieren wir mit einer Variable
meine_versuche = [10, 50, 42]

for schätzung in meine_versuche:
    versuch += 1
    if schätzung < geheimzahl:
        print(f"Versuch {versuch}: {schätzung} → zu klein")
    elif schätzung > geheimzahl:
        print(f"Versuch {versuch}: {schätzung} → zu groß")
    else:
        print(f"Versuch {versuch}: {schätzung} → Gefunden in {versuch} Versuchen!")
        break
```

!!! note "Zum Merken"
    - `for x in sammlung` durchläuft jedes Element einer Sammlung
    - `range(n)` erzeugt die Zahlen von 0 bis n-1
    - `while bedingung` wiederholt, solange die Bedingung wahr ist
    - `break` verlässt die Schleife sofort
    - `continue` springt zum nächsten Durchlauf
    - Immer sicherstellen, dass eine `while`-Schleife enden kann!
