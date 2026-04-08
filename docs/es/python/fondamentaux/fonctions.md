# Funciones

!!! tip "Objetivo"
    Al final de esta lección, sabrás crear tus propias funciones para organizar el código, evitar repeticiones y hacer tu programa más legible y mantenible.

## ¿Por qué las funciones?

Imagina un programa que calcula varias veces el área de un rectángulo. Sin función, reescribes la misma fórmula cada vez. Si cometes un error, debes corregirlo en todas partes.

Con una función, escribes la lógica **una sola vez** y la llamas tantas veces como quieras.

---

## Definir una función

```python
def decir_hola():
    print("¡Hola!")
    print("¿Cómo estás?")
```

- `def` significa "definir una función"
- `decir_hola` es el nombre de la función (mismas reglas que las variables)
- `()` contiene los parámetros (aquí, ninguno)
- `:` y la indentación delimitan el cuerpo de la función

**Definir una función no la ejecuta.** Para ejecutarla, hay que **llamarla**:

```python
decir_hola()   # Muestra: ¡Hola! \n ¿Cómo estás?
decir_hola()   # Podemos llamarla tantas veces como queramos
```

---

## Los parámetros

Los parámetros permiten pasar información a la función:

```python
def saludar(nombre):
    print(f"¡Hola, {nombre}!")

saludar("Alicia")   # Muestra: ¡Hola, Alicia!
saludar("Roberto")  # Muestra: ¡Hola, Roberto!
```

### Varios parámetros

```python
def calcular_area(largo, ancho):
    area = largo * ancho
    print(f"Área: {area} m²")

calcular_area(5, 3)    # Área: 15 m²
calcular_area(10, 2.5) # Área: 25.0 m²
```

### Parámetros con valor por defecto

```python
def saludar(nombre, idioma="es"):
    if idioma == "es":
        print(f"¡Hola, {nombre}!")
    elif idioma == "en":
        print(f"Hello, {nombre}!")
    elif idioma == "fr":
        print(f"Bonjour, {nombre}!")

saludar("Alicia")          # ¡Hola, Alicia! (valor por defecto: "es")
saludar("Bob", "en")       # Hello, Bob!
saludar("Pierre", "fr")    # Bonjour, Pierre!
```

---

## El valor de retorno (`return`)

Una función puede **devolver** un resultado que luego podemos usar:

```python
def calcular_area(largo, ancho):
    area = largo * ancho
    return area   # devuelve el valor en lugar de mostrarlo

# Recuperamos el resultado en una variable
mi_area = calcular_area(5, 3)
print(f"El área es {mi_area} m²")

# O lo usamos directamente en una expresión
if calcular_area(4, 4) > 20:
    print("¡Habitación grande!")
```

!!! tip "print() vs return"
    `print()` muestra algo en pantalla para el humano.
    `return` devuelve un valor al código que llamó a la función.

    En general, prefiere `return` — tu código será más reutilizable.

    ```python
    # ❌ Menos reutilizable — muestra pero no devuelve nada
    def doblar(n):
        print(n * 2)

    # ✅ Más reutilizable — podemos usar el resultado
    def doblar(n):
        return n * 2

    resultado = doblar(5)
    print(resultado)           # 10
    print(doblar(3) + 1)       # 7
    ```

---

## El alcance de las variables

Las variables creadas **dentro** de una función solo existen en esa función:

```python
def calcular():
    resultado = 42   # variable local
    return resultado

# print(resultado)   # ❌ NameError — "resultado" no existe aquí
valor = calcular()
print(valor)       # ✅ 42
```

---

## Ejemplo completo

```python
def calcular_precio_iva(precio_sin_iva, tasa_iva=21):
    """Calcula el precio con IVA a partir del precio sin IVA y la tasa."""
    coeficiente = 1 + tasa_iva / 100
    return round(precio_sin_iva * coeficiente, 2)

def mostrar_factura(articulos):
    """Muestra una factura simple con el total con IVA."""
    print("=== FACTURA ===")
    total = 0
    for nombre, precio_sin_iva in articulos:
        precio_con_iva = calcular_precio_iva(precio_sin_iva)
        print(f"  {nombre}: {precio_sin_iva:.2f} € sin IVA → {precio_con_iva:.2f} € con IVA")
        total += precio_con_iva
    print(f"  TOTAL: {total:.2f} € con IVA")
    print("===============")

# Lista de artículos (nombre, precio sin IVA)
mis_compras = [
    ("Libro Python", 25.00),
    ("Teclado", 79.99),
    ("Ratón", 34.50),
]

mostrar_factura(mis_compras)
```

Los **docstrings** (los textos entre `"""`) sirven para documentar las funciones. Es una buena práctica.

---

!!! note "A recordar"
    - `def nombre():` define una función
    - Los parámetros permiten pasar datos a la función
    - Los parámetros con valor por defecto son opcionales al llamar
    - `return` devuelve un resultado
    - Las variables locales solo existen en la función donde se crean
    - Prefiere `return` a `print()` para funciones reutilizables
