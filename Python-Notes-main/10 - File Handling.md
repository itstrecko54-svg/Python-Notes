# File Handling

File handling lets your program **read from and write to files** on your computer — so data can persist even after the program closes.

---

## Opening a File — `open()`

```python
open(file, mode)
```

| Mode | Meaning | Creates file? | Overwrites? |
|---|---|---|---|
| `"r"` | Read | ❌ (error if missing) | ❌ |
| `"w"` | Write | ✅ | ✅ (clears existing content) |
| `"a"` | Append | ✅ | ❌ (adds to end) |
| `"x"` | Create | ❌ (error if exists) | — |
| `"r+"` | Read + Write | ❌ | ❌ |

> ⚠️ `"w"` mode **deletes all existing content** and starts fresh. Use `"a"` if you want to keep existing data.

---

## Creating a File

```python
# "x" mode — creates the file, raises error if it already exists
open("temp/hello.txt", "x")

# "w" mode — creates the file if it doesn't exist, overwrites if it does
open("temp/hello.txt", "w")
```

---

## Writing to a File

```python
file = open("temp/superman.txt", "w")
data = input("Enter the data to write: ")
file.write(data)
file.close()   # always close the file after you're done!
```

> ⚠️ Always call `file.close()` — if you forget, changes may not be saved and resources are wasted.

---

## Reading from a File

```python
file = open("temp/superman.txt", "r")
print(file.read())    # reads the entire file as a string
file.close()
```

### Read Methods

```python
file = open("temp/superman.txt", "r")

file.read()          # reads entire file as one string
file.read(10)        # reads first 10 characters
file.readline()      # reads one line at a time
file.readlines()     # reads all lines → returns a list of strings

file.close()
```

---

## Appending to a File

Adds content to the **end** of the file without deleting existing data.

```python
file = open("temp/superman.txt", "a")
file.write(" I want to see if it is working or not")
file.close()
```

---

## The `with` Statement (Best Practice ✅)

`with` automatically closes the file when the block ends — even if an error occurs.  
**Always prefer `with` over manually calling `close()`.**

```python
# Writing
with open("temp/superman.txt", "w") as f:
    f.write("Superman is the strongest hero.")

# Reading
with open("temp/superman.txt", "r") as f:
    content = f.read()
    print(content)

# Appending
with open("temp/superman.txt", "a") as f:
    f.write(" I want to see if it is working or not.")
```

---

## Reading Line by Line (Memory Efficient)

For large files, don't read everything at once — loop through line by line.

```python
with open("temp/superman.txt", "r") as f:
    for line in f:
        print(line.strip())   # .strip() removes the \n at the end of each line
```

---

## Writing Multiple Lines

```python
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]

with open("temp/notes.txt", "w") as f:
    f.writelines(lines)    # writes a list of strings

# Or write one by one
with open("temp/notes.txt", "w") as f:
    f.write("Line 1\n")
    f.write("Line 2\n")
    f.write("Line 3\n")
```

---

## Handling File Errors with Exception Handling

```python
try:
    with open("temp/ghost.txt", "r") as f:
        print(f.read())
except FileNotFoundError:
    print("File not found! Please check the path.")
except PermissionError:
    print("You don't have permission to read this file.")
```

---

## Checking if a File Exists

```python
import os

if os.path.exists("temp/superman.txt"):
    print("File exists!")
else:
    print("File does not exist.")
```

---

## Deleting a File

```python
import os

if os.path.exists("temp/hello.txt"):
    os.remove("temp/hello.txt")
    print("File deleted.")
else:
    print("File not found.")
```

---

## Full Example — Student Record

```python
# Write student data
with open("students.txt", "w") as f:
    f.write("Name: Dinesh\n")
    f.write("Age: 18\n")
    f.write("City: Mumbai\n")

# Read it back
with open("students.txt", "r") as f:
    for line in f:
        print(line.strip())

# Append a new record
with open("students.txt", "a") as f:
    f.write("\nName: Ravi\n")
    f.write("Age: 20\n")
    f.write("City: Delhi\n")
```

---

## Quick Reference

```python
# Create
open("file.txt", "x")

# Write (overwrites)
with open("file.txt", "w") as f:
    f.write("Hello!")

# Append (keeps existing)
with open("file.txt", "a") as f:
    f.write(" World!")

# Read
with open("file.txt", "r") as f:
    print(f.read())

# Read lines as list
with open("file.txt", "r") as f:
    lines = f.readlines()
```
