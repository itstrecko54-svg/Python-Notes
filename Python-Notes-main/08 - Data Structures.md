# Data Structures

When you need to store **multiple values** in one variable, you use a data structure.  
Python gives you 4 built-in ones:

| Structure | Ordered? | Mutable? | Duplicates? | Access by | Syntax |
|---|---|---|---|---|---|
| **List** | ✅ Yes | ✅ Yes | ✅ Yes | Index | `[1, 2, 3]` |
| **Tuple** | ✅ Yes | ❌ No | ✅ Yes | Index | `(1, 2, 3)` |
| **Set** | ❌ No | ✅ Yes | ❌ No | Methods | `{1, 2, 3}` |
| **Dictionary** | ✅ Yes | ✅ Yes | Keys: ❌ | Key | `{"a": 1}` |

---

# List

An ordered, mutable collection. The most commonly used data structure.

## Creating and Accessing

```python
a = [25, 30, 52, 100]

print(a)        # [25, 30, 52, 100]
print(a[0])     # 25   (first element)
print(a[3])     # 100  (fourth element)
print(a[-1])    # 100  (last element — negative index)
print(a[-2])    # 52   (second to last)
print(len(a))   # 4    (number of elements)
```

## Mutability — Changing Values

```python
a = [10, 24, 30, 40, 50]
a[1] = 20    # change second element
print(a)     # [10, 20, 30, 40, 50]
```

## Duplicates Allowed

```python
a = [10, 10, 20, 20, 20, 30]
print(a)   # [10, 10, 20, 20, 20, 30]
```

## Slicing a List

```python
a = [10, 20, 30, 40, 50]
print(a[1:4])    # [20, 30, 40]
print(a[:3])     # [10, 20, 30]
print(a[2:])     # [30, 40, 50]
print(a[::-1])   # [50, 40, 30, 20, 10]  (reversed)
```

## Traversing a List

```python
a = [10, 20, 30, 40, 50]

# Loop through values
for item in a:
    print(item)

# Loop through indexes
for i in range(len(a)):
    print(f"a[{i}] = {a[i]}")
```

## Key List Methods

```python
a = [10, 20, 30, 40, 50]

a.append(60)        # [10, 20, 30, 40, 50, 60]   — add to end
a.insert(1, 15)     # [10, 15, 20, 30, 40, 50, 60] — insert at index 1
a.remove(30)        # removes first occurrence of 30
a.pop()             # removes and returns the last element
a.pop(2)            # removes and returns element at index 2
a.sort()            # sorts in ascending order (in-place)
a.sort(reverse=True) # sorts in descending order
a.reverse()         # reverses the list in-place
a.count(10)         # counts how many times 10 appears
a.index(20)         # returns index of first occurrence of 20
a.extend([70, 80])  # adds all elements of another list to end
a.clear()           # removes all elements → []
a_copy = a.copy()   # creates a shallow copy
```

---

# Tuple

A tuple is exactly like a list, **except you cannot change it** once created.  
Use tuples for data that should stay constant — days of the week, coordinates, config values.

```python
a = ("mon", "tue", 256, 5244, 123, 123, 123)

print(type(a))         # <class 'tuple'>
print(a[0])            # mon
print(a[-1])           # 123
print(a.index("tue"))  # 1   — index of "tue"
print(a.count(123))    # 3   — how many times 123 appears
```

## Why Use Tuples Over Lists?

- **Faster** than lists (slightly better performance)
- **Safer** — protects data that shouldn't change
- Can be used as **dictionary keys** (lists cannot)

## Tuple Packing & Unpacking

```python
# Packing — multiple values into one tuple
point = (10, 20)

# Unpacking — extract into individual variables
x, y = point
print(x)   # 10
print(y)   # 20

# Returning multiple values from a function
def student():
    return "Dinesh", 17, "dinesh@gmail.com"   # returns a tuple

name, age, email = student()
print(name)    # Dinesh
print(age)     # 17
print(email)   # dinesh@gmail.com
```

---

# Set

A set **automatically removes duplicates** and has **no guaranteed order**.  
Great for checking membership and performing math-style set operations.

```python
s = {1, 2, 2, 3, 3, 3}
print(s)   # {1, 2, 3} — duplicates removed!

# Empty set — MUST use set(), not {} (that creates an empty dict)
empty = set()
```

## Set Methods

```python
s = {1, 2, 3, 4, 5}

s.add(6)          # {1, 2, 3, 4, 5, 6}
s.remove(3)       # removes 3 — raises error if not found
s.discard(10)     # removes 10 if present — NO error if not found
s.pop()           # removes and returns a random element
s.clear()         # empties the set
s2 = s.copy()     # shallow copy
```

## Set Operations

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a | b)   # {1, 2, 3, 4, 5, 6} — Union (all elements)
print(a & b)   # {3, 4}             — Intersection (common elements)
print(a - b)   # {1, 2}             — Difference (in a, not in b)
print(a ^ b)   # {1, 2, 5, 6}       — Symmetric difference (not in both)
```

> 💡 Use sets to **remove duplicates** from a list: `list(set(my_list))`

---

# Dictionary

A dictionary stores data as **key: value pairs** — like a real dictionary where you look up a word (key) to find its meaning (value).

## Creating and Accessing

```python
d = {"name": "Dinesh", "age": 18, "city": "Mumbai"}

print(d["name"])         # Dinesh
print(d.get("age"))      # 18
print(d.get("phone", "Not found"))  # Not found (safe — no KeyError)
```

> ⚠️ `d["key"]` raises a `KeyError` if the key doesn't exist.  
> `d.get("key")` returns `None` (or a default) — safer!

## Adding and Updating

```python
d = {"name": "Dinesh", "age": 18}

d["city"] = "Mumbai"      # adds new key
d["age"] = 19             # updates existing key
print(d)  # {'name': 'Dinesh', 'age': 19, 'city': 'Mumbai'}
```

## Key Dictionary Methods

```python
d = {"name": "Dinesh", "age": 18, "city": "Mumbai"}

print(d.keys())     # dict_keys(['name', 'age', 'city'])
print(d.values())   # dict_values(['Dinesh', 18, 'Mumbai'])
print(d.items())    # dict_items([('name', 'Dinesh'), ('age', 18), ('city', 'Mumbai')])

d.pop("city")           # removes 'city' key
d.popitem()             # removes the last inserted key-value pair
d.update({"age": 20})   # updates value or adds new key
d.clear()               # empties the dictionary
d2 = d.copy()           # shallow copy
```

## Traversing a Dictionary

```python
d = {"name": "Dinesh", "age": 18, "city": "Mumbai"}

# Loop through keys
for key in d:
    print(key)

# Loop through keys and values
for key, value in d.items():
    print(f"{key}: {value}")

# Loop through only values
for value in d.values():
    print(value)
```

---

## Choosing the Right Data Structure

| Use case                            | Best choice      |
| ----------------------------------- | ---------------- |
| Ordered collection you'll modify    | **List**         |
| Fixed data that won't change        | **Tuple**        |
| Unique items, fast membership check | **Set**          |
| Key-value pairs, lookup by name     | **Dictionary**   |
| Remove duplicates from a list       | `list(set(...))` |

---

## [[Programing Language/Python/AI/09 - Exception Handling|09 - Exception Handling]]
