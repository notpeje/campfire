# Instalación de Python

!!! tip "Objetivo"
    Al final de esta lección, tendrás Python instalado en tu máquina y sabrás abrir una terminal para verificar que todo funciona.

## ¿Por qué instalar Python?

Python es un lenguaje **interpretado**: escribes texto en un archivo `.py`, y Python lo lee y lo ejecuta línea por línea. Para que funcione, primero hay que instalar el intérprete de Python en tu máquina.

---

## Verificar si Python ya está instalado

Antes de todo, verifica si Python no está ya presente. Abre una terminal y escribe:

```bash
python --version
```

Si ves algo como `Python 3.12.0`, todo está bien — Python ya está ahí. Puedes pasar a la siguiente lección.

Si obtienes un error, sigue las instrucciones a continuación según tu sistema.

---

## Instalación según tu sistema

=== "Windows"

    1. Ve a [python.org](https://www.python.org/downloads/)
    2. Haz clic en el botón **Download Python 3.x.x**
    3. Ejecuta el instalador descargado
    4. **Atención**: marca la casilla **"Add Python to PATH"** antes de hacer clic en *Install Now*

    !!! warning "La casilla PATH es crucial"
        Sin marcar "Add Python to PATH", no podrás lanzar Python desde la terminal. Si lo olvidaste, desinstala y reinstala Python marcando bien esta opción.

    Una vez terminada la instalación, abre el **Símbolo del sistema** (busca `cmd` en el menú Inicio) y verifica:

    ```bash
    python --version
    ```

=== "macOS"

    macOS incluye una versión antigua de Python, pero es mejor instalar la versión oficial.

    **Con Homebrew (recomendado):**

    Si tienes [Homebrew](https://brew.sh/) instalado:

    ```bash
    brew install python
    ```

    **Sin Homebrew:**

    1. Ve a [python.org](https://www.python.org/downloads/)
    2. Descarga el archivo `.pkg` para macOS
    3. Sigue el instalador

    Abre la **Terminal** (Aplicaciones → Utilidades → Terminal) y verifica:

    ```bash
    python3 --version
    ```

    !!! note "python vs python3 en macOS"
        En macOS, el comando `python` suele apuntar a la versión antigua 2. Usa siempre `python3` para asegurarte de usar Python 3.

=== "Linux"

    La mayoría de las distribuciones Linux tienen Python 3 preinstalado. Verifica:

    ```bash
    python3 --version
    ```

    Si no es el caso, instálalo con tu gestor de paquetes:

    ```bash
    # Ubuntu / Debian
    sudo apt update && sudo apt install python3

    # Fedora
    sudo dnf install python3

    # Arch Linux
    sudo pacman -S python
    ```

---

## Elegir un editor de texto

Para escribir código Python, necesitas un editor de texto. Aquí están las opciones más populares:

| Editor | ¿Para quién? |
|---|---|
| **VS Code** | La opción segura — gratuito, potente, con una excelente extensión Python |
| **PyCharm Community** | Un IDE completo dedicado a Python |
| **Thonny** | Ideal para principiantes absolutos |

Para este curso, usaremos **VS Code**. Descárgalo en [code.visualstudio.com](https://code.visualstudio.com/), luego instala la extensión **Python** (busca "Python" en el panel de Extensiones).

---

!!! note "A recordar"
    - Python se instala desde [python.org](https://www.python.org/downloads/)
    - En Windows: marcar "Add Python to PATH" es obligatorio
    - En macOS/Linux: usa `python3` en la terminal
    - Para escribir código: VS Code con la extensión Python
