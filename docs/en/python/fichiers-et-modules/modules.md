# Modules and pip

!!! tip "Goal"
    By the end of this lesson, you'll know how to import modules from the Python standard library, install third-party libraries with pip, and organize your own code into modules.

## What is a Module?

A **module** is simply a Python file (`.py`) that contains functions, classes, and variables. Rather than rewriting everything, you import and reuse what others have already written.

Python comes with a very rich **standard library** — hundreds of modules available without installing anything.

---

## Importing a Module

```python
import math

print(math.pi)          # 3.141592653589793
print(math.sqrt(16))    # 4.0
print(math.ceil(4.2))   # 5 — round up
print(math.floor(4.8))  # 4 — round down
```

### Import with an Alias

```python
import datetime as dt

today = dt.date.today()
print(today)   # 2024-03-15 (or today's date)
```

### Import Specific Elements

```python
from math import sqrt, pi

# We can use sqrt and pi directly, without a prefix
print(sqrt(25))   # 5.0
print(pi)         # 3.141592653589793
```

!!! warning "Avoid `from module import *`"
    `from math import *` imports everything from the module into your namespace. It can overwrite your existing variables without you noticing. Always import explicitly what you need.

---

## Useful Standard Library Modules

### `datetime` — dates and times

```python
from datetime import datetime, date, timedelta

now = datetime.now()
print(now)                   # 2024-03-15 14:30:00.123456
print(now.year)              # 2024
print(now.strftime("%d/%m/%Y %H:%M"))  # 15/03/2024 14:30

yesterday = date.today() - timedelta(days=1)
print(f"Yesterday was {yesterday.strftime('%B %d, %Y')}")
```

### `random` — random numbers

```python
import random

print(random.randint(1, 6))            # a number between 1 and 6 (die)
print(random.random())                  # a float between 0 and 1
print(random.choice(["heads", "tails"]))  # picks from a list

cards = ["Ace", "King", "Queen", "Jack", "10"]
random.shuffle(cards)                   # shuffles the list in place
print(cards)
```

### `os` — system interaction

```python
import os

print(os.getcwd())                     # current directory
files = os.listdir(".")                # list files in the current directory
print(files)

os.makedirs("my_folder", exist_ok=True)   # create a folder (no error if it exists)
```

### `json` — read and write JSON

```python
import json

# Serialize (Python → JSON)
data = {"name": "Alice", "age": 28, "languages": ["Python", "JavaScript"]}
json_text = json.dumps(data, indent=2, ensure_ascii=False)
print(json_text)

# Save to a file
with open("profile.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2, ensure_ascii=False)

# Load from a file
with open("profile.json", "r", encoding="utf-8") as f:
    profile = json.load(f)
print(profile["name"])   # Alice
```

---

## pip — Installing Third-Party Libraries

The standard library is already very comprehensive, but Python's real power comes from its ecosystem of third-party libraries. **pip** is the Python package manager.

### Install a Package

```bash
pip install requests          # very popular HTTP library
pip install pandas            # data analysis
pip install pillow            # image processing
```

### List Installed Packages

```bash
pip list
pip show requests             # info about a specific package
```

### Uninstall

```bash
pip uninstall requests
```

### The `requirements.txt` File

To share your project, list your dependencies in a `requirements.txt` file:

```
requests==2.31.0
pandas>=2.0.0
pillow
```

Someone who picks up your project can install everything at once:

```bash
pip install -r requirements.txt
```

---

## Creating Your Own Module

A module is simply a `.py` file. Let's create `calculations.py`:

```python
# calculations.py

def rectangle_area(length, width):
    """Calculates the area of a rectangle."""
    return length * width

def rectangle_perimeter(length, width):
    """Calculates the perimeter of a rectangle."""
    return 2 * (length + width)

PI = 3.14159
```

In another file in the same folder, we import it:

```python
# my_program.py
import calculations

area = calculations.rectangle_area(5, 3)
print(f"Area: {area} m²")   # Area: 15 m²
print(f"Pi is approximately {calculations.PI}")
```

---

## Virtual Environments

Each project can have its own dependencies, potentially conflicting with other projects. **Virtual environments** isolate packages per project.

```bash
# Create a virtual environment
python -m venv venv

# Activate it (Linux/Mac)
source venv/bin/activate

# Activate it (Windows)
venv\Scripts\activate

# Deactivate
deactivate
```

Once activated, `pip install` installs packages into the virtual environment, not globally.

!!! tip "Best Practice"
    Always create a virtual environment for each new project. Add the `venv/` folder to your `.gitignore`.

!!! note "Key Takeaways"
    - `import module` loads a module
    - `from module import function` imports a specific element
    - The standard library includes `datetime`, `random`, `os`, `json` and many others
    - `pip install package_name` installs a third-party library
    - `requirements.txt` lists the project's dependencies
    - A `.py` file in your folder is already an importable module
    - Virtual environments isolate dependencies per project
