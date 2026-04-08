# Installazione di Python

!!! tip "Obiettivo"
    Alla fine di questa lezione, avrai Python installato sulla tua macchina e saprai aprire un terminale per verificare che tutto funzioni.

## Perché installare Python ?

Python è un linguaggio **interpretato**: scrivi del testo in un file `.py`, e Python lo legge e lo esegue riga per riga. Affinché funzioni, bisogna prima installare l'interprete Python sulla tua macchina.

---

## Verificare se Python è già installato

Prima di tutto, verifica se Python non è già presente. Apri un terminale e digita :

```bash
python --version
```

Se vedi qualcosa come `Python 3.12.0`, è tutto a posto — Python è già installato. Puoi passare alla lezione successiva.

Se ottieni un errore, segui le istruzioni qui sotto in base al tuo sistema.

---

## Installazione secondo il tuo sistema

=== "Windows"

    1. Vai su [python.org](https://www.python.org/downloads/)
    2. Clicca sul pulsante **Download Python 3.x.x**
    3. Avvia il programma di installazione scaricato
    4. **Attenzione** : spunta la casella **"Add Python to PATH"** prima di cliccare su *Install Now*

    !!! warning "La casella PATH è fondamentale"
        Senza spuntare "Add Python to PATH", non potrai avviare Python dal terminale. Se te lo sei dimenticato, disinstalla e reinstalla Python spuntando bene questa opzione.

    Una volta completata l'installazione, apri il **Prompt dei comandi** (cerca `cmd` nel menu Start) e verifica :

    ```bash
    python --version
    ```

=== "macOS"

    macOS include una vecchia versione di Python, ma è meglio installare la versione ufficiale.

    **Con Homebrew (raccomandato) :**

    Se hai [Homebrew](https://brew.sh/) installato :

    ```bash
    brew install python
    ```

    **Senza Homebrew :**

    1. Vai su [python.org](https://www.python.org/downloads/)
    2. Scarica il file `.pkg` per macOS
    3. Segui il programma di installazione

    Apri il **Terminale** (Applicazioni → Utility → Terminale) e verifica :

    ```bash
    python3 --version
    ```

    !!! note "python vs python3 su macOS"
        Su macOS, il comando `python` spesso punta alla vecchia versione 2. Usa sempre `python3` per essere sicuro di usare Python 3.

=== "Linux"

    La maggior parte delle distribuzioni Linux ha Python 3 preinstallato. Verifica :

    ```bash
    python3 --version
    ```

    Se non è il caso, installalo con il tuo gestore di pacchetti :

    ```bash
    # Ubuntu / Debian
    sudo apt update && sudo apt install python3

    # Fedora
    sudo dnf install python3

    # Arch Linux
    sudo pacman -S python
    ```

---

## Scegliere un editor di testo

Per scrivere codice Python, hai bisogno di un editor di testo. Ecco le opzioni più popolari :

| Editor | Per chi ? |
|---|---|
| **VS Code** | La scelta sicura — gratuito, potente, con un'eccellente estensione Python |
| **PyCharm Community** | Un IDE completo dedicato a Python |
| **Thonny** | Ideale per i principianti assoluti |

Per questo corso, useremo **VS Code**. Scaricalo su [code.visualstudio.com](https://code.visualstudio.com/), poi installa l'estensione **Python** (cerca "Python" nel pannello Estensioni).

---

!!! note "Da ricordare"
    - Python si installa da [python.org](https://www.python.org/downloads/)
    - Su Windows : spuntare "Add Python to PATH" è obbligatorio
    - Su macOS/Linux : usa `python3` nel terminale
    - Per scrivere codice : VS Code con l'estensione Python
