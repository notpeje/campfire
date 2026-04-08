# Diccionarios

!!! tip "Objetivo"
    Al final de esta lección, sabrás crear y usar diccionarios Python para asociar datos por clave/valor, como una agenda de contactos o una ficha de producto.

## ¿Qué es un diccionario?

Un diccionario es una colección de pares **clave → valor**. Al contrario que una lista donde se accede a los elementos por su posición (índice 0, 1, 2...), en un diccionario se accede a los elementos por su **clave**.

Ejemplo concreto: una ficha de contacto.

```python
contacto = {
    "apellido": "García",
    "nombre": "Alicia",
    "edad": 28,
    "ciudad": "Madrid"
}
```

Cada clave es única y apunta a un valor.

---

## Acceder a los valores

```python
contacto = {"apellido": "García", "nombre": "Alicia", "edad": 28}

print(contacto["apellido"])   # García
print(contacto["edad"])       # 28
```

!!! warning "KeyError"
    Si accedes a una clave que no existe, Python genera un error:

    ```python
    print(contacto["telefono"])   # ❌ KeyError: 'telefono'
    ```

    Usa `.get()` para evitarlo:

    ```python
    print(contacto.get("telefono"))              # None (sin error)
    print(contacto.get("telefono", "desconocido"))  # desconocido (valor por defecto)
    ```

---

## Añadir y modificar entradas

```python
persona = {"apellido": "Martín", "nombre": "Roberto"}

# Añadir una nueva clave
persona["edad"] = 35
persona["ciudad"] = "Barcelona"

# Modificar un valor existente
persona["ciudad"] = "Valencia"

print(persona)
# {"apellido": "Martín", "nombre": "Roberto", "edad": 35, "ciudad": "Valencia"}
```

---

## Eliminar entradas

```python
producto = {"nombre": "Café", "precio": 4.99, "stock": 50, "promocion": False}

# Eliminar una clave
del producto["promocion"]

# Eliminar y recuperar el valor
stock_restante = producto.pop("stock")
print(f"Stock retirado: {stock_restante}")  # Stock retirado: 50
print(producto)   # {"nombre": "Café", "precio": 4.99}
```

---

## Verificar si una clave existe

```python
usuario = {"nombre": "Alicia", "email": "alicia@example.com"}

if "email" in usuario:
    print(f"Email: {usuario['email']}")

if "telefono" not in usuario:
    print("No hay teléfono registrado.")
```

---

## Recorrer un diccionario

```python
notas = {"Alicia": 17, "Roberto": 14, "Carlos": 19}

# Recorrer las claves
for nombre in notas:
    print(nombre)

# Recorrer los valores
for nota in notas.values():
    print(nota)

# Recorrer los pares clave/valor (lo más habitual)
for nombre, nota in notas.items():
    print(f"{nombre}: {nota}/10")

# Muestra:
# Alicia: 17/10
# Roberto: 14/10
# Carlos: 19/10
```

---

## Diccionarios anidados

Un diccionario puede contener otros diccionarios — útil para representar estructuras complejas:

```python
estudiantes = {
    "alicia": {
        "edad": 22,
        "notas": [15, 17, 14, 18],
        "ciudad": "Madrid"
    },
    "roberto": {
        "edad": 24,
        "notas": [12, 11, 16, 13],
        "ciudad": "Barcelona"
    }
}

# Acceder a un valor anidado
print(estudiantes["alicia"]["ciudad"])         # Madrid
print(estudiantes["roberto"]["notas"][2])      # 16

# Calcular la media de cada estudiante
for nombre, info in estudiantes.items():
    notas = info["notas"]
    media = sum(notas) / len(notas)
    print(f"{nombre.capitalize()}: {media:.1f}/20")
```

---

## Métodos útiles

```python
config = {"host": "localhost", "puerto": 5432, "nombre_bd": "campfire"}

# Lista de claves
print(list(config.keys()))    # ["host", "puerto", "nombre_bd"]

# Lista de valores
print(list(config.values()))  # ["localhost", 5432, "campfire"]

# Número de entradas
print(len(config))   # 3

# Fusionar dos diccionarios (Python 3.9+)
valores_por_defecto = {"puerto": 5432, "timeout": 30}
personalizado = {"host": "prod-server", "puerto": 3306}
fusionado = valores_por_defecto | personalizado   # personalizado sobreescribe los duplicados
print(fusionado)   # {"puerto": 3306, "timeout": 30, "host": "prod-server"}
```

---

## Ejemplo completo: un pequeño inventario

```python
inventario = {
    "manzanas": {"cantidad": 50, "precio_unitario": 0.30},
    "plátanos": {"cantidad": 30, "precio_unitario": 0.20},
    "cerezas": {"cantidad": 200, "precio_unitario": 0.05},
}

print("=== Inventario ===")
valor_total = 0

for producto, detalles in inventario.items():
    valor = detalles["cantidad"] * detalles["precio_unitario"]
    valor_total += valor
    print(f"  {producto.capitalize()}: {detalles['cantidad']} unidades → {valor:.2f} €")

print(f"Valor total del stock: {valor_total:.2f} €")
```

!!! note "A recordar"
    - Un diccionario asocia **claves** a **valores**: `{clave: valor}`
    - Se accede a los valores por su clave: `d["clave"]`
    - `.get("clave")` evita los KeyError si la clave está ausente
    - `del d["clave"]` o `.pop("clave")` para eliminar
    - `.items()` para recorrer los pares clave/valor
    - Los diccionarios pueden estar anidados
