# Loops

Imagine printing "Hello" 100 times. Without loops: 100 lines of code. With a loop: just 2 lines.  
Loops let you **repeat a block of code** without rewriting it.

Python has **2 types of loops:** `for` and `while`.

---

## The Bucket Analogy 🪣

#### 🔢 FOR loop — known iterations
Transfer exactly **4 mugs**. You know the count → use `for`.

#### 🔁 WHILE loop — condition-based
Transfer **until the bucket is empty**. You don't know the count, but you know when to stop → use `while`.

---

# For Loop

Used when you know **how many times** you want to repeat.

```python
for i in range(5):
    print(i)   # Output: 0, 1, 2, 3, 4
```

---

## `range()` Function

`range()` generates a sequence of numbers.

```python
range(stop)              # 0 to stop-1
range(start, stop)       # start to stop-1
range(start, stop, step) # start to stop-1, jumping by step
```

```python
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):       # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):   # 0, 2, 4, 6, 8
    print(i)

for i in range(10, 0, -1):  # 10, 9, 8, 7 ... 1  (countdown)
    print(i)
```

---

## Looping Through a String

```python
name = "Dinesh"
for char in name:
    print(char)    # D, i, n, e, s, h  (one per line)

# With index using range and len()
for i in range(len(name)):
    print(f"{i}: {name[i]}")
# 0: D
# 1: i
# 2: n ... etc.
```

---

## Multiplication Table Example

```python
number = int(input("Enter a number: "))

for i in range(1, 11):
    print(f"{number} x {i} = {number * i}")
```

---

# `break`, `continue` & `else` — Traffic Light Analogy 🚦

Imagine driving through 10 traffic signals on your way home.  
Each signal = one loop iteration.

| Keyword | Analogy | Effect |
|---|---|---|
| `break` | You spot an accident — U-turn immediately | Loop ends completely |
| `continue` | A signal is broken — skip it, keep driving | Current iteration is skipped |
| `else` | You crossed all signals safely — reached home | Runs only if loop finished **without** a `break` |

```python
# break — stops the loop entirely
for i in range(1, 11):
    if i == 4:
        break
    print(i)
# Output: 1, 2, 3

# continue — skips the current iteration
for i in range(1, 11):
    if i == 5:
        continue
    print(i)
# Output: 1, 2, 3, 4, 6, 7, 8, 9, 10  (5 is skipped)

# else — runs only when no break occurred
for i in range(1, 6):
    print(i)
else:
    print("Loop finished without a break!")
# Output: 1, 2, 3, 4, 5 then "Loop finished without a break!"

for i in range(1, 6):
    if i == 3:
        break
    print(i)
else:
    print("This won't print — loop was broken.")
# Output: 1, 2  (else block skipped because break ran)
```

---

# While Loop

The `while` loop keeps running **as long as a condition is True**.  
Use it when you **don't know** how many times you'll need to repeat.

```python
count = 1
while count <= 5:
    print(count)
    count += 1
# Output: 1, 2, 3, 4, 5
```

> While loops also support `break`, `continue`, and `else`.

---

## While Loop with `break`

```python
# Keep asking for input until user types 'quit'
while True:
    command = input("Enter command (or 'quit' to stop): ")
    if command == "quit":
        break
    print(f"You entered: {command}")
print("Goodbye!")
```

---

## ⚠️ Infinite Loop Warning

Always make sure your condition will **eventually become False** — otherwise your program runs forever!

```python
# ❌ DANGER — infinite loop
a = 0
while True:
    a += 1
    print(a)     # This never stops!

# ✅ Safe — has a clear exit condition
a = 0
while a < 10:
    a += 1
    print(a)     # Stops when a reaches 10
```

---

## Nested Loops

A loop inside a loop. The inner loop runs completely for each iteration of the outer loop.

```python
# Multiplication table for 1 to 3
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} x {j} = {i*j}")
    print("---")
```

---

## [[07 - Function]]
