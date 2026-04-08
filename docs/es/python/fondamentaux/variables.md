# Variables y tipos de datos

!!! tip "Objetivo"
    Al final de esta lección, sabrás crear variables, entender los diferentes tipos de datos en Python y realizar operaciones básicas.

## ¿Qué es una variable?

Una variable es una **caja con etiqueta**. Guardas un valor dentro, le das un nombre y puedes recuperarlo más tarde.

```python
# Creamos una variable "nombre" que contiene el valor "Alicia"
nombre = "Alicia"

# Podemos usarla en cualquier lugar después
print(nombre)       # Muestra: Alicia
print("Hola, " + nombre + " !")  # Muestra: Hola, Alicia !
```

El signo `=` no significa "es igual a" en sentido matemático — significa **"asigna el valor de la derecha a la variable de la izquierda"**.

---

## Los tipos de datos principales

Python reconoce automáticamente el tipo de un valor. No hace falta especificarlo.

### Los números enteros (`int`)

```python
edad = 28
anio_nacimiento = 1996
numero_de_gatos = 3

print(edad + 10)    # 38
print(anio_nacimiento + edad)  # 2024
```

### Los números decimales (`float`)

```python
precio = 4.99
temperatura = -3.5
pi = 3.14159

print(precio * 2)    # 9.98
```

### Las cadenas de caracteres (`str`)

Una cadena es texto. Siempre está rodeada de comillas simples `'...'` o dobles `"..."`.

```python
ciudad = "Madrid"
mensaje = '¡Bienvenido a bordo!'
frase_larga = "Python es un lenguaje de programación muy versátil."

print(len(ciudad))    # 6 — longitud de la cadena
print(ciudad.upper()) # MADRID — todo en mayúsculas
print(ciudad.lower()) # madrid — todo en minúsculas
```

### Los booleanos (`bool`)

Un booleano solo puede valer dos cosas: `True` (verdadero) o `False` (falso).

```python
es_mayor = True
tiene_perro = False

print(es_mayor)   # True
```

---

## Operaciones comunes

### Con números

```python
a = 10
b = 3

print(a + b)   # 13 — suma
print(a - b)   # 7  — resta
print(a * b)   # 30 — multiplicación
print(a / b)   # 3.333... — división (siempre un float)
print(a // b)  # 3  — división entera (sin decimales)
print(a % b)   # 1  — módulo (resto de la división)
print(a ** b)  # 1000 — potencia (10³)
```

### Con cadenas

```python
nombre = "Alicia"
apellido = "García"

# Concatenación (unir dos cadenas)
nombre_completo = nombre + " " + apellido
print(nombre_completo)   # Alicia García

# Repetición
print("ja" * 3)      # jajaja

# f-strings — la forma moderna de insertar variables en texto
edad = 28
mensaje = f"Hola, me llamo {nombre} y tengo {edad} años."
print(mensaje)       # Hola, me llamo Alicia y tengo 28 años.
```

!!! tip "Los f-strings son tus amigos"
    Los **f-strings** (cadenas con prefijo `f`) son el método recomendado para construir texto con variables. Simplemente pon tus variables entre `{}` en la cadena.

---

## Conocer el tipo de una variable

```python
edad = 28
precio = 4.99
ciudad = "Lyon"
activo = True

print(type(edad))    # <class 'int'>
print(type(precio))   # <class 'float'>
print(type(ciudad))  # <class 'str'>
print(type(activo))  # <class 'bool'>
```

---

## Modificar una variable

Una variable puede cambiar de valor durante el programa:

```python
puntuacion = 0
print(puntuacion)   # 0

puntuacion = puntuacion + 10   # añadimos 10 a la puntuación actual
print(puntuacion)   # 10

puntuacion += 5     # atajo para puntuacion = puntuacion + 5
print(puntuacion)   # 15
```

!!! warning "Nombres de variables"
    Los nombres de variables tienen reglas:
    - Empieza por una letra o `_` (no por un número)
    - Contiene solo letras, números y `_`
    - Sin caracteres especiales (sin acentos, sin espacios)
    - No uses palabras clave reservadas de Python (`for`, `if`, `class`...)

    ```python
    edad_usuario = 25    # ✅ válido
    2do_intento = "no"   # ❌ empieza por un número
    mi nombre = "Alicia" # ❌ contiene un espacio
    ```

    Por convención, se usa `snake_case` en Python: palabras en minúsculas separadas por guiones bajos.

!!! note "A recordar"
    - Una variable almacena un valor y tiene un nombre
    - Los 4 tipos básicos: `int`, `float`, `str`, `bool`
    - Los f-strings permiten insertar variables en texto: `f"Hola {nombre}"`
    - `type()` permite conocer el tipo de un valor
    - Convención de nomenclatura: `snake_case`
