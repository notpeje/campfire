# Bedingungen

!!! tip "Ziel"
    Am Ende dieser Lektion weißt du, wie du Programme schreibst, die je nach Bedingungen Entscheidungen treffen: eine Sache tun, wenn eine Bedingung wahr ist, eine andere sonst.

## Warum Bedingungen ?

Ein Programm, das immer das Gleiche tut, ist begrenzt. Bedingungen ermöglichen es, das Verhalten je nach Situation anzupassen.

Beispiel: eine App, die nach 22 Uhr "Gute Nacht!" und vor dieser Zeit "Guten Morgen!" anzeigt. Ohne Bedingungen unmöglich.

---

## Die `if`-Struktur

```python
alter = 20

if alter >= 18:
    print("Du bist volljährig.")
```

**Wie man es liest:** "Wenn `alter` größer oder gleich 18 ist, dann gib 'Du bist volljährig.' aus."

Zwei wichtige Dinge zu beachten:
1. Die Bedingung endet mit `:` (Doppelpunkt)
2. Der auszuführende Code ist **eingerückt** — um 4 Leerzeichen nach rechts verschoben

!!! warning "Einrückung ist in Python Pflicht"
    Python verwendet die Einrückung (Leerzeichen am Zeilenanfang), um Codeblöcke abzugrenzen. Wenn du die Leerzeichen vergisst, erzeugt Python einen Fehler.

    ```python
    if alter >= 18:
    print("Fehler !")      # ❌ IndentationError
    
    if alter >= 18:
        print("Korrekt.")  # ✅
    ```

---

## `if` / `else`

Was ist, wenn die Bedingung falsch ist? Hier kommt `else`:

```python
alter = 15

if alter >= 18:
    print("Du bist volljährig.")
else:
    print("Du bist minderjährig.")
```

`else` wird ausgeführt, wenn die Bedingung des `if` falsch ist. Es hat keine eigene Bedingung — es ist das "sonst" des Programms.

---

## `if` / `elif` / `else`

Um mehrere Bedingungen nacheinander zu testen, verwendet man `elif` (Kurzform für "else if"):

```python
note = 14

if note >= 16:
    print("Sehr gut!")
elif note >= 12:
    print("Gut.")
elif note >= 10:
    print("Ausreichend.")
else:
    print("Ungenügend.")
```

Python testet die Bedingungen von oben nach unten und hört bei der ersten auf, die wahr ist.

---

## Vergleichsoperatoren

| Operator | Bedeutung | Beispiel |
|---|---|---|
| `==` | Gleich | `alter == 18` |
| `!=` | Ungleich | `stadt != "Berlin"` |
| `>` | Strikt größer | `punkte > 100` |
| `<` | Strikt kleiner | `temperatur < 0` |
| `>=` | Größer oder gleich | `alter >= 18` |
| `<=` | Kleiner oder gleich | `preis <= 50` |

!!! warning "= vs =="
    `=` dient dazu, einer Variable einen Wert **zuzuweisen**.
    `==` dient dazu, zwei Werte zu **vergleichen**.

    ```python
    alter = 18       # weist 18 der Variable alter zu
    alter == 18      # vergleicht alter mit 18 → True
    ```

    Diese beiden zu verwechseln ist ein sehr häufiger Fehler bei Anfängern!

---

## Logische Operatoren

Man kann mehrere Bedingungen mit `and`, `or` und `not` kombinieren:

```python
alter = 25
hat_ticket = True

# AND — beide Bedingungen müssen wahr sein
if alter >= 18 and hat_ticket:
    print("Eintritt gestattet.")

# OR — mindestens eine Bedingung muss wahr sein
stunde = 8
if stunde < 7 or stunde > 22:
    print("Das Geschäft ist geschlossen.")

# NOT — kehrt die Bedingung um
ist_geschlossen = False
if not ist_geschlossen:
    print("Das Geschäft ist geöffnet.")
```

---

## Vollständiges Beispiel

```python
# Einen Getränkeautomaten simulieren
guthaben = 2.50
preis_kaffee = 1.20
preis_wasser = 0.50

getränk = "Kaffee"  # was der Benutzer wählt

if getränk == "Kaffee":
    if guthaben >= preis_kaffee:
        wechselgeld = guthaben - preis_kaffee
        print(f"Hier ist Ihr Kaffee. Wechselgeld: {wechselgeld:.2f} €")
    else:
        print(f"Guthaben unzureichend. Es fehlen {preis_kaffee - guthaben:.2f} €")
elif getränk == "Wasser":
    if guthaben >= preis_wasser:
        wechselgeld = guthaben - preis_wasser
        print(f"Hier ist Ihr Wasser. Wechselgeld: {wechselgeld:.2f} €")
    else:
        print(f"Guthaben unzureichend.")
else:
    print("Getränk nicht verfügbar.")
```

!!! note "Zum Merken"
    - `if` testet eine Bedingung; der eingerückte Block wird ausgeführt, wenn sie wahr ist
    - `else` behandelt den umgekehrten Fall
    - `elif` ermöglicht das Testen mehrerer Bedingungen nacheinander
    - Vergleichsoperatoren: `==`, `!=`, `>`, `<`, `>=`, `<=`
    - Logische Operatoren: `and`, `or`, `not`
    - Einrückung (4 Leerzeichen) ist **Pflicht** zur Abgrenzung von Blöcken
