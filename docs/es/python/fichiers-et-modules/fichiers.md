# Leer y escribir archivos

!!! tip "Objetivo"
    Al final de esta lección, sabrás abrir un archivo de texto, leer su contenido, escribir datos en él y gestionar los errores habituales relacionados con archivos.

## ¿Por qué los archivos?

Hasta ahora, tus programas pierden todos sus datos al detenerse. Los archivos permiten **persistir datos**: guardarlos en disco para recuperarlos en el próximo arranque.

---

## Abrir un archivo

En Python, se abre un archivo con la función `open()` y el gestor de contexto `with`:

```python
with open("diario.txt", "r") as archivo:
    contenido = archivo.read()
    print(contenido)
```

El `with` garantiza que el archivo se **cierra automáticamente** al final del bloque, incluso si ocurre un error. Es el método recomendado.

### Los modos de apertura

| Modo | Significado |
|---|---|
| `"r"` | Solo lectura (el archivo debe existir) |
| `"w"` | Escritura (crea el archivo, borra si existe) |
| `"a"` | Añadir al final (crea el archivo si no existe) |
| `"x"` | Creación exclusiva (error si el archivo existe) |
| `"r+"` | Lectura y escritura |

---

## Leer un archivo

### Leer todo de una vez

```python
with open("poema.txt", "r", encoding="utf-8") as f:
    texto = f.read()   # todo el contenido en una sola cadena
    print(texto)
```

### Leer línea por línea

```python
with open("lista_compra.txt", "r", encoding="utf-8") as f:
    for linea in f:
        # .strip() elimina los espacios/saltos de línea al inicio y al final
        articulo = linea.strip()
        print(f"- {articulo}")
```

### Leer todas las líneas en una lista

```python
with open("nombres.txt", "r", encoding="utf-8") as f:
    lineas = f.readlines()   # lista de cadenas, una por línea

for i, linea in enumerate(lineas, 1):
    print(f"Línea {i}: {linea.strip()}")
```

!!! tip "Especifica siempre la codificación"
    Añade siempre `encoding="utf-8"` a `open()`. Sin ello, el comportamiento depende del sistema (Windows suele usar otra codificación), lo que puede causar errores con acentos y caracteres especiales.

---

## Escribir en un archivo

### Crear o sobreescribir un archivo

```python
notas = [
    ("Alicia", 17),
    ("Roberto", 14),
    ("Carlos", 19),
]

with open("resultados.txt", "w", encoding="utf-8") as f:
    f.write("=== Resultados ===\n")
    for nombre, nota in notas:
        f.write(f"{nombre}: {nota}/10\n")

print("¡Archivo creado!")
```

!!! warning "El modo 'w' borra todo"
    El modo `"w"` **borra el contenido existente** antes de escribir. Si quieres añadir datos sin borrar, usa `"a"`.

### Añadir al final de un archivo

```python
import datetime

# Añadir una entrada al diario sin borrar las anteriores
with open("diario.txt", "a", encoding="utf-8") as f:
    hoy = datetime.date.today()
    f.write(f"\n[{hoy}] Nueva entrada en el diario.\n")
```

---

## Gestionar errores

¿Qué pasa si el archivo no existe?

```python
# ❌ Sin gestión de errores
with open("inexistente.txt", "r") as f:   # FileNotFoundError !
    contenido = f.read()
```

```python
# ✅ Con gestión de errores
try:
    with open("config.txt", "r", encoding="utf-8") as f:
        contenido = f.read()
        print(contenido)
except FileNotFoundError:
    print("El archivo config.txt no existe.")
    print("Usando los parámetros por defecto.")
except PermissionError:
    print("Imposible leer el archivo: acceso denegado.")
```

---

## Trabajar con rutas

```python
import os

# Verificar si un archivo existe antes de abrirlo
if os.path.exists("datos.txt"):
    with open("datos.txt", "r") as f:
        print(f.read())
else:
    print("El archivo no existe todavía.")

# Obtener el directorio actual
print(os.getcwd())

# Construir rutas compatibles multiplataforma
ruta = os.path.join("carpeta", "subcarpeta", "archivo.txt")
# En Linux/Mac: "carpeta/subcarpeta/archivo.txt"
# En Windows  : "carpeta\subcarpeta\archivo.txt"
```

---

## Ejemplo completo: una agenda de contactos

```python
import os

ARCHIVO = "contactos.txt"

def guardar_contactos(contactos):
    """Guarda la lista de contactos en un archivo."""
    with open(ARCHIVO, "w", encoding="utf-8") as f:
        for nombre, telefono in contactos.items():
            f.write(f"{nombre}:{telefono}\n")

def cargar_contactos():
    """Carga los contactos desde el archivo. Devuelve un dict vacío si no existe."""
    contactos = {}
    if not os.path.exists(ARCHIVO):
        return contactos
    with open(ARCHIVO, "r", encoding="utf-8") as f:
        for linea in f:
            linea = linea.strip()
            if ":" in linea:
                nombre, telefono = linea.split(":", 1)
                contactos[nombre] = telefono
    return contactos

# Uso
contactos = cargar_contactos()
contactos["Alicia"] = "612 34 56 78"
contactos["Roberto"] = "698 76 54 32"
guardar_contactos(contactos)

# Recargar y mostrar
contactos = cargar_contactos()
for nombre, tel in contactos.items():
    print(f"{nombre} → {tel}")
```

!!! note "A recordar"
    - Abre los archivos con `with open(ruta, modo, encoding="utf-8")`
    - Modos: `"r"` (lectura), `"w"` (escritura), `"a"` (añadir)
    - `read()` lee todo, `readlines()` devuelve una lista de líneas
    - `write()` escribe una cadena; recuerda añadir `\n` para los saltos de línea
    - Gestiona los errores con `try/except FileNotFoundError`
    - Usa `os.path.exists()` para verificar antes de abrir
