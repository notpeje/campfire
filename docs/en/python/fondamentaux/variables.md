# Variables and Data Types

!!! tip "Goal"
    By the end of this lesson, you'll know how to create variables, understand the different data types in Python, and perform basic operations.

## What is a Variable?

A variable is a **box with a label**. You store a value inside it, give it a name, and you can retrieve it later.

```python
# We create a variable "name" that contains the value "Alice"
name = "Alice"

# We can use it anywhere afterwards
print(name)       # Displays: Alice
print("Hello, " + name + "!")  # Displays: Hello, Alice!
```

The `=` sign doesn't mean "is equal to" in the mathematical sense — it means **"assign the value on the right to the variable on the left"**.

---

## The Main Data Types

Python automatically recognizes the type of a value. You don't need to specify it.

### Integers (`int`)

```python
age = 28
birth_year = 1996
number_of_cats = 3

print(age + 10)    # 38
print(birth_year + age)  # 2024
```

### Decimal Numbers (`float`)

```python
price = 4.99
temperature = -3.5
pi = 3.14159

print(price * 2)    # 9.98
```

### Strings (`str`)

A string is text. It is always surrounded by single quotes `'...'` or double quotes `"..."`.

```python
city = "Paris"
message = 'Welcome aboard!'
long_sentence = "Python is a very versatile programming language."

print(len(city))    # 5 — length of the string
print(city.upper()) # PARIS — all uppercase
print(city.lower()) # paris — all lowercase
```

### Booleans (`bool`)

A boolean can only have two values: `True` or `False`.

```python
is_adult = True
has_a_dog = False

print(is_adult)   # True
```

---

## Common Operations

### On Numbers

```python
a = 10
b = 3

print(a + b)   # 13 — addition
print(a - b)   # 7  — subtraction
print(a * b)   # 30 — multiplication
print(a / b)   # 3.333... — division (always a float)
print(a // b)  # 3  — integer division (no decimal)
print(a % b)   # 1  — modulo (remainder of the division)
print(a ** b)  # 1000 — exponentiation (10³)
```

### On Strings

```python
first_name = "Alice"
last_name = "Smith"

# Concatenation (joining two strings)
full_name = first_name + " " + last_name
print(full_name)   # Alice Smith

# Repetition
print("ha" * 3)      # hahaha

# f-strings — the modern way to insert variables into text
age = 28
message = f"Hello, my name is {first_name} and I am {age} years old."
print(message)       # Hello, my name is Alice and I am 28 years old.
```

!!! tip "f-strings are your friends"
    **f-strings** (strings prefixed with `f`) are the recommended method for building text with variables. Simply put your variables inside `{}` in the string.

---

## Knowing the Type of a Variable

```python
age = 28
price = 4.99
city = "Lyon"
active = True

print(type(age))    # <class 'int'>
print(type(price))  # <class 'float'>
print(type(city))   # <class 'str'>
print(type(active)) # <class 'bool'>
```

---

## Modifying a Variable

A variable can change its value during the program:

```python
score = 0
print(score)   # 0

score = score + 10   # we add 10 to the current score
print(score)   # 10

score += 5     # shortcut for score = score + 5
print(score)   # 15
```

!!! warning "Variable Names"
    Variable names have rules:
    - Start with a letter or `_` (not a digit)
    - Contain only letters, digits, and `_`
    - No special characters (no accents, no spaces)
    - Not reserved Python keywords (`for`, `if`, `class`...)

    ```python
    user_age = 25       # ✅ valid
    2nd_attempt = "no"  # ❌ starts with a digit
    my name = "Alice"   # ❌ contains a space
    ```

    By convention, Python uses `snake_case`: lowercase words separated by underscores.

!!! note "Key Takeaways"
    - A variable stores a value and has a name
    - The 4 basic types: `int`, `float`, `str`, `bool`
    - f-strings allow inserting variables into text: `f"Hello {name}"`
    - `type()` lets you know the type of a value
    - Naming convention: `snake_case`
