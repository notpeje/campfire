# Loops

!!! tip "Goal"
    By the end of this lesson, you'll know how to use `for` and `while` loops to repeat actions automatically, without rewriting the same code multiple times.

## Why Loops?

Imagine you want to display the numbers from 1 to 100. Without a loop, you'd write 100 `print()` lines. With a loop, you write it just once.

Loops allow you to **repeat a block of code** a certain number of times, or as long as a condition is true.

---

## The `for` Loop

The `for` loop is ideal when you know in advance how many times you want to repeat.

### Iterating Over a List

```python
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit)

# Displays:
# apple
# banana
# cherry
```

At each iteration of the loop, the variable `fruit` takes the value of the next element in the list.

### Repeating N Times with `range()`

`range(n)` generates a sequence of numbers from `0` to `n-1`:

```python
for i in range(5):
    print(i)

# Displays: 0, 1, 2, 3, 4
```

To start at 1:

```python
for i in range(1, 6):
    print(i)

# Displays: 1, 2, 3, 4, 5
```

To count by 2:

```python
for i in range(0, 11, 2):
    print(i)

# Displays: 0, 2, 4, 6, 8, 10
```

### Iterating Over a String

```python
word = "Python"

for letter in word:
    print(letter)

# Displays: P, y, t, h, o, n (one letter per line)
```

---

## The `while` Loop

The `while` loop repeats as long as a condition is true. It's useful when you don't know in advance how many iterations will be needed.

```python
counter = 0

while counter < 5:
    print(f"Turn number {counter}")
    counter += 1   # very important: we increment the counter!

# Displays: Turn number 0, 1, 2, 3, 4
```

!!! warning "The risk of an infinite loop"
    If the `while` condition never becomes false, the program runs indefinitely. This is an **infinite loop** — a classic mistake.

    ```python
    # ❌ Infinite loop — don't try this!
    counter = 0
    while counter < 5:
        print("Help!")
        # we forget to increment counter → it always stays at 0

    # ✅ Correct version
    while counter < 5:
        print("Turn ok")
        counter += 1   # the condition will become false when counter == 5
    ```

    If you end up in an infinite loop, press `Ctrl+C` in the terminal to stop the program.

---

## `break` and `continue`

### `break` — exit a loop

```python
# Search for a number in a list
numbers = [4, 7, 2, 9, 1, 5]

for number in numbers:
    if number == 9:
        print("Found!")
        break   # we exit the loop immediately
    print(f"Not yet... ({number})")

# Displays:
# Not yet... (4)
# Not yet... (7)
# Not yet... (2)
# Found!
```

### `continue` — skip to the next iteration

```python
# Display only even numbers
for i in range(1, 11):
    if i % 2 != 0:
        continue    # we skip odd numbers
    print(i)

# Displays: 2, 4, 6, 8, 10
```

---

## Concrete Example: Calculate the Sum of a List

```python
expenses = [12.50, 8.00, 45.99, 3.20, 21.75]
total = 0

for expense in expenses:
    total += expense

print(f"Total expenses: {total:.2f} €")
# Displays: Total expenses: 91.44 €
```

## Concrete Example: Guess a Number

```python
secret_number = 42
attempt = 0

# In a real program, we would ask for user input
# Here we simulate with a variable
my_guesses = [10, 50, 42]

for guess in my_guesses:
    attempt += 1
    if guess < secret_number:
        print(f"Attempt {attempt}: {guess} → too small")
    elif guess > secret_number:
        print(f"Attempt {attempt}: {guess} → too large")
    else:
        print(f"Attempt {attempt}: {guess} → Found in {attempt} attempts!")
        break
```

!!! note "Key Takeaways"
    - `for x in collection` iterates over each element of a collection
    - `range(n)` generates numbers from 0 to n-1
    - `while condition` repeats as long as the condition is true
    - `break` immediately exits the loop
    - `continue` skips to the next iteration
    - Always make sure a `while` loop can end!
