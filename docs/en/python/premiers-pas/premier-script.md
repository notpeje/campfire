# My First Python Script

!!! tip "Goal"
    By the end of this lesson, you'll know how to create a Python file, write code in it, and run it from the terminal.

## Creating Your First File

1. Create a folder on your desktop called `campfire`
2. Open this folder in VS Code (File → Open Folder)
3. Create a new file: right-click in the explorer → *New File* → name it `hello.py`

The `.py` at the end tells Python (and your editor) that it's a Python file.

---

## Your First Program

In the file `hello.py`, write this:

```python
print("Hello, world!")
```

`print()` is a **function** — an instruction we give to Python. Here, we're telling it to display text on the screen. The text is in quotes because it's a **string** (we'll cover this in detail in the next lesson).

---

## Running the Script

Open the terminal in VS Code (Terminal → New Terminal) and type:

```bash
python hello.py
```

You should see:

```
Hello, world!
```

Congratulations — you've just written and run your first Python program!

!!! note "On macOS/Linux"
    If `python` doesn't work, try `python3 hello.py`.

---

## Understanding What Happens

```python
print("Hello, world!")
# ↑ function  ↑ argument (what we pass to it)
```

Python reads your file from top to bottom. Each line is an instruction. Here, there is only one instruction: calling `print()` with the text `"Hello, world!"`.

---

## Going a Little Further

Modify your script to display multiple lines:

```python
print("Hello, world!")
print("My name is Python.")
print("I was created in 1991 by Guido van Rossum.")
```

Save the file (Ctrl+S) and run again:

```bash
python hello.py
```

You'll see the three lines displayed in order. Python executes each instruction from top to bottom.

---

## Adding Comments

**Comments** are lines that Python completely ignores. They serve to explain the code to humans (you, and those who will read your code later).

```python
# This is a comment — Python ignores it
print("Hello, world!")  # We can also comment at the end of a line

# Display information about Python
print("Python was born in 1991.")
```

A comment always starts with `#`. Make a habit of writing them: in a few weeks, you'll be glad to understand what you had written!

---

!!! warning "Watch Out for Capitalization"
    Python is case-sensitive. `Print` with a capital P won't work — it's `print` in lowercase.

    ```python
    Print("Hello")  # ❌ NameError: name 'Print' is not defined
    print("Hello")  # ✅ works
    ```

!!! note "Key Takeaways"
    - A Python file has the `.py` extension
    - You run a script with `python filename.py`
    - `print()` displays text on the screen
    - Comments start with `#` and are ignored by Python
    - Python is case-sensitive
