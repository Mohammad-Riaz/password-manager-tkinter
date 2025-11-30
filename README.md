# **Password Manager (Tkinter)**

A simple and functional **Password Manager** built with **Python Tkinter**.
It allows users to store website credentials locally, generate strong passwords, and copy them directly to the clipboard.

---

## **🚀 Features**

* **Add website credentials**

  * Website name
  * Email / Username
  * Password

* **Strong password generator**

  * Creates secure, randomized passwords (e.g., `xK4hBEqQ5+A)%`)

* **Clipboard auto-copy**

  * Generated password is automatically copied using `pyperclip`

* **Local storage**

  * Saves data in a `data.txt` file in this format:

    ```
    website | email | password
    ```

* **Validation system**

  * Shows a messagebox if any field is empty
  * Asks for confirmation before saving (OK/Cancel)

* **Clean Tkinter UI**

  * Includes a lock logo
  * Organized layout using `grid()`
  * Left-aligned labels and entry fields

---

## **🖼️ Screenshot**

*(example UI)*
![img.png](img.png)

---

## **📦 Requirements**

```
Python 3.x
tkinter
pyperclip
```

Install pyperclip:

```bash
pip install pyperclip
```

---

## **▶️ How to Run**

```bash
python main.py
```

Make sure your project contains:

```
main.py
data.txt       (auto-created if not found)
logo.png       (optional UI image)
```

---

## **📑 Data Storage Format**

Your saved data will appear like:

```
facebook.com | abc123@gmail.com | xK4hBEqQ5+A)%
google.com | myemail@example.com | b9T@P4qs!7
```

---

## **🔐 Password Generation**

* Includes uppercase letters
* Lowercase letters
* Numbers
* Symbols
* Auto-copies to clipboard using `pyperclip.copy()`

---

## **🛠️ Technologies Used**

* **Python**
* **Tkinter GUI**
* **Pyperclip** for clipboard
* **MessageBox** for confirmation dialogs

