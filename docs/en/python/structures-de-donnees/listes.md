# Lists

!!! tip "Goal"
    By the end of this lesson, you'll know how to create and manipulate Python lists: add, remove, sort, and iterate over elements.

## What is a List?

A list is an **ordered collection of elements**. Think of a shopping list, a playlist, a leaderboard — that's what a list represents in Python.

```python
shopping = ["milk", "bread", "eggs", "cheese"]
scores = [150, 230, 89, 312, 45]
empty = []   # a list can be empty
```

A list can contain any data type, even mixed:

```python
mixed = ["Alice", 28, True, 3.14]
```

---

## Accessing Elements

List elements are numbered starting from **0** (not 1).

```python
fruits = ["apple", "banana", "cherry", "date"]
#          [0]      [1]        [2]       [3]

print(fruits[0])   # apple
print(fruits[2])   # cherry
print(fruits[-1])  # date — the last element
print(fruits[-2])  # cherry — the second to last
```

!!! warning "IndexError"
    If you request an index that doesn't exist, Python raises an error:

    ```python
    fruits = ["apple", "banana"]
    print(fruits[5])   # ❌ IndexError: list index out of range
    ```

---

## Modifying a List

### Adding Elements

```python
shopping = ["milk", "bread"]

shopping.append("butter")      # adds to the end
print(shopping)   # ["milk", "bread", "butter"]

shopping.insert(1, "coffee")   # inserts at position 1
print(shopping)   # ["milk", "coffee", "bread", "butter"]
```

### Removing Elements

```python
fruits = ["apple", "banana", "cherry", "banana"]

fruits.remove("banana")   # removes the first occurrence
print(fruits)   # ["apple", "cherry", "banana"]

del fruits[0]             # removes the element at index 0
print(fruits)   # ["cherry", "banana"]

last = fruits.pop()       # removes AND returns the last element
print(last)     # banana
print(fruits)   # ["cherry"]
```

### Modifying an Element

```python
shopping = ["milk", "bread", "eggs"]
shopping[1] = "baguette"   # replaces "bread" with "baguette"
print(shopping)   # ["milk", "baguette", "eggs"]
```

---

## Information About a List

```python
grades = [14, 17, 11, 19, 13, 15]

print(len(grades))    # 6 — number of elements
print(min(grades))    # 11 — minimum value
print(max(grades))    # 19 — maximum value
print(sum(grades))    # 89 — sum of all elements

average = sum(grades) / len(grades)
print(f"Average: {average:.1f}")   # Average: 14.8
```

### Check if an Element is in the List

```python
shopping = ["milk", "bread", "eggs"]

if "milk" in shopping:
    print("Milk is in the list.")

if "butter" not in shopping:
    print("We forgot the butter!")
```

---

## Sorting a List

```python
scores = [150, 230, 89, 312, 45]

# Sort in place (modifies the list)
scores.sort()
print(scores)   # [45, 89, 150, 230, 312]

# Reverse sort
scores.sort(reverse=True)
print(scores)   # [312, 230, 150, 89, 45]

# Create a sorted version without modifying the original
names = ["Charlie", "Alice", "Bob"]
sorted_names = sorted(names)
print(names)         # ["Charlie", "Alice", "Bob"] — unchanged
print(sorted_names)  # ["Alice", "Bob", "Charlie"]
```

---

## Slicing

Slicing allows you to extract a portion of a list:

```python
fruits = ["apple", "banana", "cherry", "date", "fig"]
#          [0]      [1]        [2]       [3]    [4]

print(fruits[1:3])   # ["banana", "cherry"] — index 1 included, 3 excluded
print(fruits[:2])    # ["apple", "banana"] — from start to index 2 (excluded)
print(fruits[3:])    # ["date", "fig"] — from index 3 to the end
print(fruits[::2])   # ["apple", "cherry", "fig"] — every other element
```

---

## Iterating Over a List

```python
names = ["Alice", "Bob", "Charlie"]

# Iterate over elements
for name in names:
    print(f"Hello, {name}!")

# Iterate with index
for i, name in enumerate(names):
    print(f"{i + 1}. {name}")
# Displays:
# 1. Alice
# 2. Bob
# 3. Charlie
```

---

## List Comprehensions

An elegant way to create lists:

```python
# Without comprehension
squares = []
for i in range(1, 6):
    squares.append(i ** 2)

# With comprehension (more Pythonic)
squares = [i ** 2 for i in range(1, 6)]
print(squares)   # [1, 4, 9, 16, 25]

# With a filter
evens = [i for i in range(20) if i % 2 == 0]
print(evens)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

!!! note "Key Takeaways"
    - A list is an ordered collection between square brackets `[]`
    - Indices start at 0; `-1` accesses the last element
    - `append()` adds to the end, `insert()` at a specific position
    - `remove()` deletes by value, `del` and `pop()` by index
    - `len()`, `min()`, `max()`, `sum()` for statistics
    - `sort()` sorts in place, `sorted()` returns a new list
    - Slicing `[start:stop]` extracts a portion of a list
