# Módulos y pip

!!! tip "Objetivo"
    Al final de esta lección, sabrás importar módulos de la biblioteca estándar de Python, instalar bibliotecas de terceros con pip y organizar tu propio código en módulos.

## ¿Qué es un módulo?

Un **módulo** es simplemente un archivo Python (`.py`) que contiene funciones, clases y variables. En lugar de reescribir todo, importamos y reutilizamos lo que otros ya han escrito.

Python viene con una **biblioteca estándar** muy rica — cientos de módulos disponibles sin instalar nada.

---

## Importar un módulo

```python
import math

print(math.pi)          # 3.141592653589793
print(math.sqrt(16))    # 4.0
print(math.ceil(4.2))   # 5 — redondeo hacia arriba
print(math.floor(4.8))  # 4 — redondeo hacia abajo
```

### Importar con un alias

```python
import datetime as dt

hoy = dt.date.today()
print(hoy)   # 2024-03-15 (o la fecha de hoy)
```

### Importar elementos específicos

```python
from math import sqrt, pi

# Podemos usar sqrt y pi directamente, sin prefijo
print(sqrt(25))   # 5.0
print(pi)         # 3.141592653589793
```

!!! warning "Evita `from modulo import *`"
    `from math import *` importa todo del módulo en tu espacio de nombres. Puede sobreescribir tus variables existentes sin que te des cuenta. Importa siempre lo que necesitas de forma explícita.

---

## Módulos útiles de la biblioteca estándar

### `datetime` — fechas y horas

```python
from datetime import datetime, date, timedelta

ahora = datetime.now()
print(ahora)                # 2024-03-15 14:30:00.123456
print(ahora.year)           # 2024
print(ahora.strftime("%d/%m/%Y %H:%M"))  # 15/03/2024 14:30

ayer = date.today() - timedelta(days=1)
print(f"Ayer fue el {ayer.strftime('%d %B %Y')}")
```

### `random` — números aleatorios

```python
import random

print(random.randint(1, 6))           # un número entre 1 y 6 (dado)
print(random.random())                 # un float entre 0 y 1
print(random.choice(["cara", "cruz"])) # elige de una lista

cartas = ["As", "Rey", "Reina", "Jota", "10"]
random.shuffle(cartas)                 # mezcla la lista en su lugar
print(cartas)
```

### `os` — interacción con el sistema

```python
import os

print(os.getcwd())                    # directorio actual
archivos = os.listdir(".")            # lista los archivos del directorio actual
print(archivos)

os.makedirs("mi_carpeta", exist_ok=True)   # crea una carpeta (sin error si existe)
```

### `json` — leer y escribir JSON

```python
import json

# Serializar (Python → JSON)
datos = {"nombre": "Alicia", "edad": 28, "lenguajes": ["Python", "JavaScript"]}
texto_json = json.dumps(datos, indent=2, ensure_ascii=False)
print(texto_json)

# Guardar en un archivo
with open("perfil.json", "w", encoding="utf-8") as f:
    json.dump(datos, f, indent=2, ensure_ascii=False)

# Cargar desde un archivo
with open("perfil.json", "r", encoding="utf-8") as f:
    perfil = json.load(f)
print(perfil["nombre"])   # Alicia
```

---

## pip — instalar bibliotecas de terceros

La biblioteca estándar ya es muy completa, pero la verdadera potencia de Python viene de su ecosistema de bibliotecas de terceros. **pip** es el gestor de paquetes de Python.

### Instalar un paquete

```bash
pip install requests          # biblioteca HTTP muy popular
pip install pandas            # análisis de datos
pip install pillow            # procesamiento de imágenes
```

### Listar los paquetes instalados

```bash
pip list
pip show requests             # información sobre un paquete específico
```

### Desinstalar

```bash
pip uninstall requests
```

### El archivo `requirements.txt`

Para compartir tu proyecto, lista las dependencias en un archivo `requirements.txt`:

```
requests==2.31.0
pandas>=2.0.0
pillow
```

Alguien que recibe tu proyecto puede instalar todo de una vez:

```bash
pip install -r requirements.txt
```

---

## Crear tu propio módulo

Un módulo es simplemente un archivo `.py`. Creemos `calculos.py`:

```python
# calculos.py

def area_rectangulo(largo, ancho):
    """Calcula el área de un rectángulo."""
    return largo * ancho

def perimetro_rectangulo(largo, ancho):
    """Calcula el perímetro de un rectángulo."""
    return 2 * (largo + ancho)

PI = 3.14159
```

En otro archivo de la misma carpeta, lo importamos:

```python
# mi_programa.py
import calculos

area = calculos.area_rectangulo(5, 3)
print(f"Área: {area} m²")   # Área: 15 m²
print(f"Pi vale aproximadamente {calculos.PI}")
```

---

## Los entornos virtuales

Cada proyecto puede tener sus propias dependencias, potencialmente en conflicto con otros proyectos. Los **entornos virtuales** aíslan los paquetes por proyecto.

```bash
# Crear un entorno virtual
python -m venv venv

# Activarlo (Linux/Mac)
source venv/bin/activate

# Activarlo (Windows)
venv\Scripts\activate

# Desactivar
deactivate
```

Una vez activado, `pip install` instala los paquetes en el entorno virtual, no de forma global.

!!! tip "Buena práctica"
    Crea siempre un entorno virtual para cada nuevo proyecto. Añade la carpeta `venv/` a tu `.gitignore`.

!!! note "A recordar"
    - `import modulo` carga un módulo
    - `from modulo import funcion` importa un elemento específico
    - La biblioteca estándar incluye `datetime`, `random`, `os`, `json` y muchos más
    - `pip install nombre_paquete` instala una biblioteca de terceros
    - `requirements.txt` lista las dependencias del proyecto
    - Un archivo `.py` en tu carpeta ya es un módulo importable
    - Los entornos virtuales aíslan las dependencias por proyecto
