# Dictionaries

!!! tip "Goal"
    By the end of this lesson, you'll know how to create and use Python dictionaries to associate data by key/value, like an address book or a product sheet.

## What is a Dictionary?

A dictionary is a collection of **key → value** pairs. Unlike a list where you access elements by their position (index 0, 1, 2...), in a dictionary you access elements by their **key**.

Concrete example: a contact card.

```python
contact = {
    "last_name": "Smith",
    "first_name": "Alice",
    "age": 28,
    "city": "Lyon"
}
```

Each key is unique, and it points to a value.

---

## Accessing Values

```python
contact = {"last_name": "Smith", "first_name": "Alice", "age": 28}

print(contact["last_name"])   # Smith
print(contact["age"])         # 28
```

!!! warning "KeyError"
    If you access a key that doesn't exist, Python raises an error:

    ```python
    print(contact["phone"])   # ❌ KeyError: 'phone'
    ```

    Use `.get()` to avoid that:

    ```python
    print(contact.get("phone"))              # None (no error)
    print(contact.get("phone", "unknown"))   # unknown (default value)
    ```

---

## Adding and Modifying Entries

```python
person = {"last_name": "Martin", "first_name": "Bob"}

# Add a new key
person["age"] = 35
person["city"] = "Bordeaux"

# Modify an existing value
person["city"] = "Toulouse"

print(person)
# {"last_name": "Martin", "first_name": "Bob", "age": 35, "city": "Toulouse"}
```

---

## Removing Entries

```python
product = {"name": "Coffee", "price": 4.99, "stock": 50, "sale": False}

# Delete a key
del product["sale"]

# Delete and retrieve the value
remaining_stock = product.pop("stock")
print(f"Stock removed: {remaining_stock}")  # Stock removed: 50
print(product)   # {"name": "Coffee", "price": 4.99}
```

---

## Check if a Key Exists

```python
user = {"name": "Alice", "email": "alice@example.com"}

if "email" in user:
    print(f"Email: {user['email']}")

if "phone" not in user:
    print("No phone number on file.")
```

---

## Iterating Over a Dictionary

```python
grades = {"Alice": 17, "Bob": 14, "Charlie": 19}

# Iterate over keys
for name in grades:
    print(name)

# Iterate over values
for grade in grades.values():
    print(grade)

# Iterate over key/value pairs (most common)
for name, grade in grades.items():
    print(f"{name}: {grade}/20")

# Displays:
# Alice: 17/20
# Bob: 14/20
# Charlie: 19/20
```

---

## Nested Dictionaries

A dictionary can contain other dictionaries — handy for representing complex structures:

```python
students = {
    "alice": {
        "age": 22,
        "grades": [15, 17, 14, 18],
        "city": "Paris"
    },
    "bob": {
        "age": 24,
        "grades": [12, 11, 16, 13],
        "city": "Lyon"
    }
}

# Access a nested value
print(students["alice"]["city"])        # Paris
print(students["bob"]["grades"][2])     # 16

# Calculate each student's average
for name, info in students.items():
    grades = info["grades"]
    average = sum(grades) / len(grades)
    print(f"{name.capitalize()}: {average:.1f}/20")
```

---

## Useful Methods

```python
config = {"host": "localhost", "port": 5432, "db_name": "campfire"}

# List of keys
print(list(config.keys()))    # ["host", "port", "db_name"]

# List of values
print(list(config.values()))  # ["localhost", 5432, "campfire"]

# Number of entries
print(len(config))   # 3

# Merge two dictionaries (Python 3.9+)
defaults = {"port": 5432, "timeout": 30}
custom = {"host": "prod-server", "port": 3306}
merged = defaults | custom   # custom overwrites duplicates
print(merged)   # {"port": 3306, "timeout": 30, "host": "prod-server"}
```

---

## Complete Example: a Small Inventory

```python
inventory = {
    "apples": {"quantity": 50, "unit_price": 0.30},
    "bananas": {"quantity": 30, "unit_price": 0.20},
    "cherries": {"quantity": 200, "unit_price": 0.05},
}

print("=== Inventory ===")
total_value = 0

for product, details in inventory.items():
    value = details["quantity"] * details["unit_price"]
    total_value += value
    print(f"  {product.capitalize()}: {details['quantity']} units → {value:.2f} €")

print(f"Total stock value: {total_value:.2f} €")
```

!!! note "Key Takeaways"
    - A dictionary associates **keys** with **values**: `{key: value}`
    - Access values by their key: `d["key"]`
    - `.get("key")` avoids KeyError if the key is absent
    - `del d["key"]` or `.pop("key")` to delete
    - `.items()` to iterate over key/value pairs
    - Dictionaries can be nested
