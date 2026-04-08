# Conditions

!!! tip "Goal"
    By the end of this lesson, you'll know how to write programs that make decisions based on conditions: do one thing if a condition is true, another otherwise.

## Why Conditions?

A program that always does the same thing is limited. Conditions allow you to adapt behavior depending on the situation.

Example: an app that displays "Good night!" after 10 PM and "Good morning!" before. Without conditions, that's impossible.

---

## The `if` Structure

```python
age = 20

if age >= 18:
    print("You are an adult.")
```

**How to read it:** "If `age` is greater than or equal to 18, then display 'You are an adult.'"

Two important things to note:
1. The condition ends with `:` (a colon)
2. The code to execute is **indented** — shifted 4 spaces to the right

!!! warning "Indentation is mandatory in Python"
    Python uses indentation (spaces at the beginning of a line) to delimit code blocks. If you forget the spaces, Python will raise an error.

    ```python
    if age >= 18:
    print("Error!")      # ❌ IndentationError
    
    if age >= 18:
        print("Correct.")  # ✅
    ```

---

## `if` / `else`

What if the condition is false? That's where `else` comes in:

```python
age = 15

if age >= 18:
    print("You are an adult.")
else:
    print("You are a minor.")
```

`else` executes when the `if` condition is false. It has no condition of its own — it's the "otherwise" of the program.

---

## `if` / `elif` / `else`

To test several conditions in a cascade, use `elif` (short for "else if"):

```python
grade = 14

if grade >= 16:
    print("Excellent!")
elif grade >= 12:
    print("Good.")
elif grade >= 10:
    print("Pass.")
else:
    print("Fail.")
```

Python tests the conditions from top to bottom and stops at the first one that is true.

---

## Comparison Operators

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `age == 18` |
| `!=` | Not equal to | `city != "Paris"` |
| `>` | Strictly greater than | `score > 100` |
| `<` | Strictly less than | `temperature < 0` |
| `>=` | Greater than or equal | `age >= 18` |
| `<=` | Less than or equal | `price <= 50` |

!!! warning "= vs =="
    `=` is used to **assign** a value to a variable.
    `==` is used to **compare** two values.

    ```python
    age = 18       # assigns 18 to the variable age
    age == 18      # compares age to 18 → True
    ```

    Confusing the two is a very common mistake for beginners!

---

## Logical Operators

You can combine several conditions with `and`, `or`, and `not`:

```python
age = 25
has_a_ticket = True

# AND — both conditions must be true
if age >= 18 and has_a_ticket:
    print("Entry authorized.")

# OR — at least one condition must be true
hour = 8
if hour < 7 or hour > 22:
    print("The store is closed.")

# NOT — reverses the condition
is_closed = False
if not is_closed:
    print("The store is open.")
```

---

## Complete Example

```python
# Simulate a drinks vending machine
balance = 2.50
coffee_price = 1.20
water_price = 0.50

drink = "coffee"  # what the user chooses

if drink == "coffee":
    if balance >= coffee_price:
        change = balance - coffee_price
        print(f"Here is your coffee. Change: {change:.2f} €")
    else:
        print(f"Insufficient balance. Missing {coffee_price - balance:.2f} €")
elif drink == "water":
    if balance >= water_price:
        change = balance - water_price
        print(f"Here is your water. Change: {change:.2f} €")
    else:
        print(f"Insufficient balance.")
else:
    print("Drink not available.")
```

!!! note "Key Takeaways"
    - `if` tests a condition; the indented block runs if it's true
    - `else` handles the opposite case
    - `elif` allows testing several conditions in a cascade
    - Comparison operators: `==`, `!=`, `>`, `<`, `>=`, `<=`
    - Logical operators: `and`, `or`, `not`
    - Indentation (4 spaces) is **mandatory** to delimit blocks
