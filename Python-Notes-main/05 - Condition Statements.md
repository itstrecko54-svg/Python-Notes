# Condition Statements

## Making Decisions in Code

Real programs don't run the same code every time — they **make decisions**.  
Conditional statements let your program choose what to do based on a condition.  
That's why they're also called **control flow statements**.

---

## Syntax

```python
if condition:
    # runs when condition is True
elif another_condition:
    # runs if the above was False, and this is True
else:
    # runs when nothing above was True
```

> ⚠️ **Indentation matters!** Python uses indentation (4 spaces) to define code blocks — not curly braces `{}` like other languages.

---

## Simple if / else

```python
age = int(input("Enter your age: "))

if age >= 18:
    print("You can vote.")
else:
    print("You cannot vote.")
```

---

## if / elif / else Chain

```python
# Bookstore example
rupees = int(input("Enter the amount in rupees: "))

if rupees >= 100:
    print("You can buy a book.")
elif rupees >= 50:
    print("You can buy a pen.")
elif rupees >= 10:
    print("You can buy a pencil.")
else:
    print("You cannot buy anything.")
```

> Only **one** block runs — Python checks from top to bottom and stops at the first `True` condition.

---

## Nested if

An `if` inside another `if`.

```python
age = int(input("Enter your age: "))
has_id = input("Do you have ID? (yes/no): ")

if age >= 18:
    if has_id == "yes":
        print("You can enter.")
    else:
        print("You need an ID to enter.")
else:
    print("You are too young to enter.")
```

---

## Ternary Operator (One-line if-else)

A shorthand for simple if-else conditions.

```python
# Syntax: value_if_true if condition else value_if_false

age = 20
status = "Adult" if age >= 18 else "Minor"
print(status)  # Adult

# Another example
num = 7
result = "Even" if num % 2 == 0 else "Odd"
print(result)  # Odd
```

---

## Combining Conditions with Logical Operators

```python
age = 25
income = 50000

# and — both must be True
if age >= 18 and income >= 30000:
    print("Eligible for loan.")

# or — at least one must be True
day = "Saturday"
if day == "Saturday" or day == "Sunday":
    print("It's the weekend!")

# not — flips the condition
is_raining = False
if not is_raining:
    print("Let's go outside!")
```

---

## Common Mistakes to Avoid

```python
# ❌ Wrong — single = is assignment, not comparison
if age = 18:   # SyntaxError

# ✅ Correct — double == is comparison
if age == 18:
    print("You are 18.")

# ❌ Wrong — no colon
if age >= 18
    print("Adult")  # SyntaxError

# ✅ Correct
if age >= 18:
    print("Adult")
```

---

## [[06 - Loop]]
