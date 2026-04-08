# Condiciones

!!! tip "Objetivo"
    Al final de esta lección, sabrás escribir programas que toman decisiones según condiciones: hacer una cosa si una condición es verdadera, otra en caso contrario.

## ¿Por qué las condiciones?

Un programa que siempre hace lo mismo es limitado. Las condiciones permiten adaptar el comportamiento según la situación.

Ejemplo: una app que muestra "¡Buenas noches!" después de las 22h y "¡Buenos días!" antes. Sin condiciones, imposible.

---

## La estructura `if`

```python
edad = 20

if edad >= 18:
    print("Eres mayor de edad.")
```

**Cómo se lee:** "Si `edad` es mayor o igual a 18, entonces muestra 'Eres mayor de edad.'"

Dos cosas importantes a tener en cuenta:
1. La condición termina con `:` (dos puntos)
2. El código a ejecutar está **indentado** — desplazado 4 espacios a la derecha

!!! warning "La indentación es obligatoria en Python"
    Python usa la indentación (los espacios al principio de la línea) para delimitar los bloques de código. Si olvidas los espacios, Python generará un error.

    ```python
    if edad >= 18:
    print("¡Error!")      # ❌ IndentationError
    
    if edad >= 18:
        print("Correcto.")  # ✅
    ```

---

## `if` / `else`

¿Y si la condición es falsa? Ahí es donde entra `else`:

```python
edad = 15

if edad >= 18:
    print("Eres mayor de edad.")
else:
    print("Eres menor de edad.")
```

`else` se ejecuta cuando la condición del `if` es falsa. No tiene condición propia — es el "si no" del programa.

---

## `if` / `elif` / `else`

Para probar varias condiciones en cascada, se usa `elif` (contracción de "else if"):

```python
nota = 14

if nota >= 16:
    print("¡Sobresaliente!")
elif nota >= 12:
    print("Notable.")
elif nota >= 10:
    print("Aprobado.")
else:
    print("Insuficiente.")
```

Python prueba las condiciones de arriba a abajo y se detiene en la primera que es verdadera.

---

## Los operadores de comparación

| Operador | Significado | Ejemplo |
|---|---|---|
| `==` | Igual a | `edad == 18` |
| `!=` | Distinto de | `ciudad != "Madrid"` |
| `>` | Estrictamente mayor | `puntuacion > 100` |
| `<` | Estrictamente menor | `temperatura < 0` |
| `>=` | Mayor o igual | `edad >= 18` |
| `<=` | Menor o igual | `precio <= 50` |

!!! warning "= vs =="
    `=` sirve para **asignar** un valor a una variable.
    `==` sirve para **comparar** dos valores.

    ```python
    edad = 18       # asigna 18 a la variable edad
    edad == 18      # compara edad con 18 → True
    ```

    ¡Confundir los dos es un error muy común entre principiantes!

---

## Los operadores lógicos

Se pueden combinar varias condiciones con `and`, `or` y `not`:

```python
edad = 25
tiene_entrada = True

# AND — las dos condiciones deben ser verdaderas
if edad >= 18 and tiene_entrada:
    print("Entrada autorizada.")

# OR — al menos una condición debe ser verdadera
hora = 8
if hora < 7 or hora > 22:
    print("La tienda está cerrada.")

# NOT — invierte la condición
esta_cerrada = False
if not esta_cerrada:
    print("La tienda está abierta.")
```

---

## Ejemplo completo

```python
# Simular una máquina expendedora de bebidas
saldo = 2.50
precio_cafe = 1.20
precio_agua = 0.50

bebida = "café"  # lo que el usuario elige

if bebida == "café":
    if saldo >= precio_cafe:
        cambio = saldo - precio_cafe
        print(f"Aquí tiene su café. Cambio: {cambio:.2f} €")
    else:
        print(f"Saldo insuficiente. Faltan {precio_cafe - saldo:.2f} €")
elif bebida == "agua":
    if saldo >= precio_agua:
        cambio = saldo - precio_agua
        print(f"Aquí tiene su agua. Cambio: {cambio:.2f} €")
    else:
        print(f"Saldo insuficiente.")
else:
    print("Bebida no disponible.")
```

!!! note "A recordar"
    - `if` prueba una condición; el bloque indentado se ejecuta si es verdadera
    - `else` gestiona el caso contrario
    - `elif` permite probar varias condiciones en cascada
    - Operadores de comparación: `==`, `!=`, `>`, `<`, `>=`, `<=`
    - Operadores lógicos: `and`, `or`, `not`
    - La indentación (4 espacios) es **obligatoria** para delimitar los bloques
