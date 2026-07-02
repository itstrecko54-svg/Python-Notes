# Exception Handling

When something goes wrong in your code, Python **raises an exception** — it stops running and shows an error message.  
Exception handling lets you **catch those errors gracefully** instead of crashing.

---

## Types of Errors

Python has two broad categories of errors:

### 1. Syntax Errors
These happen **before** the program even runs — Python can't understand your code.

```python
# ❌ Missing closing bracket
print("Hello"

# ❌ Missing colon
if x == 10
    print("ten")
```

### 2. Indentation Errors
Python uses indentation to define blocks — wrong spacing breaks everything.

```python
a = 12

# ❌ Wrong — print is not indented
if a == 12:
print("value is 12")

# ✅ Correct
if a == 12:
    print("value is 12")
```

---

## Common Exceptions (Runtime Errors)

These happen **while** the program is running.

| Exception | Cause | Example |
|---|---|---|
| `ZeroDivisionError` | Dividing by zero | `10 / 0` |
| `TypeError` | Wrong type in operation | `"10" + 5` |
| `ValueError` | Right type, wrong value | `int("hello")` |
| `NameError` | Variable not defined | `print(x)` without defining `x` |
| `IndexError` | List index out of range | `a[10]` on a 3-item list |
| `KeyError` | Dictionary key not found | `d["missing_key"]` |
| `FileNotFoundError` | File doesn't exist | `open("ghost.txt", "r")` |
| `AttributeError` | Method doesn't exist on type | `(5).upper()` |

```python
# ZeroDivisionError
x = 10
y = 0
print(x / y)   # ❌ ZeroDivisionError: division by zero

# TypeError
a = "10"
b = 5
print(a + b)   # ❌ TypeError: can only concatenate str (not "int") to str

# ValueError
num = int("hello")   # ❌ ValueError: invalid literal for int() with base 10: 'hello'
```

---

## Handling Exceptions — `try / except`

Wrap risky code in a `try` block. If an error occurs, the `except` block catches it.

```python
# Syntax
try:
    # risky code here
except ExceptionType as err:
    # handle the error
```

```python
a = int(input("Number 1: "))
b = int(input("Number 2: "))

try:
    print(a / b)
except ZeroDivisionError as err:
    print(f"Error: {err}")
```

---

## `try / except / else / finally`

The full structure:

```python
try:
    # code that might fail
except SomeError as err:
    # runs if that specific error occurs
else:
    # runs only if NO error occurred
finally:
    # ALWAYS runs — error or not
```

```python
a = int(input("Number 1: "))
b = int(input("Number 2: "))

try:
    result = a / b
except ZeroDivisionError as err:
    print(f"Sorry, an error occurred: {err}")
else:
    print(f"Result: {result}")    # only runs if no exception
finally:
    print("Program finished.")    # always runs
```

> 💡 `finally` is great for cleanup tasks — like closing a file or database connection — that must happen regardless of success or failure.

---

## Catching Multiple Exceptions

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
    print(result)
except ZeroDivisionError:
    print("Cannot divide by zero!")
except ValueError:
    print("That's not a valid number!")
except Exception as err:
    print(f"Unexpected error: {err}")   # catches anything else
```

> ⚠️ Always put specific exceptions **before** the generic `Exception` catch — Python checks them in order.

---

## Catching Multiple Errors in One Line

```python
try:
    pass   # risky code
except (ZeroDivisionError, ValueError) as err:
    print(f"Error: {err}")
```

---

## `raise` — Manually Raising an Exception

You can **force** an exception yourself when a condition isn't met.

```python
age = int(input("Enter your age: "))

if age < 18:
    raise TypeError("You are not eligible.")   # manually raise an error

print("You are eligible.")
```

```python
# raise with a custom message
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative!")
    return age

set_age(-5)   # ❌ ValueError: Age cannot be negative!
```

---

## Custom Exceptions

You can create your own exception types by inheriting from `Exception`.

```python
class AgeError(Exception):
    pass

def check_age(age):
    if age < 0:
        raise AgeError("Age cannot be negative!")
    if age > 150:
        raise AgeError("Age seems unrealistic!")
    return age

try:
    check_age(-5)
except AgeError as e:
    print(f"Custom error: {e}")
```

---

## Best Practices

```python
# ✅ Always catch specific exceptions, not bare except
try:
    pass
except Exception as e:   # good
    pass

# ❌ Avoid bare except — hides all errors, even KeyboardInterrupt
try:
    pass
except:   # bad practice
    pass

# ✅ Use finally for cleanup
try:
    f = open("data.txt", "r")
    content = f.read()
except FileNotFoundError:
    print("File not found!")
finally:
    f.close()   # always close the file

# ✅ Even better — use 'with' (auto-closes the file)
with open("data.txt", "r") as f:
    content = f.read()
```

---

## [[Programing Language/Python/AI/10 - File Handling|10 - File Handling]]

