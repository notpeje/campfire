# Classes and Objects

!!! tip "Goal"
    By the end of this lesson, you'll know how to create your own classes in Python, instantiate objects, and understand the difference between attributes and methods.

## Why OOP?

Until now, you've been using separate functions and variables. But in real life, data and the actions related to it go together.

A bank account is a **balance** (data) + actions like **deposit** and **withdraw** (behaviors). OOP allows you to group all of this into a single coherent object.

---

## Classes — Blueprints

A **class** is a blueprint, a mold. An **object** (or instance) is what you create from that blueprint.

```python
class Dog:
    """Represents a dog."""

    def __init__(self, name, breed, age):
        # __init__ is called automatically when the object is created
        self.name = name      # instance attribute
        self.breed = breed
        self.age = age

    def bark(self):
        print(f"{self.name}: Woof!")

    def introduce(self):
        print(f"I am {self.name}, a {self.breed} who is {self.age} years old.")
```

**Breakdown:**
- `class Dog:` defines the class
- `__init__` is the **constructor** — it runs when an object is created
- `self` represents the object itself — always the first parameter of methods
- `self.name = name` creates an **attribute** on the object

---

## Creating Objects (Instantiation)

```python
# We create instances of the Dog class
rex = Dog("Rex", "German Shepherd", 3)
bella = Dog("Bella", "Labrador", 5)

# Access attributes
print(rex.name)    # Rex
print(bella.age)   # 5

# Call methods
rex.bark()              # Rex: Woof!
bella.introduce()       # I am Bella, a Labrador who is 5 years old.
```

Each object is **independent** — modifying `rex` does not affect `bella`.

---

## Attributes

### Instance Attributes vs Class Attributes

```python
class BankAccount:

    interest_rate = 0.02   # class attribute — shared between all accounts

    def __init__(self, owner, initial_balance=0):
        self.owner = owner             # instance attribute — unique to each account
        self.balance = initial_balance

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"Deposit of {amount:.2f} €. New balance: {self.balance:.2f} €")

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient balance.")
        elif amount > 0:
            self.balance -= amount
            print(f"Withdrawal of {amount:.2f} €. New balance: {self.balance:.2f} €")

    def apply_interest(self):
        interest = self.balance * BankAccount.interest_rate
        self.balance += interest
        print(f"Interest applied: +{interest:.2f} €")

    def show_balance(self):
        print(f"Balance of {self.owner}: {self.balance:.2f} €")


# Usage
alice_account = BankAccount("Alice", 1000)
bob_account = BankAccount("Bob", 500)

alice_account.deposit(250)      # Deposit of 250.00 €. New balance: 1250.00 €
bob_account.withdraw(200)       # Withdrawal of 200.00 €. New balance: 300.00 €
alice_account.apply_interest()
alice_account.show_balance()    # Balance of Alice: 1275.00 €
bob_account.show_balance()      # Balance of Bob: 300.00 €
```

---

## The `__str__` Method

The special method `__str__` defines what is displayed when you do `print(object)`:

```python
class Book:
    def __init__(self, title, author, year):
        self.title = title
        self.author = author
        self.year = year

    def __str__(self):
        return f'"{self.title}" by {self.author} ({self.year})'


my_book = Book("The Stranger", "Albert Camus", 1942)
print(my_book)   # "The Stranger" by Albert Camus (1942)
```

Without `__str__`, `print(my_book)` would display something like `<__main__.Book object at 0x...>`.

---

## Modifying Attributes After Creation

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def age_up(self):
        self.age += 1
        print(f"{self.name} is now {self.age} years old.")


alice = Person("Alice", 28)
alice.age_up()          # Alice is now 29 years old.
alice.age = 30          # direct modification is possible
print(alice.age)        # 30
```

!!! warning "Direct access vs methods"
    Modifying `alice.age = 30` directly works, but it's not always desirable. In the next lesson on encapsulation, we'll see how to control this access.

---

## Complete Example: a Book Library

```python
class Book:
    def __init__(self, title, author, year, available=True):
        self.title = title
        self.author = author
        self.year = year
        self.available = available

    def borrow(self):
        if self.available:
            self.available = False
            print(f'"{self.title}" has been borrowed.')
        else:
            print(f'"{self.title}" is already borrowed.')

    def return_book(self):
        self.available = True
        print(f'"{self.title}" has been returned.')

    def __str__(self):
        status = "available" if self.available else "borrowed"
        return f'"{self.title}" ({self.author}, {self.year}) — {status}'


class Library:
    def __init__(self, name):
        self.name = name
        self.books = []

    def add(self, book):
        self.books.append(book)
        print(f'"{book.title}" added to the library.')

    def show_catalog(self):
        print(f"\n=== Catalog of {self.name} ===")
        for book in self.books:
            print(f"  {book}")


# Usage
library = Library("My Library")
library.add(Book("Dune", "Frank Herbert", 1965))
library.add(Book("1984", "George Orwell", 1949))
library.add(Book("Foundation", "Isaac Asimov", 1951))

library.show_catalog()
library.books[0].borrow()
library.show_catalog()
```

!!! note "Key Takeaways"
    - A **class** is a blueprint; an **object** is an instance of that blueprint
    - `__init__` is the constructor, called when the object is created
    - `self` represents the instance itself in methods
    - **Attributes** (`self.name`) store the object's data
    - **Methods** are functions defined within a class
    - `__str__` defines the textual representation of the object
