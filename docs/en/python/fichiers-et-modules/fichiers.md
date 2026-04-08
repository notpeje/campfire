# Reading and Writing Files

!!! tip "Goal"
    By the end of this lesson, you'll know how to open a text file, read its content, write data to it, and handle common file-related errors.

## Why Files?

Until now, your programs lose all their data when they stop. Files allow you to **persist data**: save it to disk so it's available the next time you run the program.

---

## Opening a File

In Python, you open a file with the `open()` function and the `with` context manager:

```python
with open("journal.txt", "r") as file:
    content = file.read()
    print(content)
```

`with` ensures the file is **automatically closed** at the end of the block, even if an error occurs. This is the recommended method.

### File Modes

| Mode | Meaning |
|---|---|
| `"r"` | Read-only (file must exist) |
| `"w"` | Write (creates the file, erases if it exists) |
| `"a"` | Append to the end (creates the file if it doesn't exist) |
| `"x"` | Exclusive creation (error if file exists) |
| `"r+"` | Read and write |

---

## Reading a File

### Read All at Once

```python
with open("poem.txt", "r", encoding="utf-8") as f:
    text = f.read()   # all content in a single string
    print(text)
```

### Read Line by Line

```python
with open("shopping_list.txt", "r", encoding="utf-8") as f:
    for line in f:
        # .strip() removes leading/trailing spaces and newlines
        item = line.strip()
        print(f"- {item}")
```

### Read All Lines into a List

```python
with open("names.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()   # list of strings, one per line

for i, line in enumerate(lines, 1):
    print(f"Line {i}: {line.strip()}")
```

!!! tip "Always specify the encoding"
    Always add `encoding="utf-8"` to `open()`. Without it, the behavior depends on the system (Windows often uses a different encoding), which can cause errors with special characters and accented letters.

---

## Writing to a File

### Create or Overwrite a File

```python
grades = [
    ("Alice", 17),
    ("Bob", 14),
    ("Charlie", 19),
]

with open("results.txt", "w", encoding="utf-8") as f:
    f.write("=== Results ===\n")
    for name, grade in grades:
        f.write(f"{name}: {grade}/20\n")

print("File created!")
```

!!! warning "Mode 'w' erases everything"
    Mode `"w"` **erases existing content** before writing. If you want to add data without erasing, use `"a"`.

### Append to a File

```python
import datetime

# Add an entry to the journal without erasing previous ones
with open("journal.txt", "a", encoding="utf-8") as f:
    today = datetime.date.today()
    f.write(f"\n[{today}] New entry in the journal.\n")
```

---

## Handling Errors

What happens if the file doesn't exist?

```python
# ❌ Without error handling
with open("nonexistent.txt", "r") as f:   # FileNotFoundError!
    content = f.read()
```

```python
# ✅ With error handling
try:
    with open("config.txt", "r", encoding="utf-8") as f:
        content = f.read()
        print(content)
except FileNotFoundError:
    print("The file config.txt does not exist.")
    print("Using default settings.")
except PermissionError:
    print("Cannot read the file: access denied.")
```

---

## Working with Paths

```python
import os

# Check if a file exists before opening it
if os.path.exists("data.txt"):
    with open("data.txt", "r") as f:
        print(f.read())
else:
    print("The file does not exist yet.")

# Get the current directory
print(os.getcwd())

# Build cross-platform compatible paths
path = os.path.join("folder", "subfolder", "file.txt")
# On Linux/Mac: "folder/subfolder/file.txt"
# On Windows:   "folder\subfolder\file.txt"
```

---

## Complete Example: a Contact Book

```python
import os

FILE = "contacts.txt"

def save_contacts(contacts):
    """Saves the contact list to a file."""
    with open(FILE, "w", encoding="utf-8") as f:
        for name, phone in contacts.items():
            f.write(f"{name}:{phone}\n")

def load_contacts():
    """Loads contacts from the file. Returns an empty dict if absent."""
    contacts = {}
    if not os.path.exists(FILE):
        return contacts
    with open(FILE, "r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if ":" in line:
                name, phone = line.split(":", 1)
                contacts[name] = phone
    return contacts

# Usage
contacts = load_contacts()
contacts["Alice"] = "555-123-4567"
contacts["Bob"] = "555-987-6543"
save_contacts(contacts)

# Reload and display
contacts = load_contacts()
for name, phone in contacts.items():
    print(f"{name} → {phone}")
```

!!! note "Key Takeaways"
    - Open files with `with open(path, mode, encoding="utf-8")`
    - Modes: `"r"` (read), `"w"` (write), `"a"` (append)
    - `read()` reads all, `readlines()` returns a list of lines
    - `write()` writes a string; remember to add `\n` for newlines
    - Handle errors with `try/except FileNotFoundError`
    - Use `os.path.exists()` to check before opening
