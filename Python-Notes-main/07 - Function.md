# Functions

## What are Functions?

A function is a **reusable block of code with a name**.  
Instead of writing the same logic 10 times, you write it once and call it 10 times.

```python
def greet():
    print("Hello, welcome to Python!")

greet()   # calling the function
greet()   # call it again — reuse!
```

> **`def`** is the keyword used to **define** a function.

---

## Parameters & Arguments

### Parameter
A variable name in the **function definition** — like a placeholder.

```python
def greet(name):    # 'name' is a parameter
    print(f"Hello, {name}!")
```

### Argument
The **actual value** you pass when calling the function.

```python
greet("Alice")    # "Alice" is the argument
greet("Dinesh")   # "Dinesh" is the argument
```

---

## Return Values

Functions can **send back** a result using `return`.

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)   # 8

# Without return, the function returns None by default
def say_hi():
    print("Hi!")

x = say_hi()   # prints "Hi!"
print(x)       # None
```

> ⚠️ `return` **exits the function immediately** — any code after it won't run.

```python
def check(n):
    if n > 0:
        return "Positive"
    return "Zero or Negative"   # Only reached if first return didn't run
```

---

## Types of Arguments

### 1. Positional — order matters

```python
def add(a, b):
    return a + b

add(5, 3)   # a=5, b=3 → 8
add(3, 5)   # a=3, b=5 → 8  (same result here, but order matters for subtraction etc.)
```

### 2. Default — works even without passing a value

```python
def greet(name="Guest"):
    print(f"Hello, {name}!")

greet()           # Hello, Guest!
greet("Dinesh")   # Hello, Dinesh!
```

> Default parameters must come **after** non-default ones:

```python
# ❌ Wrong
def greet(name="Guest", age):  # SyntaxError
    pass

# ✅ Correct
def greet(age, name="Guest"):
    pass
```

### 3. Keyword Arguments — pass in any order

```python
def info(name, age):
    print(f"{name} is {age} years old.")

info(age=25, name="Dinesh")   # keyword args — order doesn't matter
```

### 4. `*args` — variable number of positional arguments

```python
def total(*numbers):
    print(numbers)      # It's a tuple
    return sum(numbers)

print(total(1, 2, 3))         # 6
print(total(10, 20, 30, 40))  # 100
```

### 5. `**kwargs` — variable number of keyword arguments

```python
def display(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

display(name="Dinesh", age=18, city="Mumbai")
```

---

## Scope — Where Variables Live

```python
x = 10   # global variable — accessible everywhere

def my_func():
    y = 20   # local variable — only accessible inside this function
    print(x)   # ✅ can access global
    print(y)   # ✅ can access local

my_func()
print(x)   # ✅ works
# print(y) ❌ NameError — y doesn't exist outside the function
```

---

## Lambda Functions (Anonymous Functions)

Short, one-line functions without a name. Great for simple operations.

```python
# Syntax: lambda parameters: expression

square = lambda x: x ** 2
print(square(5))   # 25

add = lambda a, b: a + b
print(add(3, 4))   # 7
```

---

## Returning Multiple Values

```python
def student_info():
    return "Dinesh", 17, "dinesh@gmail.com"   # returns a tuple

info = student_info()
print(info)   # ('Dinesh', 17, 'dinesh@gmail.com')

# Unpack directly
name, age, email = student_info()
print(name)   # Dinesh
print(age)    # 17
```

---

## [[08 - Data Structures]]
