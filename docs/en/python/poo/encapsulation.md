# Encapsulation

!!! tip "Goal"
    By the end of this lesson, you'll know how to protect an object's internal data, control access through properties, and understand Python's visibility conventions.

## What is Encapsulation?

**Encapsulation** means **hiding internal details** of an object and only exposing what is necessary. It's like a coffee machine: you press a button (public interface) without worrying about the internal mechanisms (hidden details).

Without encapsulation, any part of the code can directly modify an object's data, which can lead to inconsistent states.

---

## The Problem Without Encapsulation

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

account = BankAccount("Alice", 1000)

# Nothing prevents doing this:
account.balance = -99999   # ❌ A negative balance without withdrawal... inconsistent!
print(account.balance)     # -99999
```

---

## Visibility Conventions in Python

Python doesn't really block access to attributes (unlike Java or C++), but it uses **naming conventions** to signal the desired visibility.

### Public Attribute

```python
self.name = "Alice"   # accessible everywhere, without restriction
```

### "Protected" Attribute — one underscore `_`

```python
self._balance = 1000   # convention: "internal use, do not modify directly"
```

A single underscore is a **convention** — Python doesn't prevent access, but it's a signal to developers.

### "Private" Attribute — two underscores `__`

```python
self.__balance = 1000   # Python applies name mangling
```

With two underscores, Python internally renames the attribute (`_BankAccount__balance`), making direct access difficult (but not impossible).

---

## Properties with `@property`

The Pythonic way to control access to attributes: **properties**. They allow accessing an attribute as if it were public, while executing code behind the scenes.

```python
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        self.owner = owner
        self._balance = initial_balance   # "protected" attribute

    @property
    def balance(self):
        """Getter — returns the balance."""
        return self._balance

    @balance.setter
    def balance(self, new_balance):
        """Setter — validates before modifying."""
        if new_balance < 0:
            raise ValueError("The balance cannot be negative.")
        self._balance = new_balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("The amount must be positive.")
        self._balance += amount
        print(f"Deposit of {amount:.2f} €. New balance: {self._balance:.2f} €")

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("The amount must be positive.")
        if amount > self._balance:
            raise ValueError("Insufficient balance.")
        self._balance -= amount
        print(f"Withdrawal of {amount:.2f} €. New balance: {self._balance:.2f} €")

    def __str__(self):
        return f"Account of {self.owner} — balance: {self._balance:.2f} €"


# Usage
account = BankAccount("Alice", 1000)

# Access like a normal attribute (goes through the getter)
print(account.balance)   # 1000

# Controlled modification (goes through the setter)
account.balance = 500    # ✅ valid
print(account.balance)   # 500

try:
    account.balance = -100   # ❌ ValueError
except ValueError as e:
    print(f"Error: {e}")

account.deposit(250)
account.withdraw(100)
```

---

## Read-Only Property

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, value):
        if value <= 0:
            raise ValueError("The radius must be positive.")
        self._radius = value

    @property
    def area(self):
        """Computed property — no setter."""
        import math
        return round(math.pi * self._radius ** 2, 2)

    @property
    def perimeter(self):
        import math
        return round(2 * math.pi * self._radius, 2)


c = Circle(5)
print(c.radius)     # 5
print(c.area)       # 78.54
print(c.perimeter)  # 31.42

c.radius = 10
print(c.area)       # 314.16 — recalculated automatically

# c.area = 100    # ❌ AttributeError — no setter for area
```

`area` and `perimeter` are **read-only** properties — they have no setter.

---

## Private Methods

You can also "privatize" methods:

```python
class PasswordManager:
    def __init__(self, password):
        self._hash = self.__hash_password(password)   # private method

    def __hash_password(self, pwd):
        """Internal method — should not be called from outside."""
        # Simplified hash simulation
        return sum(ord(c) for c in pwd)

    def verify(self, attempt):
        return self.__hash_password(attempt) == self._hash


manager = PasswordManager("my_super_password")
print(manager.verify("wrong_password"))      # False
print(manager.verify("my_super_password"))   # True
# manager.__hash_password("test")   # ❌ AttributeError
```

---

## Summary of Conventions

```python
class Example:
    def __init__(self):
        self.public = "accessible everywhere"
        self._protected = "convention: internal use"
        self.__private = "name mangling — hard to access"

    def public_method(self):
        pass

    def _internal_method(self):
        pass

    def __private_method(self):
        pass
```

| Convention | Meaning |
|---|---|
| `attribute` | Public — accessible from anywhere |
| `_attribute` | Protected — convention, internal use |
| `__attribute` | Private — name mangling, hard to access |
| `@property` | Controlled getter |
| `@attr.setter` | Setter with validation |

---

!!! warning "Python trusts developers"
    Python doesn't truly forbid access to private attributes. Underscores are **conventions** and a good-faith signal. The Python philosophy: "we are all responsible adults".

    If you see `_attribute` in code, respect the convention and don't access it directly from outside the class.

!!! note "Key Takeaways"
    - Encapsulation protects an object's internal data
    - `_attr`: "protected" convention, internal use
    - `__attr`: name mangling, "private" in practice
    - `@property` creates a getter — access like an attribute
    - `@attr.setter` creates a setter — validates before modifying
    - A property without a setter is read-only
    - Python relies on conventions rather than hard restrictions
