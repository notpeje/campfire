# Mi primer script Python

!!! tip "Objetivo"
    Al final de esta lección, sabrás crear un archivo Python, escribir código en él y ejecutarlo desde la terminal.

## Crear tu primer archivo

1. Crea una carpeta en tu escritorio llamada `campfire`
2. Abre esa carpeta en VS Code (Archivo → Abrir carpeta)
3. Crea un nuevo archivo: clic derecho en el explorador → *Nuevo archivo* → nómbralo `hola.py`

La extensión `.py` al final le indica a Python (y a tu editor) que es un archivo Python.

---

## Tu primer programa

En el archivo `hola.py`, escribe esto:

```python
print("¡Hola, mundo!")
```

`print()` es una **función** — una orden que le damos a Python. Aquí, le decimos que muestre texto en pantalla. El texto está entre comillas porque es una **cadena de caracteres** (lo veremos en detalle en la próxima lección).

---

## Ejecutar el script

Abre la terminal en VS Code (Terminal → Nueva terminal) y escribe:

```bash
python hola.py
```

Deberías ver aparecer:

```
¡Hola, mundo!
```

¡Felicidades — acabas de escribir y ejecutar tu primer programa Python!

!!! note "En macOS/Linux"
    Si `python` no funciona, prueba `python3 hola.py`.

---

## Entender lo que pasa

```python
print("¡Hola, mundo!")
# ↑ función  ↑ argumento (lo que le pasamos)
```

Python lee tu archivo de arriba a abajo. Cada línea es una instrucción. Aquí solo hay una instrucción: llamar a `print()` con el texto `"¡Hola, mundo!"`.

---

## Ir un poco más lejos

Modifica tu script para mostrar varias líneas:

```python
print("¡Hola, mundo!")
print("Me llamo Python.")
print("Fui creado en 1991 por Guido van Rossum.")
```

Guarda el archivo (Ctrl+S) y vuelve a ejecutar:

```bash
python hola.py
```

Verás las tres líneas mostrarse en orden. Python ejecuta cada instrucción de arriba a abajo.

---

## Añadir comentarios

Los **comentarios** son líneas que Python ignora completamente. Sirven para explicar el código a los humanos (a ti y a quienes lean tu código más adelante).

```python
# Este es un comentario — Python lo ignora
print("¡Hola, mundo!")  # También se puede comentar al final de una línea

# Mostrar información sobre Python
print("Python nació en 1991.")
```

Un comentario siempre empieza con `#`. Acostúmbrate a escribirlos: ¡en unas semanas te alegrarás de entender lo que habías escrito!

---

!!! warning "Atención a las mayúsculas"
    Python distingue entre mayúsculas y minúsculas. `Print` con P mayúscula no funcionará — es `print` en minúsculas.

    ```python
    Print("Hola")  # ❌ NameError: name 'Print' is not defined
    print("Hola")  # ✅ funciona
    ```

!!! note "A recordar"
    - Un archivo Python tiene la extensión `.py`
    - Se ejecuta un script con `python nombre_del_archivo.py`
    - `print()` muestra texto en pantalla
    - Los comentarios empiezan con `#` y son ignorados por Python
    - Python distingue entre mayúsculas y minúsculas
