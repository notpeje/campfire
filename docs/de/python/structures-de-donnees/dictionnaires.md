# Wörterbücher

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du Python-Wörterbücher erstellst und verwendest, um Daten durch Schlüssel/Wert-Paare zu verknüpfen, wie ein Adressbuch oder eine Produktkarte.

## Was ist ein Wörterbuch ?

Ein Wörterbuch ist eine Sammlung von **Schlüssel → Wert**-Paaren. Anders als bei einer Liste, wo man auf Elemente über ihre Position zugreift (Index 0, 1, 2...), greift man bei einem Wörterbuch über den **Schlüssel** auf die Elemente zu.

Konkretes Beispiel: eine Kontaktkarte.

```python
kontakt = {
    "nachname": "Müller",
    "vorname": "Alice",
    "alter": 28,
    "stadt": "München"
}
```

Jeder Schlüssel ist einzigartig und zeigt auf einen Wert.

---

## Auf Werte zugreifen

```python
kontakt = {"nachname": "Müller", "vorname": "Alice", "alter": 28}

print(kontakt["nachname"])     # Müller
print(kontakt["alter"])        # 28
```

!!! warning "KeyError"
    Wenn du auf einen nicht vorhandenen Schlüssel zugreifst, erzeugt Python einen Fehler:

    ```python
    print(kontakt["telefon"])   # ❌ KeyError: 'telefon'
    ```

    Verwende `.get()`, um das zu vermeiden:

    ```python
    print(kontakt.get("telefon"))               # None (kein Fehler)
    print(kontakt.get("telefon", "unbekannt"))  # unbekannt (Standardwert)
    ```

---

## Einträge hinzufügen und ändern

```python
person = {"nachname": "Schmidt", "vorname": "Bob"}

# Einen neuen Schlüssel hinzufügen
person["alter"] = 35
person["stadt"] = "Hamburg"

# Einen vorhandenen Wert ändern
person["stadt"] = "Frankfurt"

print(person)
# {"nachname": "Schmidt", "vorname": "Bob", "alter": 35, "stadt": "Frankfurt"}
```

---

## Einträge löschen

```python
produkt = {"name": "Kaffee", "preis": 4.99, "bestand": 50, "aktion": False}

# Einen Schlüssel löschen
del produkt["aktion"]

# Löschen und Wert zurückgeben
restbestand = produkt.pop("bestand")
print(f"Entfernter Bestand: {restbestand}")  # Entfernter Bestand: 50
print(produkt)   # {"name": "Kaffee", "preis": 4.99}
```

---

## Prüfen, ob ein Schlüssel existiert

```python
benutzer = {"name": "Alice", "email": "alice@example.com"}

if "email" in benutzer:
    print(f"E-Mail: {benutzer['email']}")

if "telefon" not in benutzer:
    print("Keine Telefonnummer gespeichert.")
```

---

## Ein Wörterbuch durchlaufen

```python
noten = {"Alice": 17, "Bob": 14, "Charlie": 19}

# Schlüssel durchlaufen
for vorname in noten:
    print(vorname)

# Werte durchlaufen
for note in noten.values():
    print(note)

# Schlüssel/Wert-Paare durchlaufen (am häufigsten)
for vorname, note in noten.items():
    print(f"{vorname}: {note}/20")

# Gibt aus:
# Alice: 17/20
# Bob: 14/20
# Charlie: 19/20
```

---

## Verschachtelte Wörterbücher

Ein Wörterbuch kann andere Wörterbücher enthalten — praktisch für komplexe Strukturen:

```python
studenten = {
    "alice": {
        "alter": 22,
        "noten": [15, 17, 14, 18],
        "stadt": "Berlin"
    },
    "bob": {
        "alter": 24,
        "noten": [12, 11, 16, 13],
        "stadt": "München"
    }
}

# Auf einen verschachtelten Wert zugreifen
print(studenten["alice"]["stadt"])          # Berlin
print(studenten["bob"]["noten"][2])         # 16

# Den Durchschnitt jedes Studenten berechnen
for vorname, infos in studenten.items():
    noten = infos["noten"]
    durchschnitt = sum(noten) / len(noten)
    print(f"{vorname.capitalize()}: {durchschnitt:.1f}/20")
```

---

## Nützliche Methoden

```python
config = {"host": "localhost", "port": 5432, "db_name": "campfire"}

# Liste der Schlüssel
print(list(config.keys()))    # ["host", "port", "db_name"]

# Liste der Werte
print(list(config.values()))  # ["localhost", 5432, "campfire"]

# Anzahl der Einträge
print(len(config))   # 3

# Zwei Wörterbücher zusammenführen (Python 3.9+)
standard = {"port": 5432, "timeout": 30}
benutzerdefiniert = {"host": "prod-server", "port": 3306}
zusammengeführt = standard | benutzerdefiniert   # benutzerdefiniert überschreibt Duplikate
print(zusammengeführt)   # {"port": 3306, "timeout": 30, "host": "prod-server"}
```

---

## Vollständiges Beispiel: ein kleines Inventar

```python
inventar = {
    "äpfel": {"menge": 50, "stückpreis": 0.30},
    "bananen": {"menge": 30, "stückpreis": 0.20},
    "kirschen": {"menge": 200, "stückpreis": 0.05},
}

print("=== Inventar ===")
gesamtwert = 0

for produkt, details in inventar.items():
    wert = details["menge"] * details["stückpreis"]
    gesamtwert += wert
    print(f"  {produkt.capitalize()}: {details['menge']} Einheiten → {wert:.2f} €")

print(f"Gesamtwert des Lagers: {gesamtwert:.2f} €")
```

!!! note "Zum Merken"
    - Ein Wörterbuch verknüpft **Schlüssel** mit **Werten**: `{schlüssel: wert}`
    - Auf Werte über ihren Schlüssel zugreifen: `d["schlüssel"]`
    - `.get("schlüssel")` vermeidet KeyError, wenn der Schlüssel fehlt
    - `del d["schlüssel"]` oder `.pop("schlüssel")` zum Löschen
    - `.items()` zum Durchlaufen der Schlüssel/Wert-Paare
    - Wörterbücher können verschachtelt werden
