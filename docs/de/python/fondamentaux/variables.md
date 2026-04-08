# Variablen und Datentypen

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du Variablen erstellst, die verschiedenen Datentypen in Python verstehst und grundlegende Operationen durchführst.

## Was ist eine Variable ?

Eine Variable ist eine **Schachtel mit einem Etikett**. Du legst einen Wert hinein, gibst ihr einen Namen und kannst ihn später wieder abrufen.

```python
# Wir erstellen eine Variable "vorname", die den Wert "Alice" enthält
vorname = "Alice"

# Wir können sie danach überall verwenden
print(vorname)       # Gibt aus: Alice
print("Hallo, " + vorname + " !")  # Gibt aus: Hallo, Alice !
```

Das `=`-Zeichen bedeutet nicht "ist gleich" im mathematischen Sinne — es bedeutet **"weise den Wert rechts der Variable links zu"**.

---

## Die wichtigsten Datentypen

Python erkennt den Typ eines Wertes automatisch. Du musst ihn nicht angeben.

### Ganze Zahlen (`int`)

```python
alter = 28
geburtsjahr = 1996
anzahl_katzen = 3

print(alter + 10)    # 38
print(geburtsjahr + alter)  # 2024
```

### Dezimalzahlen (`float`)

```python
preis = 4.99
temperatur = -3.5
pi = 3.14159

print(preis * 2)    # 9.98
```

### Zeichenketten (`str`)

Eine Zeichenkette ist Text. Sie wird immer von einfachen `'...'` oder doppelten `"..."` Anführungszeichen umgeben.

```python
stadt = "Berlin"
nachricht = 'Willkommen an Bord!'
langer_satz = "Python ist eine sehr vielseitige Programmiersprache."

print(len(stadt))    # 6 — Länge der Zeichenkette
print(stadt.upper()) # BERLIN — alles in Großbuchstaben
print(stadt.lower()) # berlin — alles in Kleinbuchstaben
```

### Boolesche Werte (`bool`)

Ein boolescher Wert kann nur zwei Dinge sein: `True` (wahr) oder `False` (falsch).

```python
ist_volljährig = True
hat_einen_hund = False

print(ist_volljährig)   # True
```

---

## Häufige Operationen

### Bei Zahlen

```python
a = 10
b = 3

print(a + b)   # 13 — Addition
print(a - b)   # 7  — Subtraktion
print(a * b)   # 30 — Multiplikation
print(a / b)   # 3.333... — Division (immer ein float)
print(a // b)  # 3  — Ganzzahldivision (ohne Nachkommastellen)
print(a % b)   # 1  — Modulo (Rest der Division)
print(a ** b)  # 1000 — Potenz (10³)
```

### Bei Zeichenketten

```python
vorname = "Alice"
nachname = "Müller"

# Verkettung (zwei Zeichenketten zusammenfügen)
vollständiger_name = vorname + " " + nachname
print(vollständiger_name)   # Alice Müller

# Wiederholung
print("ha" * 3)      # hahaha

# f-Strings — die moderne Art, Variablen in Text einzufügen
alter = 28
nachricht = f"Hallo, ich heiße {vorname} und bin {alter} Jahre alt."
print(nachricht)       # Hallo, ich heiße Alice und bin 28 Jahre alt.
```

!!! tip "f-Strings sind deine Freunde"
    **f-Strings** (Zeichenketten mit dem Präfix `f`) sind die empfohlene Methode, um Text mit Variablen zu erstellen. Setze deine Variablen einfach zwischen `{}` in der Zeichenkette.

---

## Den Typ einer Variable kennen

```python
alter = 28
preis = 4.99
stadt = "München"
aktiv = True

print(type(alter))    # <class 'int'>
print(type(preis))   # <class 'float'>
print(type(stadt))  # <class 'str'>
print(type(aktiv))  # <class 'bool'>
```

---

## Eine Variable ändern

Eine Variable kann im Laufe des Programms ihren Wert ändern:

```python
punkte = 0
print(punkte)   # 0

punkte = punkte + 10   # wir fügen 10 zum aktuellen Punktestand hinzu
print(punkte)   # 10

punkte += 5     # Kurzform für punkte = punkte + 5
print(punkte)   # 15
```

!!! warning "Variablennamen"
    Variablennamen haben Regeln:
    - Beginnt mit einem Buchstaben oder `_` (keine Ziffer)
    - Enthält nur Buchstaben, Ziffern und `_`
    - Keine Sonderzeichen (keine Umlaute, keine Leerzeichen)
    - Keine reservierten Python-Schlüsselwörter (`for`, `if`, `class`...)

    ```python
    benutzer_alter = 25    # ✅ gültig
    2ter_versuch = "nein"  # ❌ beginnt mit einer Ziffer
    mein vorname = "Alice" # ❌ enthält ein Leerzeichen
    ```

    In Python verwendet man per Konvention `snake_case`: Wörter in Kleinbuchstaben, getrennt durch Unterstriche.

!!! note "Zum Merken"
    - Eine Variable speichert einen Wert und trägt einen Namen
    - Die 4 Grundtypen: `int`, `float`, `str`, `bool`
    - f-Strings ermöglichen das Einfügen von Variablen in Text: `f"Hallo {vorname}"`
    - `type()` zeigt den Typ eines Wertes
    - Namenskonvention: `snake_case`
