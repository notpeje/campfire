# Tuples and Sets

!!! tip "Goal"
    By the end of this lesson, you'll know how to use tuples (immutable sequences) and sets (unique collections) — two data structures that complement lists and dictionaries.

---

## Tuples

### What is a Tuple?

A **tuple** is an ordered sequence of elements, like a list, but **immutable**: once created, it cannot be modified.

```python
coordinates = (48.8566, 2.3522)   # latitude, longitude of Paris
primary_colors = ("red", "green", "blue")
point = (10, 20)
```

Tuples are written with **parentheses** (or even without).

### Accessing Elements

Just like lists, you use indices:

```python
colors = ("red", "green", "blue")

print(colors[0])   # red
print(colors[-1])  # blue
print(len(colors)) # 3
```

### Why Use a Tuple Instead of a List?

**Immutability** is an advantage in certain cases:

```python
# ❌ Attempting to modify a tuple
point = (10, 20)
point[0] = 99   # TypeError: 'tuple' object does not support item assignment

# ✅ We can read it but not modify it
x, y = point   # unpacking
print(f"x = {x}, y = {y}")   # x = 10, y = 20
```

**Use cases for tuples:**

- Geographic coordinates (they don't change)
- Dictionary keys (lists can't be used as keys, tuples can)
- Returning multiple values from a function
- Data that should not be accidentally modified

### Returning Multiple Values from a Function

```python
def calculate_stats(grades):
    return min(grades), max(grades), sum(grades) / len(grades)

minimum, maximum, average = calculate_stats([14, 17, 11, 19, 13])
print(f"Min: {minimum}, Max: {maximum}, Average: {average:.1f}")
# Min: 11, Max: 19, Average: 14.8
```

### Tuple as a Dictionary Key

```python
# Tuples can be used as dictionary keys
distances = {
    ("Paris", "Lyon"): 465,
    ("Paris", "Bordeaux"): 580,
    ("Lyon", "Marseille"): 315,
}

print(distances[("Paris", "Lyon")])   # 465
```

---

## Sets

### What is a Set?

A **set** is an **unordered** collection of **unique** elements. It's impossible to have duplicates.

```python
fruits = {"apple", "banana", "cherry", "banana", "apple"}
print(fruits)   # {"apple", "banana", "cherry"} — duplicates are removed
```

!!! warning "Watch out for order"
    A set has no defined order. You cannot access its elements by an index. If order matters, use a list.

### Creating a Set

```python
# From curly braces
tags = {"python", "dev", "programming"}

# From a list (automatically removes duplicates)
numbers = [1, 2, 2, 3, 3, 3, 4]
unique = set(numbers)
print(unique)   # {1, 2, 3, 4}

# Empty set (note: {} creates an empty dictionary, not a set!)
empty_set = set()
```

### Set Operations

```python
a = {"python", "java", "javascript"}
b = {"javascript", "rust", "go", "python"}

# Union — all elements from both sets
print(a | b)   # {"python", "java", "javascript", "rust", "go"}

# Intersection — elements present in both
print(a & b)   # {"python", "javascript"}

# Difference — elements in a not in b
print(a - b)   # {"java"}

# Symmetric difference — elements in one OR the other, but not both
print(a ^ b)   # {"java", "rust", "go"}
```

### Adding and Removing Elements

```python
languages = {"python", "java"}

languages.add("rust")          # add an element
languages.discard("java")      # remove (no error if absent)
languages.remove("python")     # remove (error if absent)

print(languages)   # {"rust"}
```

### Checking Membership

```python
authorized = {"Alice", "Bob", "Charlie"}

user = "Alice"
if user in authorized:
    print(f"{user} has access.")
else:
    print("Access denied.")
```

The `in` check is much faster in a set than in a list — very useful for large collections.

---

## When to Use What?

| Structure | Ordered | Mutable | Duplicates | Use case |
|---|---|---|---|---|
| `list` | Yes | Yes | Yes | General sequence |
| `tuple` | Yes | No | Yes | Fixed data, multiple return |
| `set` | No | Yes | No | Uniqueness, set operations |
| `dict` | Yes* | Yes | No keys | Key/value associations |

*Dictionaries preserve insertion order since Python 3.7.

---

## Concrete Example: Find Common Tags

```python
# Two blog articles with their tags
article1_tags = {"python", "programming", "beginner", "tutorial"}
article2_tags = {"python", "data-science", "pandas", "beginner"}

# Common tags
common = article1_tags & article2_tags
print(f"Common tags: {common}")   # {"python", "beginner"}

# All unique tags
all_tags = article1_tags | article2_tags
print(f"All tags: {all_tags}")

# Tags exclusive to article 1
exclusive = article1_tags - article2_tags
print(f"Tags exclusive to article 1: {exclusive}")   # {"programming", "tutorial"}
```

!!! note "Key Takeaways"
    - **Tuple**: ordered and immutable sequence, between `()`
    - **Set**: unordered collection without duplicates, between `{}`
    - Tuples are useful for fixed data and multiple function returns
    - Sets are useful for uniqueness and set operations (`|`, `&`, `-`)
    - `set()` on a list automatically removes duplicates
