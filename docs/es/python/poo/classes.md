# Clases y objetos

!!! tip "Objetivo"
    Al final de esta lección, sabrás crear tus propias clases en Python, instanciar objetos y entender la diferencia entre atributos y métodos.

## ¿Por qué la POO?

Hasta ahora, has usado funciones y variables separadas. Pero en la vida real, los datos y las acciones relacionadas van juntos.

Una cuenta bancaria es un **saldo** (dato) + acciones como **depositar** y **retirar** (comportamientos). La POO permite agrupar todo eso en un solo objeto coherente.

---

## Las clases — planos de construcción

Una **clase** es un plano, un molde. Un **objeto** (o instancia) es lo que se crea a partir de ese plano.

```python
class Perro:
    """Representa un perro."""

    def __init__(self, nombre, raza, edad):
        # __init__ se llama automáticamente al crear el objeto
        self.nombre = nombre      # atributo de instancia
        self.raza = raza
        self.edad = edad

    def ladrar(self):
        print(f"{self.nombre}: ¡Guau!")

    def presentarse(self):
        print(f"Soy {self.nombre}, un {self.raza} de {self.edad} años.")
```

**Desglose:**
- `class Perro:` define la clase
- `__init__` es el **constructor** — se ejecuta cuando se crea un objeto
- `self` representa el objeto en sí mismo — siempre el primer parámetro de los métodos
- `self.nombre = nombre` crea un **atributo** en el objeto

---

## Crear objetos (instanciación)

```python
# Creamos instancias de la clase Perro
rex = Perro("Rex", "Pastor Alemán", 3)
luna = Perro("Luna", "Labrador", 5)

# Acceder a los atributos
print(rex.nombre)    # Rex
print(luna.edad)     # 5

# Llamar a los métodos
rex.ladrar()              # Rex: ¡Guau!
luna.presentarse()        # Soy Luna, un Labrador de 5 años.
```

Cada objeto es **independiente** — modificar `rex` no afecta a `luna`.

---

## Los atributos

### Atributos de instancia vs atributos de clase

```python
class CuentaBancaria:

    tasa_interes = 0.02   # atributo de clase — compartido entre todas las cuentas

    def __init__(self, titular, saldo_inicial=0):
        self.titular = titular     # atributo de instancia — propio de cada cuenta
        self.saldo = saldo_inicial

    def depositar(self, importe):
        if importe > 0:
            self.saldo += importe
            print(f"Depósito de {importe:.2f} €. Nuevo saldo: {self.saldo:.2f} €")

    def retirar(self, importe):
        if importe > self.saldo:
            print("Saldo insuficiente.")
        elif importe > 0:
            self.saldo -= importe
            print(f"Retirada de {importe:.2f} €. Nuevo saldo: {self.saldo:.2f} €")

    def aplicar_intereses(self):
        intereses = self.saldo * CuentaBancaria.tasa_interes
        self.saldo += intereses
        print(f"Intereses aplicados: +{intereses:.2f} €")

    def mostrar_saldo(self):
        print(f"Saldo de {self.titular}: {self.saldo:.2f} €")


# Uso
cuenta_alicia = CuentaBancaria("Alicia", 1000)
cuenta_roberto = CuentaBancaria("Roberto", 500)

cuenta_alicia.depositar(250)      # Depósito de 250.00 €. Nuevo saldo: 1250.00 €
cuenta_roberto.retirar(200)       # Retirada de 200.00 €. Nuevo saldo: 300.00 €
cuenta_alicia.aplicar_intereses()
cuenta_alicia.mostrar_saldo()     # Saldo de Alicia: 1275.00 €
cuenta_roberto.mostrar_saldo()    # Saldo de Roberto: 300.00 €
```

---

## El método `__str__`

El método especial `__str__` define lo que se muestra cuando se hace `print(objeto)`:

```python
class Libro:
    def __init__(self, titulo, autor, anio):
        self.titulo = titulo
        self.autor = autor
        self.anio = anio

    def __str__(self):
        return f'"{self.titulo}" por {self.autor} ({self.anio})'


mi_libro = Libro("Don Quijote", "Miguel de Cervantes", 1605)
print(mi_libro)   # "Don Quijote" por Miguel de Cervantes (1605)
```

Sin `__str__`, `print(mi_libro)` mostraría algo como `<__main__.Libro object at 0x...>`.

---

## Modificar los atributos después de la creación

```python
class Persona:
    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    def envejecer(self):
        self.edad += 1
        print(f"{self.nombre} tiene ahora {self.edad} años.")


alicia = Persona("Alicia", 28)
alicia.envejecer()         # Alicia tiene ahora 29 años.
alicia.edad = 30           # modificación directa posible
print(alicia.edad)         # 30
```

!!! warning "Acceso directo vs métodos"
    Modificar `alicia.edad = 30` directamente funciona, pero no siempre es deseable. En la próxima lección sobre encapsulación, veremos cómo controlar ese acceso.

---

## Ejemplo completo: una biblioteca de libros

```python
class Libro:
    def __init__(self, titulo, autor, anio, disponible=True):
        self.titulo = titulo
        self.autor = autor
        self.anio = anio
        self.disponible = disponible

    def prestar(self):
        if self.disponible:
            self.disponible = False
            print(f'"{self.titulo}" ha sido prestado.')
        else:
            print(f'"{self.titulo}" ya está prestado.')

    def devolver(self):
        self.disponible = True
        print(f'"{self.titulo}" ha sido devuelto.')

    def __str__(self):
        estado = "disponible" if self.disponible else "prestado"
        return f'"{self.titulo}" ({self.autor}, {self.anio}) — {estado}'


class Biblioteca:
    def __init__(self, nombre):
        self.nombre = nombre
        self.libros = []

    def agregar(self, libro):
        self.libros.append(libro)
        print(f'"{libro.titulo}" añadido a la biblioteca.')

    def mostrar_catalogo(self):
        print(f"\n=== Catálogo de {self.nombre} ===")
        for libro in self.libros:
            print(f"  {libro}")


# Uso
biblio = Biblioteca("Mi biblioteca")
biblio.agregar(Libro("El nombre de la rosa", "Umberto Eco", 1980))
biblio.agregar(Libro("1984", "George Orwell", 1949))
biblio.agregar(Libro("Fundación", "Isaac Asimov", 1951))

biblio.mostrar_catalogo()
biblio.libros[0].prestar()
biblio.mostrar_catalogo()
```

!!! note "A recordar"
    - Una **clase** es un plano; un **objeto** es una instancia de ese plano
    - `__init__` es el constructor, llamado al crear el objeto
    - `self` representa la instancia en sí misma en los métodos
    - Los **atributos** (`self.nombre`) almacenan los datos del objeto
    - Los **métodos** son funciones definidas dentro de una clase
    - `__str__` define la representación textual del objeto
