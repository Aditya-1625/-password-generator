# Python Password Manager & Generator

A desktop **Password Generator and Manager** built with Python and `tkinter` that lets you generate random passwords of customizable length and strength, copy them to your clipboard, and save them locally with a username and website.

## Features
- **Custom Password Length:** Choose a length from `8` to `32` characters using the dropdown menu.
- **Selectable Strength Levels:**
  - **Low:** Lowercase letters (`a–z`)
  - **Medium:** Lowercase and uppercase letters (`a–z`, `A–Z`) *(default)*
  - **Strong:** Uppercase, lowercase, digits (`0–9`), spaces, and special characters (`!@#$%^&*()`)
- **One-Click Copy:** Copies the generated password directly to the clipboard using `pyperclip`.
- **Local Password Storage:** Saves the username, password, and website to a local `info.txt` file (automatically created if it does not exist).
- **View Saved Passwords:** Prints all saved entries from `info.txt` to the terminal/console.

## Requirements
- Python 3.x (with `tkinter` included)
- `pyperclip` library

Install the required package with:
```bash
pip install pyperclip
