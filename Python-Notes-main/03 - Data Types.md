# Data Types

Every value in Python has a **type** that tells Python what kind of data it is and what you can do with it.  
You don't need to declare types — Python figures it out automatically. This is called **dynamic typing**.

---

## The Main Data Types

| Type | Full Name | Example |
|---|---|---|
| `int` | Integer | `1`, `42`, `-7` |
| `float` | Floating Point | `3.14`, `-0.5` |
| `complex` | Complex Number | `3+4j` |
| `str` | String | `"hello"` |
| `bool` | Boolean | `True`, `False` |
| `NoneType` | None / Null | `None` |

```python
print(type(42))       # <class 'int'>
print(type(3.14))     # <class 'float'>
print(type("hello"))  # <class 'str'>
print(type(True))     # <class 'bool'>
print(type(None))     # <class 'NoneType'>
print(type(3+4j))     # <class 'complex'>
```

---

## How Strings Work Internally

Each character in a string is stored with its own **Unicode number**.

```python
ord("A")   # 65  — Unicode code point of 'A'
chr(65)    # 'A' — Character from Unicode number
ord("a")   # 97  — lowercase 'a' is different from uppercase 'A'
```

---

## String Indexing

Every character has a position called an **index**.  
Positive indexes count from the left (starting at `0`), negative from the right (starting at `-1`).

```python
a = "Hello"
#    H   e   l   l   o
#    0   1   2   3   4   ← positive index
#   -5  -4  -3  -2  -1   ← negative index

print(a[0])   # H
print(a[4])   # o
print(a[-1])  # o  (last character)
print(a[-5])  # H  (first character)
```

---

## String Slicing

Slicing cuts out a **piece** of a string.  
Syntax: `string[start : stop : step]` — the `stop` index is **excluded**.

```python
a = "Hello"

print(a[1:4])    # ell   (index 1, 2, 3 — 4 is excluded)
print(a[0:3])    # Hel
print(a[:3])     # Hel   (start defaults to 0)
print(a[2:])     # llo   (stop defaults to end)
print(a[::2])    # Hlo   (every 2nd character)
print(a[::-1])   # olleH (reversed!)
```

---

## Useful String Methods

```python
s = "  Hello, World!  "

print(s.upper())         # "  HELLO, WORLD!  "
print(s.lower())         # "  hello, world!  "
print(s.strip())         # "Hello, World!"   — removes leading/trailing spaces
print(s.replace("World", "Python"))  # "  Hello, Python!  "
print(s.split(","))      # ['  Hello', ' World!  ']
print(len("hello"))      # 5 — number of characters
print("hello".capitalize())  # "Hello"
print("hello world".title())  # "Hello World"
```

---

## Type Conversion

You can convert a value from one type to another using built-in functions.

### `int()`

```python
x = "10"
y = int(x)
print(type(x))  # <class 'str'>
print(type(y))  # <class 'int'>

int(3.9)        # 3  — truncates decimal, does NOT round
int("10")       # 10
# int("10.5")   ❌ Error — use float() first, then int()
# int("hello")  ❌ Error — non-numeric string can't convert
```

### `float()`

```python
float("20.5")   # 20.5
float(10)       # 10.0
float("3")      # 3.0
```

### `str()`

```python
str(123)        # '123'
str(52.55)      # '52.55'
str(True)       # 'True'
str(56 + 26j)   # '(56+26j)'
```

### `bool()`

Truthiness rules in Python:

| Value | bool() result |
|---|---|
| Non-zero number (`1`, `-5`, `3.14`) | `True` |
| Non-empty string (`"hello"`) | `True` |
| `0`, `0.0`, `0+0j` | `False` |
| Empty string `""` | `False` |
| Empty list `[]`, tuple `()`, dict `{}`, set `set()` | `False` |
| `None` | `False` |

```python
print(bool(123))    # True
print(bool(0))      # False
print(bool("hi"))   # True
print(bool(""))     # False
print(bool([]))     # False
print(bool([1,2]))  # True
print(bool(None))   # False
```

---

## [[04 - Input, Output & Operators]]
