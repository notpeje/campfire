# Tuplas y Sets

!!! tip "Objetivo"
    Al final de esta lección, sabrás usar las tuplas (secuencias inmutables) y los sets (conjuntos únicos) — dos estructuras de datos complementarias a las listas y diccionarios.

---

## Las Tuplas

### ¿Qué es una tupla?

Una **tupla** es una secuencia ordenada de elementos, como una lista, pero **inmutable**: una vez creada, no se puede modificar.

```python
coordenadas = (48.8566, 2.3522)   # latitud, longitud de París
colores_primarios = ("rojo", "verde", "azul")
punto = (10, 20)
```

Las tuplas se escriben con **paréntesis** (o incluso sin ellos).

### Acceder a los elementos

Como con las listas, se usan los índices:

```python
colores = ("rojo", "verde", "azul")

print(colores[0])   # rojo
print(colores[-1])  # azul
print(len(colores)) # 3
```

### ¿Por qué usar una tupla en lugar de una lista?

La **inmutabilidad** es una ventaja en ciertos casos:

```python
# ❌ Intento de modificar una tupla
punto = (10, 20)
punto[0] = 99   # TypeError: 'tuple' object does not support item assignment

# ✅ Se puede leer pero no modificar
x, y = punto   # desempaquetado (unpacking)
print(f"x = {x}, y = {y}")   # x = 10, y = 20
```

**Casos de uso de las tuplas:**

- Coordenadas geográficas (no cambian)
- Claves de diccionario (las listas no pueden servir de claves, las tuplas sí)
- Devolver varios valores desde una función
- Datos que no deben ser modificados accidentalmente

### Devolver varios valores de una función

```python
def calcular_estadisticas(notas):
    return min(notas), max(notas), sum(notas) / len(notas)

minimo, maximo, media = calcular_estadisticas([14, 17, 11, 19, 13])
print(f"Mín: {minimo}, Máx: {maximo}, Media: {media:.1f}")
# Mín: 11, Máx: 19, Media: 14.8
```

### Tupla como clave de diccionario

```python
# Las tuplas pueden servir como claves de diccionario
distancias = {
    ("Madrid", "Barcelona"): 620,
    ("Madrid", "Sevilla"): 530,
    ("Barcelona", "Valencia"): 350,
}

print(distancias[("Madrid", "Barcelona")])   # 620
```

---

## Los Sets

### ¿Qué es un set?

Un **set** (conjunto) es una colección **no ordenada** de elementos **únicos**. Es imposible tener duplicados.

```python
frutas = {"manzana", "plátano", "cereza", "plátano", "manzana"}
print(frutas)   # {"manzana", "plátano", "cereza"} — los duplicados se eliminan
```

!!! warning "Atención al orden"
    Un set no tiene un orden definido. No puedes acceder a sus elementos por un índice. Si el orden importa, usa una lista.

### Crear un set

```python
# Desde llaves
etiquetas = {"python", "dev", "programacion"}

# Desde una lista (elimina los duplicados automáticamente)
numeros = [1, 2, 2, 3, 3, 3, 4]
unicos = set(numeros)
print(unicos)   # {1, 2, 3, 4}

# Set vacío (¡atención: {} crea un diccionario vacío, no un set!)
set_vacio = set()
```

### Operaciones con sets

```python
a = {"python", "java", "javascript"}
b = {"javascript", "rust", "go", "python"}

# Unión — todos los elementos de los dos sets
print(a | b)   # {"python", "java", "javascript", "rust", "go"}

# Intersección — elementos presentes en ambos
print(a & b)   # {"python", "javascript"}

# Diferencia — elementos de a ausentes en b
print(a - b)   # {"java"}

# Diferencia simétrica — elementos presentes en uno U otro, pero no en ambos
print(a ^ b)   # {"java", "rust", "go"}
```

### Añadir y eliminar elementos

```python
lenguajes = {"python", "java"}

lenguajes.add("rust")          # añadir un elemento
lenguajes.discard("java")      # eliminar (sin error si está ausente)
lenguajes.remove("python")     # eliminar (error si está ausente)

print(lenguajes)   # {"rust"}
```

### Verificar la pertenencia

```python
autorizados = {"Alicia", "Roberto", "Carlos"}

usuario = "Alicia"
if usuario in autorizados:
    print(f"{usuario} tiene acceso.")
else:
    print("Acceso denegado.")
```

La verificación `in` es mucho más rápida en un set que en una lista — muy útil para colecciones grandes.

---

## ¿Cuándo usar qué?

| Estructura | Ordenada | Modificable | Duplicados | Casos de uso |
|---|---|---|---|---|
| `list` | Sí | Sí | Sí | Secuencia general |
| `tuple` | Sí | No | Sí | Datos fijos, retorno múltiple |
| `set` | No | Sí | No | Unicidad, operaciones de conjuntos |
| `dict` | Sí* | Sí | Claves no | Asociaciones clave/valor |

*Los diccionarios preservan el orden de inserción desde Python 3.7.

---

## Ejemplo concreto: encontrar las etiquetas comunes

```python
# Dos artículos de blog con sus etiquetas
articulo1_tags = {"python", "programacion", "principiante", "tutorial"}
articulo2_tags = {"python", "data-science", "pandas", "principiante"}

# Etiquetas en común
comunes = articulo1_tags & articulo2_tags
print(f"Etiquetas comunes: {comunes}")   # {"python", "principiante"}

# Todas las etiquetas únicas
todas = articulo1_tags | articulo2_tags
print(f"Todas las etiquetas: {todas}")

# Etiquetas exclusivas del artículo 1
exclusivas = articulo1_tags - articulo2_tags
print(f"Etiquetas exclusivas del artículo 1: {exclusivas}")   # {"programacion", "tutorial"}
```

!!! note "A recordar"
    - **Tupla**: secuencia ordenada e inmutable, entre `()`
    - **Set**: colección no ordenada sin duplicados, entre `{}`
    - La tupla es útil para datos fijos y el retorno múltiple de funciones
    - El set es útil para la unicidad y las operaciones de conjuntos (`|`, `&`, `-`)
    - `set()` sobre una lista elimina los duplicados automáticamente
