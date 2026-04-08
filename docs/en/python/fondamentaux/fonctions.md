# Functions

!!! tip "Goal"
    By the end of this lesson, you'll know how to create your own functions to organize your code, avoid repetition, and make your program more readable and maintainable.

## Why Functions?

Imagine a program that calculates the area of a rectangle multiple times. Without a function, you rewrite the same formula each time. If you make a mistake, you have to fix it everywhere.

With a function, you write the logic **once** and call it as many times as you want.

---

## Defining a Function

```python
def say_hello():
    print("Hello!")
    print("How are you?")
```

- `def` means "define a function"
- `say_hello` is the function's name (same rules as variables)
- `()` contains the parameters (here, none)
- `:` and the indentation delimit the function's body

**Defining a function does not execute it.** To execute it, you **call** it:

```python
say_hello()   # Displays: Hello! \n How are you?
say_hello()   # You can call it as many times as you want
```

---

## Parameters

Parameters allow you to pass information to the function:

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")   # Displays: Hello, Alice!
greet("Bob")     # Displays: Hello, Bob!
```

### Multiple Parameters

```python
def calculate_area(length, width):
    area = length * width
    print(f"Area: {area} m²")

calculate_area(5, 3)    # Area: 15 m²
calculate_area(10, 2.5) # Area: 25.0 m²
```

### Parameters with Default Values

```python
def greet(name, language="en"):
    if language == "fr":
        print(f"Bonjour, {name}!")
    elif language == "en":
        print(f"Hello, {name}!")
    elif language == "es":
        print(f"¡Hola, {name}!")

greet("Alice")          # Hello, Alice! (default value: "en")
greet("Bob", "fr")      # Bonjour, Bob!
greet("Carlos", "es")   # ¡Hola, Carlos!
```

---

## The Return Value (`return`)

A function can **return** a result that you can then use:

```python
def calculate_area(length, width):
    area = length * width
    return area   # returns the value instead of displaying it

# We capture the result in a variable
my_area = calculate_area(5, 3)
print(f"The area is {my_area} m²")

# Or use it directly in an expression
if calculate_area(4, 4) > 20:
    print("Large room!")
```

!!! tip "print() vs return"
    `print()` displays something on the screen for the human.
    `return` sends a value back to the code that called the function.

    In general, prefer `return` — your code will be more reusable.

    ```python
    # ❌ Less reusable — displays but returns nothing
    def double(n):
        print(n * 2)

    # ✅ More reusable — we can use the result
    def double(n):
        return n * 2

    result = double(5)
    print(result)           # 10
    print(double(3) + 1)    # 7
    ```

---

## Variable Scope

Variables created **inside** a function only exist within that function:

```python
def calculate():
    result = 42   # local variable
    return result

# print(result)   # ❌ NameError — "result" doesn't exist here
value = calculate()
print(value)       # ✅ 42
```

---

## Complete Example

```python
def calculate_price_with_tax(price_before_tax, tax_rate=20):
    """Calculates the price with tax from the pre-tax price and tax rate."""
    coefficient = 1 + tax_rate / 100
    return round(price_before_tax * coefficient, 2)

def display_invoice(items):
    """Displays a simple invoice with the total including tax."""
    print("=== INVOICE ===")
    total = 0
    for name, price_ht in items:
        price_ttc = calculate_price_with_tax(price_ht)
        print(f"  {name}: {price_ht:.2f} € pre-tax → {price_ttc:.2f} € with tax")
        total += price_ttc
    print(f"  TOTAL: {total:.2f} € with tax")
    print("===============")

# List of items (name, pre-tax price)
my_purchases = [
    ("Python Book", 25.00),
    ("Keyboard", 79.99),
    ("Mouse", 34.50),
]

display_invoice(my_purchases)
```

**Docstrings** (the text between `"""`) are used to document functions. This is a good practice.

---

!!! note "Key Takeaways"
    - `def name():` defines a function
    - Parameters allow passing data to the function
    - Parameters with default values are optional at the call
    - `return` sends back a result
    - Local variables only exist in the function where they are created
    - Prefer `return` over `print()` for reusable functions
