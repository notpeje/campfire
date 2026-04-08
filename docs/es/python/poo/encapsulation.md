# Encapsulación

!!! tip "Objetivo"
    Al final de esta lección, sabrás proteger los datos internos de un objeto, controlar su acceso mediante propiedades y entender las convenciones de visibilidad en Python.

## ¿Qué es la encapsulación?

La **encapsulación** consiste en **ocultar los detalles internos** de un objeto y exponer solo lo necesario. Es como una cafetera: pulsas un botón (interfaz pública) sin preocuparte de los mecanismos internos (detalles ocultos).

Sin encapsulación, cualquier parte del código puede modificar directamente los datos de un objeto, lo que puede llevar a estados incoherentes.

---

## El problema sin encapsulación

```python
class CuentaBancaria:
    def __init__(self, titular, saldo):
        self.titular = titular
        self.saldo = saldo

cuenta = CuentaBancaria("Alicia", 1000)

# Nada impide hacer esto:
cuenta.saldo = -99999   # ❌ Un saldo negativo sin retirada... ¡incoherente!
print(cuenta.saldo)     # -99999
```

---

## Las convenciones de visibilidad en Python

Python no bloquea realmente el acceso a los atributos (al contrario que Java o C++), pero usa **convenciones de nomenclatura** para indicar la visibilidad deseada.

### Atributo público

```python
self.nombre = "Alicia"   # accesible en todas partes, sin restricción
```

### Atributo "protegido" — un guion bajo `_`

```python
self._saldo = 1000   # convención: "uso interno, no modificar directamente"
```

Un solo guion bajo es una **convención** — Python no impide el acceso, pero es una señal para los desarrolladores.

### Atributo "privado" — dos guiones bajos `__`

```python
self.__saldo = 1000   # Python aplica name mangling
```

Con dos guiones bajos, Python renombra el atributo internamente (`_CuentaBancaria__saldo`), haciendo el acceso directo difícil (pero no imposible).

---

## Las propiedades con `@property`

La forma pythónica de controlar el acceso a los atributos: las **propiedades**. Permiten acceder a un atributo como si fuera público, mientras se ejecuta código en segundo plano.

```python
class CuentaBancaria:
    def __init__(self, titular, saldo_inicial=0):
        self.titular = titular
        self._saldo = saldo_inicial   # atributo "protegido"

    @property
    def saldo(self):
        """Getter — devuelve el saldo."""
        return self._saldo

    @saldo.setter
    def saldo(self, nuevo_saldo):
        """Setter — valida antes de modificar."""
        if nuevo_saldo < 0:
            raise ValueError("El saldo no puede ser negativo.")
        self._saldo = nuevo_saldo

    def depositar(self, importe):
        if importe <= 0:
            raise ValueError("El importe debe ser positivo.")
        self._saldo += importe
        print(f"Depósito de {importe:.2f} €. Nuevo saldo: {self._saldo:.2f} €")

    def retirar(self, importe):
        if importe <= 0:
            raise ValueError("El importe debe ser positivo.")
        if importe > self._saldo:
            raise ValueError("Saldo insuficiente.")
        self._saldo -= importe
        print(f"Retirada de {importe:.2f} €. Nuevo saldo: {self._saldo:.2f} €")

    def __str__(self):
        return f"Cuenta de {self.titular} — saldo: {self._saldo:.2f} €"


# Uso
cuenta = CuentaBancaria("Alicia", 1000)

# Acceso como un atributo normal (pasa por el getter)
print(cuenta.saldo)   # 1000

# Modificación controlada (pasa por el setter)
cuenta.saldo = 500    # ✅ válido
print(cuenta.saldo)   # 500

try:
    cuenta.saldo = -100   # ❌ ValueError
except ValueError as e:
    print(f"Error: {e}")

cuenta.depositar(250)
cuenta.retirar(100)
```

---

## Propiedad de solo lectura

```python
class Circulo:
    def __init__(self, radio):
        self._radio = radio

    @property
    def radio(self):
        return self._radio

    @radio.setter
    def radio(self, valor):
        if valor <= 0:
            raise ValueError("El radio debe ser positivo.")
        self._radio = valor

    @property
    def area(self):
        """Propiedad calculada — sin setter."""
        import math
        return round(math.pi * self._radio ** 2, 2)

    @property
    def perimetro(self):
        import math
        return round(2 * math.pi * self._radio, 2)


c = Circulo(5)
print(c.radio)      # 5
print(c.area)       # 78.54
print(c.perimetro)  # 31.42

c.radio = 10
print(c.area)       # 314.16 — recalculada automáticamente

# c.area = 100    # ❌ AttributeError — no hay setter para area
```

`area` y `perimetro` son propiedades **de solo lectura** — no tienen setter.

---

## Métodos privados

También se pueden "privatizar" los métodos:

```python
class GestionContrasena:
    def __init__(self, contrasena):
        self._hash = self.__hashear(contrasena)   # método privado

    def __hashear(self, contrasena):
        """Método interno — no debería llamarse desde fuera."""
        # Simulación simplificada de un hash
        return sum(ord(c) for c in contrasena)

    def verificar(self, intento):
        return self.__hashear(intento) == self._hash


gestor = GestionContrasena("mi_super_contrasena")
print(gestor.verificar("contrasena_mala"))        # False
print(gestor.verificar("mi_super_contrasena"))    # True
# gestor.__hashear("test")   # ❌ AttributeError
```

---

## Resumen de las convenciones

```python
class Ejemplo:
    def __init__(self):
        self.publico = "accesible en todas partes"
        self._protegido = "convención: uso interno"
        self.__privado = "name mangling — difícil de acceder"

    def metodo_publico(self):
        pass

    def _metodo_interno(self):
        pass

    def __metodo_privado(self):
        pass
```

| Convención | Significado |
|---|---|
| `atributo` | Público — accesible desde cualquier lugar |
| `_atributo` | Protegido — convención, uso interno |
| `__atributo` | Privado — name mangling, acceso difícil |
| `@property` | Getter controlado |
| `@attr.setter` | Setter con validación |

---

!!! warning "Python confía en los desarrolladores"
    Python no prohíbe realmente el acceso a los atributos privados. Los guiones bajos son **convenciones** y una señal de buena fe. La filosofía de Python: "todos somos adultos responsables".

    Si ves `_atributo` en un código, respeta la convención y no lo toques directamente desde fuera de la clase.

!!! note "A recordar"
    - La encapsulación protege los datos internos de un objeto
    - `_attr`: convención "protegido", uso interno
    - `__attr`: name mangling, "privado" en la práctica
    - `@property` crea un getter — acceso como un atributo
    - `@attr.setter` crea un setter — valida antes de modificar
    - Una propiedad sin setter es de solo lectura
    - Python confía en las convenciones en lugar de restricciones estrictas
