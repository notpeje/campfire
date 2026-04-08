# Inheritance

!!! tip "Goal"
    By the end of this lesson, you'll know how to create classes that inherit from other classes, reuse and specialize behaviors, and understand class hierarchies.

## What is Inheritance?

Inheritance allows you to create a new class **based on an existing class**. The new class (child class) automatically inherits all the attributes and methods of the parent class, and can extend or override them.

It's the "is a" principle: a `Dog` **is an** `Animal`. An `ElectricCar` **is a** `Car`.

---

## A Simple Parent Class

Let's start with an `Animal` class that represents common characteristics:

```python
class Animal:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def eat(self):
        print(f"{self.name} is eating.")

    def sleep(self):
        print(f"{self.name} is sleeping.")

    def __str__(self):
        return f"{self.name} ({self.age} years old)"
```

---

## Creating a Child Class

```python
class Dog(Animal):   # Dog inherits from Animal
    def __init__(self, name, age, breed):
        super().__init__(name, age)   # calls the parent's __init__
        self.breed = breed            # attribute specific to Dog

    def bark(self):
        print(f"{self.name}: Woof!")

    def __str__(self):
        return f"{self.name} — {self.breed} ({self.age} years old)"


class Cat(Animal):
    def __init__(self, name, age, color):
        super().__init__(name, age)
        self.color = color

    def meow(self):
        print(f"{self.name}: Meow!")

    def purr(self):
        print(f"{self.name} purrs...")
```

`super()` allows calling the parent class's method. Here, we reuse `Animal`'s `__init__` to avoid duplicating code.

---

## Using Child Classes

```python
rex = Dog("Rex", 3, "German Shepherd")
luna = Cat("Luna", 5, "grey")

# Methods inherited from Animal
rex.eat()     # Rex is eating.
luna.sleep()  # Luna is sleeping.

# Specific methods
rex.bark()       # Rex: Woof!
luna.meow()      # Luna: Meow!
luna.purr()      # Luna purrs...

# Overridden __str__
print(rex)    # Rex — German Shepherd (3 years old)
print(luna)   # Luna (5 years old) — uses Animal's __str__ since not overridden in Cat
```

---

## Overriding a Method

You can **redefine** an inherited method to adapt its behavior:

```python
class Animal:
    def make_sound(self):
        print("...")   # generic behavior

class Dog(Animal):
    def make_sound(self):
        print("Woof!")   # specific behavior

class Cat(Animal):
    def make_sound(self):
        print("Meow!")

class Fish(Animal):
    pass   # no override → uses Animal's behavior

animals = [Dog(), Cat(), Fish()]
for animal in animals:
    animal.make_sound()

# Displays:
# Woof!
# Meow!
# ...
```

This is **polymorphism**: the same call (`make_sound()`) produces different results depending on the type of the object. Python automatically selects the right method.

---

## Chained Inheritance

Inheritance can chain across multiple levels:

```python
class Vehicle:
    def __init__(self, brand, max_speed):
        self.brand = brand
        self.max_speed = max_speed

    def describe(self):
        print(f"{self.brand} — max speed: {self.max_speed} km/h")


class Car(Vehicle):
    def __init__(self, brand, max_speed, num_doors):
        super().__init__(brand, max_speed)
        self.num_doors = num_doors

    def honk(self):
        print("Beep!")


class ElectricCar(Car):
    def __init__(self, brand, max_speed, num_doors, range_km):
        super().__init__(brand, max_speed, num_doors)
        self.range_km = range_km   # km range

    def charge(self):
        print(f"Charging the {self.brand}...")

    def describe(self):
        super().describe()   # calls the parent's method
        print(f"  Range: {self.range_km} km — Electric vehicle")


tesla = ElectricCar("Tesla Model 3", 225, 4, 500)
tesla.describe()    # inherited from Vehicle, overridden here
tesla.honk()        # inherited from Car
tesla.charge()      # specific to ElectricCar
```

---

## Checking Inheritance

```python
rex = Dog("Rex", 3, "Shepherd")

print(isinstance(rex, Dog))     # True
print(isinstance(rex, Animal))  # True — a Dog is also an Animal
print(isinstance(rex, Cat))     # False

print(issubclass(Dog, Animal))  # True — Dog inherits from Animal
print(issubclass(Animal, Dog))  # False — the reverse is not true
```

---

## Complete Example: Payment System

```python
class Payment:
    """Base class for all payment methods."""

    def __init__(self, amount):
        self.amount = amount

    def validate(self):
        raise NotImplementedError("Subclasses must implement validate()")

    def __str__(self):
        return f"Payment of {self.amount:.2f} €"


class CreditCardPayment(Payment):
    def __init__(self, amount, card_number):
        super().__init__(amount)
        self.card_number = card_number[-4:]  # we keep only the last 4 digits

    def validate(self):
        print(f"Payment of {self.amount:.2f} € validated by card (****{self.card_number})")


class PaypalPayment(Payment):
    def __init__(self, amount, email):
        super().__init__(amount)
        self.email = email

    def validate(self):
        print(f"Payment of {self.amount:.2f} € validated via PayPal ({self.email})")


# Generic processing — works with all payment types
def process_order(payment):
    print(f"Processing order...")
    payment.validate()
    print("Order confirmed!")


process_order(CreditCardPayment(59.99, "1234567890123456"))
process_order(PaypalPayment(29.99, "alice@example.com"))
```

!!! note "Key Takeaways"
    - `class Child(Parent):` creates a class that inherits from `Parent`
    - `super().__init__(...)` calls the parent's constructor
    - Inherited methods can be **overridden** (redefined)
    - `isinstance(obj, Class)` checks if an object is an instance of a class
    - Polymorphism: same call → different behavior depending on type
    - Principle: a child class "is a" of the parent class
