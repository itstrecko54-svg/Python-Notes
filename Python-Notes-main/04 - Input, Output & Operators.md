# Input, Output & Operators

## Output — `print()`

```python
name = "Dinesh"
age = 17

# f-string (modern, recommended)
print(f"Hi my name is {name} and I am {age} years old.")

# Comma-separated (adds spaces automatically)
print("Hi my name is", name, "and I am", age, "years old.")

# Concatenation (only works with strings)
print("Hi my name is " + name)

# print() options
print("Hello", "World", sep="-")   # Hello-World  (custom separator)
print("Hello", end=" ")            # doesn't add newline at the end
print("World")                     # Hello World (on same line)
```

---

## Input — `input()`

```python
name = input("Enter your name: ")
age = input("Enter your age: ")
print(f"Hello {name}, you are {age} years old.")
```

> ⚠️ **Important:** `input()` **always returns a string**.  
> If you need a number, convert it manually:

```python
age = int(input("Enter your age: "))    # converts to integer
price = float(input("Enter price: "))   # converts to float
```

---

## Arithmetic Operators

```python
a = 10
b = 3

print(a + b)   # 13   — Addition
print(a - b)   # 7    — Subtraction
print(a * b)   # 30   — Multiplication
print(a / b)   # 3.333... — Division (always returns float)
print(a % b)   # 1    — Modulus (remainder)
print(a ** b)  # 1000 — Exponentiation (10 to the power 3)
print(a // b)  # 3    — Floor Division (quotient, drops decimal)
```

> 💡 `%` (modulus) is super useful — checking if a number is even: `n % 2 == 0`

---

## Comparison Operators

These return `True` or `False`.

```python
x = 10
y = 5

print(x == y)   # False — Equal to
print(x != y)   # True  — Not equal to
print(x > y)    # True  — Greater than
print(x < y)    # False — Less than
print(x >= y)   # True  — Greater than or equal to
print(x <= y)   # False — Less than or equal to
```

---

## Logical Operators

Used to combine multiple conditions.

```python
p = True
q = False

print(p and q)   # False — both must be True
print(p or q)    # True  — at least one must be True
print(not p)     # False — flips the boolean
print(not q)     # True
```

**Truth table for `and`:**

| p | q | p and q |
|---|---|---|
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

**Truth table for `or`:**

| p | q | p or q |
|---|---|---|
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

---

## Assignment Operators

Shorthand to update a variable's value.

```python
c = 10
c += 5    # c = c + 5  → 15
c -= 3    # c = c - 3  → 12
c *= 2    # c = c * 2  → 24
c /= 4    # c = c / 4  → 6.0
c %= 5    # c = c % 5  → 1.0
c **= 3   # c = c ** 3 → 1.0
c //= 2   # c = c // 2 → 0.0
```

---

## Bitwise Operators

Operate on binary (bit-level) values.

```python
a = 5   # binary: 0101
b = 3   # binary: 0011

print(a & b)    # 1  — AND  (0001)
print(a | b)    # 7  — OR   (0111)
print(a ^ b)    # 6  — XOR  (0110)
print(~a)       # -6 — NOT  (flips all bits)
print(a << 1)   # 10 — Left shift  (0101 → 1010)
print(a >> 1)   # 2  — Right shift (0101 → 0010)
```

> 💡 Left shift `<< n` is equivalent to multiplying by `2ⁿ`.  
> Right shift `>> n` is equivalent to dividing by `2ⁿ`.

---

## Identity Operators

Check if two variables **point to the same object in memory** (not just equal value).

```python
a = 10
b = 10

print(a is b)       # True  — same object (Python caches small integers)
print(a is not b)   # False

x = [1, 2, 3]
y = [1, 2, 3]
print(x == y)       # True  — same value
print(x is y)       # False — different objects in memory
```

> ⚠️ Use `==` to compare **values**, use `is` to check **identity (same object)**.

---

## Membership Operators

Check if a value exists **inside** a sequence (list, string, tuple, etc.).

```python
my_list = [1, 2, 3, 4, 5]

print(3 in my_list)      # True
print(6 in my_list)      # False
print(3 not in my_list)  # False
print(6 not in my_list)  # True

# Works on strings too
print("e" in "hello")    # True
print("z" in "hello")    # False
```

---

## Operator Precedence (Order of Operations)

Python follows **BODMAS/PEMDAS** order:

```
()  →  **  →  +x, -x, ~x  →  *, /, //, %  →  +, -  →  comparisons  →  not  →  and  →  or
```

```python
print(2 + 3 * 4)      # 14  (not 20 — multiplication first)
print((2 + 3) * 4)    # 20  (parentheses first)
print(2 ** 3 ** 2)    # 512 (right to left: 3**2=9, then 2**9)
```

---

## [[05 - Condition Statements]]
