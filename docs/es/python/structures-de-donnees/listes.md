# Listas

!!! tip "Objetivo"
    Al final de esta lección, sabrás crear y manipular listas Python: añadir, eliminar, ordenar y recorrer elementos.

## ¿Qué es una lista?

Una lista es una **colección ordenada de elementos**. Imagina una lista de la compra, una playlist, un ranking de puntuaciones — eso es lo que representa una lista en Python.

```python
compra = ["leche", "pan", "huevos", "queso"]
puntuaciones = [150, 230, 89, 312, 45]
vacia = []   # una lista puede estar vacía
```

Una lista puede contener cualquier tipo de dato, incluso mezclados:

```python
mezcla = ["Alicia", 28, True, 3.14]
```

---

## Acceder a los elementos

Los elementos de una lista están numerados a partir de **0** (no de 1).

```python
frutas = ["manzana", "plátano", "cereza", "dátil"]
#           [0]        [1]        [2]      [3]

print(frutas[0])   # manzana
print(frutas[2])   # cereza
print(frutas[-1])  # dátil — el último elemento
print(frutas[-2])  # cereza — el penúltimo
```

!!! warning "IndexError"
    Si pides un índice que no existe, Python genera un error:

    ```python
    frutas = ["manzana", "plátano"]
    print(frutas[5])   # ❌ IndexError: list index out of range
    ```

---

## Modificar una lista

### Añadir elementos

```python
compra = ["leche", "pan"]

compra.append("mantequilla")      # añade al final
print(compra)   # ["leche", "pan", "mantequilla"]

compra.insert(1, "café")     # inserta en la posición 1
print(compra)   # ["leche", "café", "pan", "mantequilla"]
```

### Eliminar elementos

```python
frutas = ["manzana", "plátano", "cereza", "plátano"]

frutas.remove("plátano")   # elimina la primera ocurrencia
print(frutas)   # ["manzana", "cereza", "plátano"]

del frutas[0]             # elimina el elemento en el índice 0
print(frutas)   # ["cereza", "plátano"]

ultimo = frutas.pop()    # elimina Y devuelve el último elemento
print(ultimo)  # plátano
print(frutas)   # ["cereza"]
```

### Modificar un elemento

```python
compra = ["leche", "pan", "huevos"]
compra[1] = "baguette"   # reemplaza "pan" por "baguette"
print(compra)   # ["leche", "baguette", "huevos"]
```

---

## Información sobre una lista

```python
notas = [14, 17, 11, 19, 13, 15]

print(len(notas))    # 6 — número de elementos
print(min(notas))    # 11 — valor mínimo
print(max(notas))    # 19 — valor máximo
print(sum(notas))    # 89 — suma de todos los elementos

media = sum(notas) / len(notas)
print(f"Media: {media:.1f}")   # Media: 14.8
```

### Verificar si un elemento está en la lista

```python
compra = ["leche", "pan", "huevos"]

if "leche" in compra:
    print("La leche está en la lista.")

if "mantequilla" not in compra:
    print("¡Olvidamos la mantequilla!")
```

---

## Ordenar una lista

```python
puntuaciones = [150, 230, 89, 312, 45]

# Ordenar en su lugar (modifica la lista)
puntuaciones.sort()
print(puntuaciones)   # [45, 89, 150, 230, 312]

# Orden inverso
puntuaciones.sort(reverse=True)
print(puntuaciones)   # [312, 230, 150, 89, 45]

# Crear una versión ordenada sin modificar la original
nombres = ["Carlos", "Alicia", "Roberto"]
nombres_ordenados = sorted(nombres)
print(nombres)            # ["Carlos", "Alicia", "Roberto"] — sin cambios
print(nombres_ordenados)  # ["Alicia", "Carlos", "Roberto"]
```

---

## Rebanadas (slicing)

El slicing permite extraer una porción de una lista:

```python
frutas = ["manzana", "plátano", "cereza", "dátil", "higo"]
#           [0]        [1]        [2]      [3]      [4]

print(frutas[1:3])   # ["plátano", "cereza"] — índice 1 incluido, 3 excluido
print(frutas[:2])    # ["manzana", "plátano"] — del inicio al índice 2 (excluido)
print(frutas[3:])    # ["dátil", "higo"] — del índice 3 hasta el final
print(frutas[::2])   # ["manzana", "cereza", "higo"] — un elemento de cada dos
```

---

## Recorrer una lista

```python
nombres = ["Alicia", "Roberto", "Carlos"]

# Recorrer los elementos
for nombre in nombres:
    print(f"¡Hola, {nombre}!")

# Recorrer con el índice
for i, nombre in enumerate(nombres):
    print(f"{i + 1}. {nombre}")
# Muestra:
# 1. Alicia
# 2. Roberto
# 3. Carlos
```

---

## Las listas por comprensión

Una forma elegante de crear listas:

```python
# Sin comprensión
cuadrados = []
for i in range(1, 6):
    cuadrados.append(i ** 2)

# Con comprensión (más pythónico)
cuadrados = [i ** 2 for i in range(1, 6)]
print(cuadrados)   # [1, 4, 9, 16, 25]

# Con un filtro
pares = [i for i in range(20) if i % 2 == 0]
print(pares)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

!!! note "A recordar"
    - Una lista es una colección ordenada entre corchetes `[]`
    - Los índices empiezan en 0; `-1` accede al último elemento
    - `append()` añade al final, `insert()` en una posición específica
    - `remove()` elimina por valor, `del` y `pop()` por índice
    - `len()`, `min()`, `max()`, `sum()` para estadísticas
    - `sort()` ordena en su lugar, `sorted()` devuelve una nueva lista
    - El slicing `[inicio:fin]` extrae una porción de lista
