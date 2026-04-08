# Funktionen

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du eigene Funktionen erstellst, um deinen Code zu organisieren, Wiederholungen zu vermeiden und dein Programm lesbarer und wartbarer zu machen.

## Warum Funktionen ?

Stell dir ein Programm vor, das mehrmals die Fläche eines Rechtecks berechnet. Ohne Funktion würdest du dieselbe Formel jedes Mal neu schreiben. Wenn du einen Fehler machst, musst du ihn überall korrigieren.

Mit einer Funktion schreibst du die Logik **einmal** und rufst sie so oft auf, wie du möchtest.

---

## Eine Funktion definieren

```python
def hallo_sagen():
    print("Hallo!")
    print("Wie geht es dir?")
```

- `def` bedeutet "eine Funktion definieren"
- `hallo_sagen` ist der Name der Funktion (gleiche Regeln wie bei Variablen)
- `()` enthält die Parameter (hier keine)
- `:` und die Einrückung begrenzen den Körper der Funktion

**Eine Funktion zu definieren führt sie nicht aus.** Um sie auszuführen, **ruft** man sie auf:

```python
hallo_sagen()   # Gibt aus: Hallo! \n Wie geht es dir?
hallo_sagen()   # Man kann sie so oft aufrufen, wie man möchte
```

---

## Die Parameter

Parameter ermöglichen es, Informationen an die Funktion zu übergeben:

```python
def begrüßen(vorname):
    print(f"Hallo, {vorname}!")

begrüßen("Alice")   # Gibt aus: Hallo, Alice!
begrüßen("Bob")     # Gibt aus: Hallo, Bob!
```

### Mehrere Parameter

```python
def fläche_berechnen(länge, breite):
    fläche = länge * breite
    print(f"Fläche: {fläche} m²")

fläche_berechnen(5, 3)    # Fläche: 15 m²
fläche_berechnen(10, 2.5) # Fläche: 25.0 m²
```

### Parameter mit Standardwert

```python
def begrüßen(vorname, sprache="de"):
    if sprache == "de":
        print(f"Hallo, {vorname}!")
    elif sprache == "en":
        print(f"Hello, {vorname}!")
    elif sprache == "es":
        print(f"¡Hola, {vorname}!")

begrüßen("Alice")          # Hallo, Alice! (Standardwert: "de")
begrüßen("Bob", "en")      # Hello, Bob!
begrüßen("Carlos", "es")   # ¡Hola, Carlos!
```

---

## Der Rückgabewert (`return`)

Eine Funktion kann ein Ergebnis **zurückgeben**, das man dann verwenden kann:

```python
def fläche_berechnen(länge, breite):
    fläche = länge * breite
    return fläche   # gibt den Wert zurück, anstatt ihn anzuzeigen

# Wir speichern das Ergebnis in einer Variable
meine_fläche = fläche_berechnen(5, 3)
print(f"Die Fläche beträgt {meine_fläche} m²")

# Oder wir verwenden es direkt in einem Ausdruck
if fläche_berechnen(4, 4) > 20:
    print("Großes Zimmer!")
```

!!! tip "print() vs return"
    `print()` zeigt dem Menschen etwas auf dem Bildschirm an.
    `return` gibt einen Wert an den Code zurück, der die Funktion aufgerufen hat.

    Im Allgemeinen bevorzuge `return` — dein Code wird wiederverwendbarer sein.

    ```python
    # ❌ Weniger wiederverwendbar — gibt aus, gibt aber nichts zurück
    def verdoppeln(n):
        print(n * 2)

    # ✅ Wiederverwendbarer — man kann das Ergebnis verwenden
    def verdoppeln(n):
        return n * 2

    ergebnis = verdoppeln(5)
    print(ergebnis)           # 10
    print(verdoppeln(3) + 1)  # 7
    ```

---

## Gültigkeitsbereich von Variablen

Variablen, die **innerhalb** einer Funktion erstellt wurden, existieren nur in dieser Funktion:

```python
def berechnen():
    ergebnis = 42   # lokale Variable
    return ergebnis

# print(ergebnis)   # ❌ NameError — "ergebnis" existiert hier nicht
wert = berechnen()
print(wert)       # ✅ 42
```

---

## Vollständiges Beispiel

```python
def preis_brutto_berechnen(preis_netto, mehrwertsteuersatz=19):
    """Berechnet den Bruttopreis aus dem Nettopreis und dem Mehrwertsteuersatz."""
    koeffizient = 1 + mehrwertsteuersatz / 100
    return round(preis_netto * koeffizient, 2)

def rechnung_anzeigen(artikel):
    """Zeigt eine einfache Rechnung mit dem Bruttogesamtbetrag an."""
    print("=== RECHNUNG ===")
    gesamt = 0
    for name, preis_netto in artikel:
        preis_brutto = preis_brutto_berechnen(preis_netto)
        print(f"  {name}: {preis_netto:.2f} € netto → {preis_brutto:.2f} € brutto")
        gesamt += preis_brutto
    print(f"  GESAMT: {gesamt:.2f} € brutto")
    print("================")

# Artikelliste (Name, Nettopreis)
meine_einkäufe = [
    ("Python-Buch", 25.00),
    ("Tastatur", 79.99),
    ("Maus", 34.50),
]

rechnung_anzeigen(meine_einkäufe)
```

Die **Docstrings** (die Texte zwischen `"""`) dienen zur Dokumentation der Funktionen. Das ist eine gute Praxis.

---

!!! note "Zum Merken"
    - `def name():` definiert eine Funktion
    - Parameter ermöglichen das Übergeben von Daten an die Funktion
    - Parameter mit Standardwert sind beim Aufruf optional
    - `return` gibt ein Ergebnis zurück
    - Lokale Variablen existieren nur in der Funktion, in der sie erstellt wurden
    - Bevorzuge `return` gegenüber `print()` für wiederverwendbare Funktionen
