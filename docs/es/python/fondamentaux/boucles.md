# Bucles

!!! tip "Objetivo"
    Al final de esta lección, sabrás usar los bucles `for` y `while` para repetir acciones automáticamente, sin reescribir el mismo código varias veces.

## ¿Por qué los bucles?

Imagina que quieres mostrar los números del 1 al 100. Sin bucle, escribirías 100 líneas `print()`. Con un bucle, lo escribes una sola vez.

Los bucles permiten **repetir un bloque de código** un número determinado de veces, o mientras una condición sea verdadera.

---

## El bucle `for`

El bucle `for` es ideal cuando sabes de antemano cuántas veces quieres repetir.

### Recorrer una lista

```python
frutas = ["manzana", "plátano", "cereza"]

for fruta in frutas:
    print(fruta)

# Muestra:
# manzana
# plátano
# cereza
```

En cada vuelta del bucle, la variable `fruta` toma el valor del siguiente elemento de la lista.

### Repetir N veces con `range()`

`range(n)` genera una secuencia de números de `0` a `n-1`:

```python
for i in range(5):
    print(i)

# Muestra: 0, 1, 2, 3, 4
```

Para empezar desde 1:

```python
for i in range(1, 6):
    print(i)

# Muestra: 1, 2, 3, 4, 5
```

Para contar de 2 en 2:

```python
for i in range(0, 11, 2):
    print(i)

# Muestra: 0, 2, 4, 6, 8, 10
```

### Recorrer una cadena de caracteres

```python
palabra = "Python"

for letra in palabra:
    print(letra)

# Muestra: P, y, t, h, o, n (una letra por línea)
```

---

## El bucle `while`

El bucle `while` repite mientras una condición sea verdadera. Es útil cuando no sabes de antemano cuántas vueltas serán necesarias.

```python
contador = 0

while contador < 5:
    print(f"Vuelta número {contador}")
    contador += 1   # ¡muy importante: incrementamos el contador!

# Muestra: Vuelta número 0, 1, 2, 3, 4
```

!!! warning "El riesgo del bucle infinito"
    Si la condición del `while` nunca se vuelve falsa, el programa se ejecuta indefinidamente. Es un **bucle infinito** — un error clásico.

    ```python
    # ❌ Bucle infinito — ¡no lo intentes!
    contador = 0
    while contador < 5:
        print("¡Socorro!")
        # olvidamos incrementar contador → siempre se queda en 0

    # ✅ Versión correcta
    while contador < 5:
        print("Vuelta ok")
        contador += 1   # la condición se volverá falsa cuando contador == 5
    ```

    Si te encuentras en un bucle infinito, pulsa `Ctrl+C` en la terminal para detener el programa.

---

## `break` y `continue`

### `break` — salir de un bucle

```python
# Buscar un número en una lista
numeros = [4, 7, 2, 9, 1, 5]

for numero in numeros:
    if numero == 9:
        print("¡Encontrado!")
        break   # salimos del bucle inmediatamente
    print(f"Todavía no... ({numero})")

# Muestra:
# Todavía no... (4)
# Todavía no... (7)
# Todavía no... (2)
# ¡Encontrado!
```

### `continue` — pasar a la siguiente vuelta

```python
# Mostrar solo los números pares
for i in range(1, 11):
    if i % 2 != 0:
        continue    # saltamos los impares
    print(i)

# Muestra: 2, 4, 6, 8, 10
```

---

## Ejemplo concreto: calcular la suma de una lista

```python
gastos = [12.50, 8.00, 45.99, 3.20, 21.75]
total = 0

for gasto in gastos:
    total += gasto

print(f"Total de gastos: {total:.2f} €")
# Muestra: Total de gastos: 91.44 €
```

## Ejemplo concreto: adivinar un número

```python
numero_secreto = 42
intento = 0

# En un programa real, pediríamos al usuario que introduzca el número
# Aquí lo simulamos con una variable
mis_intentos = [10, 50, 42]

for ensayo in mis_intentos:
    intento += 1
    if ensayo < numero_secreto:
        print(f"Intento {intento}: {ensayo} → demasiado pequeño")
    elif ensayo > numero_secreto:
        print(f"Intento {intento}: {ensayo} → demasiado grande")
    else:
        print(f"Intento {intento}: {ensayo} → ¡Encontrado en {intento} intentos!")
        break
```

!!! note "A recordar"
    - `for x in coleccion` recorre cada elemento de una colección
    - `range(n)` genera los números del 0 al n-1
    - `while condicion` repite mientras la condición sea verdadera
    - `break` sale inmediatamente del bucle
    - `continue` salta a la siguiente vuelta
    - ¡Asegúrate siempre de que un bucle `while` pueda terminar!
