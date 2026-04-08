# Installing Python

!!! tip "Goal"
    By the end of this lesson, you'll have Python installed on your machine and you'll know how to open a terminal to verify that everything is working.

## Why Install Python?

Python is an **interpreted** language: you write text in a `.py` file, and Python reads and executes it line by line. For this to work, you first need to install the Python interpreter on your machine.

---

## Check if Python is Already Installed

First, check whether Python is already present. Open a terminal and type:

```bash
python --version
```

If you see something like `Python 3.12.0`, you're good — Python is already there. You can move on to the next lesson.

If you get an error, follow the instructions below for your system.

---

## Installation by Operating System

=== "Windows"

    1. Go to [python.org](https://www.python.org/downloads/)
    2. Click the **Download Python 3.x.x** button
    3. Run the downloaded installer
    4. **Important**: check the **"Add Python to PATH"** box before clicking *Install Now*

    !!! warning "The PATH checkbox is crucial"
        Without checking "Add Python to PATH", you won't be able to run Python from the terminal. If you missed it, uninstall and reinstall Python, making sure to check that option.

    Once installation is complete, open the **Command Prompt** (search for `cmd` in the Start menu) and verify:

    ```bash
    python --version
    ```

=== "macOS"

    macOS includes an older version of Python, but it's better to install the official version.

    **With Homebrew (recommended):**

    If you have [Homebrew](https://brew.sh/) installed:

    ```bash
    brew install python
    ```

    **Without Homebrew:**

    1. Go to [python.org](https://www.python.org/downloads/)
    2. Download the `.pkg` file for macOS
    3. Follow the installer

    Open the **Terminal** (Applications → Utilities → Terminal) and verify:

    ```bash
    python3 --version
    ```

    !!! note "python vs python3 on macOS"
        On macOS, the `python` command often points to the old version 2. Always use `python3` to make sure you're using Python 3.

=== "Linux"

    Most Linux distributions have Python 3 pre-installed. Check:

    ```bash
    python3 --version
    ```

    If not, install it with your package manager:

    ```bash
    # Ubuntu / Debian
    sudo apt update && sudo apt install python3

    # Fedora
    sudo dnf install python3

    # Arch Linux
    sudo pacman -S python
    ```

---

## Choosing a Text Editor

To write Python code, you need a text editor. Here are the most popular options:

| Editor | Who it's for |
|---|---|
| **VS Code** | The safe bet — free, powerful, with an excellent Python extension |
| **PyCharm Community** | A full IDE dedicated to Python |
| **Thonny** | Ideal for absolute beginners |

For this course, we'll use **VS Code**. Download it at [code.visualstudio.com](https://code.visualstudio.com/), then install the **Python** extension (search for "Python" in the Extensions panel).

---

!!! note "Key Takeaways"
    - Python is installed from [python.org](https://www.python.org/downloads/)
    - On Windows: checking "Add Python to PATH" is mandatory
    - On macOS/Linux: use `python3` in the terminal
    - To write code: VS Code with the Python extension
