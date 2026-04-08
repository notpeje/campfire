# Herencia

!!! tip "Objetivo"
    Al final de esta lección, sabrás crear clases que heredan de otras clases, reutilizar y especializar comportamientos, y entender la jerarquía de clases.

## ¿Qué es la herencia?

La herencia permite crear una nueva clase **basada en una clase existente**. La nueva clase (clase hija) hereda automáticamente todos los atributos y métodos de la clase padre, y puede completarlos o modificarlos.

Es el principio del "es un": un `Perro` **es un** `Animal`. Un `CocheEléctrico` **es un** `Coche`.

---

## Una clase padre simple

Empecemos con una clase `Animal` que representa características comunes:

```python
class Animal:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    def comer(self):
        print(f"{self.nombre} come.")

    def dormir(self):
        print(f"{self.nombre} duerme.")

    def __str__(self):
        return f"{self.nombre} ({self.edad} años)"
```

---

## Crear una clase hija

```python
class Perro(Animal):   # Perro hereda de Animal
    def __init__(self, nombre, edad, raza):
        super().__init__(nombre, edad)   # llama al __init__ del padre
        self.raza = raza             # atributo específico del Perro

    def ladrar(self):
        print(f"{self.nombre}: ¡Guau!")

    def __str__(self):
        return f"{self.nombre} — {self.raza} ({self.edad} años)"


class Gato(Animal):
    def __init__(self, nombre, edad, color):
        super().__init__(nombre, edad)
        self.color = color

    def maullar(self):
        print(f"{self.nombre}: ¡Miau!")

    def ronronear(self):
        print(f"{self.nombre} ronronea...")
```

`super()` permite llamar al método de la clase padre. Aquí, reutilizamos el `__init__` de `Animal` para no duplicar el código.

---

## Usar las clases hijas

```python
rex = Perro("Rex", 3, "Pastor Alemán")
luna = Gato("Luna", 5, "gris")

# Métodos heredados de Animal
rex.comer()      # Rex come.
luna.dormir()    # Luna duerme.

# Métodos específicos
rex.ladrar()       # Rex: ¡Guau!
luna.maullar()     # Luna: ¡Miau!
luna.ronronear()   # Luna ronronea...

# __str__ sobrecargado
print(rex)    # Rex — Pastor Alemán (3 años)
print(luna)   # Luna (5 años) — usa __str__ de Animal ya que no está sobrecargado en Gato
```

---

## Sobrecargar un método (override)

Se puede **redefinir** un método heredado para adaptar su comportamiento:

```python
class Animal:
    def hacer_ruido(self):
        print("...")   # comportamiento genérico

class Perro(Animal):
    def hacer_ruido(self):
        print("¡Guau!")   # comportamiento específico

class Gato(Animal):
    def hacer_ruido(self):
        print("¡Miau!")

class Pez(Animal):
    pass   # sin sobrecarga → usa el comportamiento de Animal

animales = [Perro(), Gato(), Pez()]
for animal in animales:
    animal.hacer_ruido()

# Muestra:
# ¡Guau!
# ¡Miau!
# ...
```

Es el **polimorfismo**: la misma llamada (`hacer_ruido()`) produce resultados diferentes según el tipo del objeto. Python elige automáticamente el método correcto.

---

## Herencia en cadena

La herencia puede encadenarse en varios niveles:

```python
class Vehiculo:
    def __init__(self, marca, velocidad_max):
        self.marca = marca
        self.velocidad_max = velocidad_max

    def describir(self):
        print(f"{self.marca} — velocidad máx: {self.velocidad_max} km/h")


class Coche(Vehiculo):
    def __init__(self, marca, velocidad_max, num_puertas):
        super().__init__(marca, velocidad_max)
        self.num_puertas = num_puertas

    def tocar_bocina(self):
        print("¡Beep!")


class CocheElectrico(Coche):
    def __init__(self, marca, velocidad_max, num_puertas, autonomia):
        super().__init__(marca, velocidad_max, num_puertas)
        self.autonomia = autonomia   # km de autonomía

    def recargar(self):
        print(f"Recargando el {self.marca}...")

    def describir(self):
        super().describir()   # llama al método del padre
        print(f"  Autonomía: {self.autonomia} km — Coche eléctrico")


tesla = CocheElectrico("Tesla Model 3", 225, 4, 500)
tesla.describir()      # hereda de Vehiculo, sobrecargado aquí
tesla.tocar_bocina()   # hereda de Coche
tesla.recargar()       # propio de CocheElectrico
```

---

## Verificar la herencia

```python
rex = Perro("Rex", 3, "Pastor")

print(isinstance(rex, Perro))    # True
print(isinstance(rex, Animal))   # True — un Perro también es un Animal
print(isinstance(rex, Gato))     # False

print(issubclass(Perro, Animal))  # True — Perro hereda de Animal
print(issubclass(Animal, Perro))  # False — lo inverso no es cierto
```

---

## Ejemplo completo: sistema de pagos

```python
class Pago:
    """Clase base para todos los medios de pago."""

    def __init__(self, importe):
        self.importe = importe

    def validar(self):
        raise NotImplementedError("Las subclases deben implementar validar()")

    def __str__(self):
        return f"Pago de {self.importe:.2f} €"


class PagoTarjetaBancaria(Pago):
    def __init__(self, importe, numero_tarjeta):
        super().__init__(importe)
        self.numero_tarjeta = numero_tarjeta[-4:]  # guardamos solo los 4 últimos dígitos

    def validar(self):
        print(f"Pago de {self.importe:.2f} € validado con tarjeta (****{self.numero_tarjeta})")


class PagoPaypal(Pago):
    def __init__(self, importe, email):
        super().__init__(importe)
        self.email = email

    def validar(self):
        print(f"Pago de {self.importe:.2f} € validado vía PayPal ({self.email})")


# Procesamiento genérico — funciona con todos los tipos de pago
def procesar_pedido(pago):
    print(f"Procesando el pedido...")
    pago.validar()
    print("¡Pedido confirmado!")


procesar_pedido(PagoTarjetaBancaria(59.99, "1234567890123456"))
procesar_pedido(PagoPaypal(29.99, "alicia@example.com"))
```

!!! note "A recordar"
    - `class Hija(Padre):` crea una clase que hereda de `Padre`
    - `super().__init__(...)` llama al constructor del padre
    - Los métodos heredados pueden ser **sobrecargados** (redefinidos)
    - `isinstance(obj, Clase)` verifica si un objeto es una instancia de una clase
    - El polimorfismo: misma llamada → comportamiento diferente según el tipo
    - Principio: una clase hija "es un" de la clase padre
