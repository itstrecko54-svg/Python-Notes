# Variables and Comments

## Comments

Comments are notes you write in your code for yourself or other developers. **Python completely ignores them at runtime.**

```python
# This is a single-line comment
print("Hello Cyber Rookie!")

"""
This is a
multi-line comment (also called a docstring when inside a function)
"""
```

> 💡 Use comments to explain *why* you're doing something, not just *what* the code does.

---

## Variables

Think of a variable as a **labelled box** — you put a value inside and refer to it by the label whenever you need it.

```python
name = "Dinesh Rookie"
age = 18
city = "Mumbai"
```

Python is **dynamically typed** — you don't need to declare the type. Python figures it out automatically.

```python
x = 10        # Python knows this is an int
x = "hello"   # Now x is a str — Python allows this
```

---

## Variable Naming Rules

These **will cause errors** ❌:

```python
1name = "x"    # Cannot start with a number
my name = "x"  # No spaces allowed
my-name = "x"  # No hyphens (special characters not allowed, except underscore)
```

These are **valid** ✅:

```python
name = "x"
my_name = "x"
_name = "x"
name1 = "x"
```

**Quick rules:**
- Must start with a **letter** or **underscore `_`**
- Can contain letters, numbers, and underscores
- **Case-sensitive** — `name` and `Name` are different variables
- Cannot use Python **reserved keywords** (like `if`, `for`, `while`, `True`, etc.)

---

## Naming Conventions

```
camelCase    → myVariableName       (used in JavaScript)
PascalCase   → MyVariableName       (used for class names in Python)
snake_case   → my_variable_name     ✅ Python prefers this (PEP 8 standard)
UPPER_CASE   → MY_CONSTANT_VALUE    ✅ used for constants
```

---

## Multiple Assignment

```python
# Assign the same value to multiple variables
a = b = c = 0

# Assign different values in one line
x, y, z = 10, 20, 30
print(x, y, z)  # Output: 10 20 30

# Swap two variables (Pythonic way)
a, b = 5, 10
a, b = b, a
print(a, b)  # Output: 10 5
```

---

## [[03 - Data Types]]
