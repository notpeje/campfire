# Il mio primo script Python

!!! tip "Obiettivo"
    Alla fine di questa lezione, saprai creare un file Python, scriverci del codice e eseguirlo dal terminale.

## Creare il tuo primo file

1. Crea una cartella sul tuo desktop chiamata `campfire`
2. Apri questa cartella in VS Code (File → Apri cartella)
3. Crea un nuovo file : clic destro nell'esploratore → *Nuovo file* → chiamalo `ciao.py`

Il `.py` alla fine indica a Python (e al tuo editor) che è un file Python.

---

## Il tuo primo programma

Nel file `ciao.py`, scrivi questo :

```python
print("Ciao, mondo !")
```

`print()` è una **funzione** — un ordine che diamo a Python. Qui gli diciamo di visualizzare del testo sullo schermo. Il testo è tra virgolette perché è una **stringa di caratteri** (lo vedremo in dettaglio nella prossima lezione).

---

## Eseguire lo script

Apri il terminale in VS Code (Terminale → Nuovo terminale) e digita :

```bash
python ciao.py
```

Dovresti vedere apparire :

```
Ciao, mondo !
```

Complimenti — hai appena scritto ed eseguito il tuo primo programma Python !

!!! note "Su macOS/Linux"
    Se `python` non funziona, prova `python3 ciao.py`.

---

## Capire cosa succede

```python
print("Ciao, mondo !")
# ↑ funzione  ↑ argomento (quello che gli passiamo)
```

Python legge il tuo file dall'alto in basso. Ogni riga è un'istruzione. Qui c'è solo un'istruzione : chiamare `print()` con il testo `"Ciao, mondo !"`.

---

## Andare un po' più lontano

Modifica il tuo script per visualizzare più righe :

```python
print("Ciao, mondo !")
print("Mi chiamo Python.")
print("Sono stato creato nel 1991 da Guido van Rossum.")
```

Salva il file (Ctrl+S) e rilancia :

```bash
python ciao.py
```

Vedrai le tre righe apparire in ordine. Python esegue ogni istruzione dall'alto in basso.

---

## Aggiungere dei commenti

I **commenti** sono righe che Python ignora completamente. Servono a spiegare il codice agli esseri umani (a te, e a chi leggerà il tuo codice in seguito).

```python
# Questo è un commento — Python lo ignora
print("Ciao, mondo !")  # Si può anche commentare alla fine della riga

# Visualizzare un'informazione su Python
print("Python è nato nel 1991.")
```

Un commento inizia sempre con `#`. Prendi l'abitudine di scriverne : tra qualche settimana, sarai contento di capire cosa avevi scritto !

---

!!! warning "Attenzione alle maiuscole"
    Python è sensibile alle maiuscole. `Print` con la P maiuscola non funzionerà — è `print` in minuscolo.

    ```python
    Print("Ciao")  # ❌ NameError: name 'Print' is not defined
    print("Ciao")  # ✅ funziona
    ```

!!! note "Da ricordare"
    - Un file Python ha l'estensione `.py`
    - Si avvia uno script con `python nome_del_file.py`
    - `print()` visualizza del testo sullo schermo
    - I commenti iniziano con `#` e sono ignorati da Python
    - Python è sensibile alle maiuscole
