

# OOPS - Object Oriented Programming

> [!note] What is OOP?
> OOP (Object Oriented Programming) is a way of writing code where we group related **data** (attributes) and **behavior** (methods) together inside something called a **Class**. This makes code more organized, reusable, and easier to manage.

---

## What are Classes?

- A **Class** is like a **blueprint or template** for creating objects.
- It does not occupy memory by itself — it just defines what an object **will look like** and **what it can do**.

**Example: A Car Factory**

A car factory does not make a "car" out of nowhere. It needs a **design/blueprint** that decides:
- Body type
- Tyres
- Engine type

Using this **one blueprint**, the factory can produce many cars — a Honda City, a Swift, a Creta. Each car is different (different color, number), but all follow the same blueprint.

👉 That blueprint = **Class**
👉 Each car produced = **Object**

---

## What are Objects?

- **Objects** are real, usable **instances** of a class.
- A class is just an idea; an object is the actual "thing" created from that idea.

**Example:**
In the car factory example:
- Class → `Car`
- Objects → `car1`, `car2`, `bike1`, `truck1` (each created using the same blueprint, but each has its own data)

```python
class Car:
    pass

car1 = Car()   # car1 is an object of class Car
car2 = Car()   # car2 is another object of class Car
```

---

# Four Pillars of OOPS

There are 4 main pillars (core ideas) of OOP:

| Pillar | One-line meaning |
|---|---|
| Encapsulation | Keeping data safe and bundled together |
| Polymorphism | One name, many forms/behaviors |
| Inheritance | Child class reusing parent class code |
| Abstraction | Showing only what is necessary, hiding the rest |

## 1. Encapsulation

- Encapsulation means **binding data and the methods that work on that data together inside one class**, and **restricting direct access** to some of that data from outside.
- **Hinglish:** Apne data ko safe rakhna, taaki koi bahar se directly usse access ya change na kar sake. Sirf class ke andar se hi usse control kiya ja sake.

**Example:**
Think of an **ATM machine**. You cannot directly touch the cash box or the bank's database. You can only interact through the **screen and buttons** (a controlled interface). The actual money and account balance are hidden and protected inside the machine.

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance   # private data, hidden from outside

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance

acc = BankAccount(1000)
acc.deposit(500)
print(acc.get_balance())   # 1500
# print(acc.__balance)     # ❌ Error - can't access directly from outside
```

## 2. Polymorphism

- Polymorphism means **"many forms"**.
- The same method name behaves differently depending on which object calls it.
- **Hinglish:** Ek hi naam ka method, alag-alag class mein alag kaam karta hai.

**Example: A Phone**

A smartphone has many features — it's a camera, a calculator, a music player, a flashlight. The same device (phone) shows different behavior (forms) depending on which app/feature you use. That's polymorphism in real life.

```python
class Cat:
    def sound(self):
        print("Meow")

class Dog:
    def sound(self):
        print("Woof")

for animal in (Cat(), Dog()):
    animal.sound()   # same method name, different behavior
```

## 3. Inheritance

- Inheritance allows one class (**child class**) to reuse the properties and behaviors (attributes and methods) of another class (**parent class**).
- **Hinglish:** Ek class jab doosri class se uske features (data + functions) le leti hai, use inheritance kehte hain.

**Example: Parent and Child**

A child naturally inherits certain traits from their parents (like eye color, height tendency, surname) without doing anything extra. Similarly in code, a child class automatically gets the parent class's methods and attributes.

```python
class Parent:
    def house(self):
        print("This is our family house")

class Child(Parent):
    pass

c = Child()
c.house()   # Child inherited this method from Parent
```

## 4. Abstraction

- Abstraction means **showing only the essential/important details** and **hiding the complex internal logic**.
- **Hinglish:** Sirf kaam ki cheez user ko dikhana, baaki sab internal complexity ko chhupa dena.

**Example: Driving a Car**

When you drive a car, you just use the **steering wheel, accelerator, and brake**. You don't need to know how the engine combustion, fuel injection, or transmission works internally. The complex part is hidden (abstracted away) — only the necessary controls are shown.

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def start_engine(self):
        pass

class Car(Vehicle):
    def start_engine(self):
        print("Engine started with a key/button")  # internal detail hidden from user
```

---

# Syntax of a Class

A `class` is created using the `class` keyword followed by the class name (by convention, class names start with a capital letter, e.g. `Car`, not `car`).

```python
class Car:
    print("Hello, Welcome to Car Factory!")
```

> [!info] Important
> This `print` statement runs **only once** — the moment Python reads/loads the class. It does NOT run every time you create an object.

There are **2 main things** inside a class:

| Term | Meaning |
|---|---|
| **Attribute** | A variable defined inside a class (stores data) |
| **Method** | A function defined inside a class (defines behavior) |

```python
class Car:
    print("Hello, Welcome to Car Factory!")

    name_car_factory = "MOTOR"   # Attribute

    def hello():                 # Method
        print("Hello, how are you?")
```

---

## Accessing Attributes and Methods (Class-level)

- A class's top-level code runs **only once**, when Python first reads the class definition.
- We can access attributes/methods directly through the **class name** (without creating an object), as long as the method doesn't need `self`.

```python
class Car:
    print("Hello, Welcome to Car Factory!")
    name_car_factory = "MOTOR"   # Attribute

    def hello():                  # Method (no self, so only callable via class name)
        print("Hello, how are you?")

print(Car.name_car_factory)   # Accessing attribute → MOTOR
Car.hello()                   # Accessing method   → Hello, how are you?
```

---

# Objects in OOPS

Imagine a **bag factory**. To make a bag, the factory needs:
- Material of the bag (leather, cotton, etc.)
- Number of zips
- Number of pockets

The factory (class) defines what a bag **should have**, but the actual bag (object) is created when someone orders one with specific details.

## Object Syntax

An object has full access to all attributes and methods of its class.

```python
class Bags:
    name = "NavtraX"

    def details(self):
        print("Hello, this is a company that creates bags.")

reebok = Bags()        # reebok is an object of class Bags
print(reebok.name)     # NavtraX
reebok.details()       # Hello, this is a company that creates bags.
```

> [!tip] Note
> `self` always refers to **the current object** that is calling the method. It is how Python knows *which* object's data to use.

---

# Constructor (`__init__`)

- A normal function can take input directly via parameters when you *call* it.
- But a class is not "called" directly with custom data the same way — instead, Python gives us a special method called the **constructor**: `__init__`.
- The constructor **runs automatically** the moment an object is created, and it is used to initialize (set up) the object's data.

```python
class Bag:
    def __init__(self, material, zips, pockets):
        self.mat = material
        self.zips = zips
        self.pock = pockets
        print(self.mat)
        print(self.zips)
        print(self.pock)

reebok = Bag("leather", 3, 2)
# Output:
# leather
# 3
# 2

print(reebok.mat)   # leather (accessing stored data later, anytime)
```

- `self` is used to refer to **that specific object's location in memory** — so each object can store its own separate copy of data.

```python
bag1 = Bag("leather", 3, 2)
bag2 = Bag("cotton", 5, 4)

print(bag1.mat)   # leather  → bag1's own data
print(bag2.mat)   # cotton   → bag2's own data (completely separate from bag1)
```

---

# Types of Attributes and Methods

## Types of Attribute

| Type | Defined as | Belongs to |
|---|---|---|
| **Class Attribute** | Normal variable written directly inside class | Shared by ALL objects |
| **Instance Attribute** | Created using `self.name` inside `__init__` (usually) | Unique to EACH object |

```python
class Animal:
    a = 12              # class attribute (same for every object)

    def __init__(self, name):
        self.name = name   # instance attribute (different for every object)

    def hello(self):
        print("Hello Guys")

obj1 = Animal("Lion")
obj2 = Animal("Tiger")

print(obj1.a, obj1.name)   # 12 Lion
print(obj2.a, obj2.name)   # 12 Tiger   <- same 'a', different 'name'
```

## Types of Method

### 1. Instance Method
- Works **with the object** (instance) of the class.
- Can access and modify instance attributes.
- Always takes `self` as the first parameter.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def hello(self):           # instance method
        print(f"Hello, my name is {self.name}")
```

### 2. Class Method
- Works **with the class itself**, not a specific object.
- Needs the `@classmethod` decorator.
- Takes `cls` (not `self`) as the first parameter.
- Useful when you want to access/modify something that belongs to the whole class, not just one object.

```python
class Animal:
    a = 12   # class attribute

    def __init__(self, name):
        self.name = name

    def hello(self):
        print(f"Hello Guys, I am {self.name}")

    @classmethod
    def details(cls):
        print(f"This class attribute 'a' = {cls.a}")

obj = Animal("Lion")
obj.details()          # This class attribute 'a' = 12
Animal.details()       # Also works without creating an object!
```

### 3. Static Method
- Doesn't access the class (`cls`) or the instance (`self`) at all.
- Needs the `@staticmethod` decorator.
- It behaves just like a normal standalone function, but is logically grouped inside the class for organization.

```python
class Animal:
    a = 12

    def __init__(self, name):
        self.name = name

    def hello(self):
        print(f"Hello Guys, I am {self.name}")

    @classmethod
    def details(cls):
        print("This is a class method")

    @staticmethod
    def speak():
        print("Hello, how are you? I am a static method")

obj = Animal("Lion")
obj.speak()        # Hello, how are you? I am a static method
Animal.speak()      # Also works directly via the class
```

---

# Inheritance

- In real life, inheritance means a property/possession passed down to an heir (e.g., from parent to child).
- In Python, this concept works **between classes**.
- Inheritance allows a **child class** to automatically get the attributes and methods of a **parent class**.

**Benefits of using inheritance:**
- ✅ Code reusability (don't repeat the same code)
- ✅ Organized structure
- ✅ Easy to maintain and extend

```python
class Parent:
    def __init__(self, speak, name):
        self.speak = speak
        self.name = name
        print(self.speak)

    def greet(self):
        print(f"Hello, my name is {self.name}")

class Son(Parent):
    pass   # Son inherits everything from Parent, adds nothing new

obj1 = Parent("Hello, I am parent", "Dinesh")
obj2 = Son("Hello, I am son", "Navya")

obj1.greet()   # Hello, my name is Dinesh
obj2.greet()   # Hello, my name is Navya  → Son used Parent's method!
```

> [!warning] Common mistake (fixed from original notes)
> Don't name a method the same as an attribute (e.g., `self.name` and a method called `name`) — it will cause conflicts. Use different names like `self.name` (attribute) and `greet()` (method).

## Constructor in Inheritance

If a parent class has a constructor (`__init__`), and the child class doesn't define its own, the **child automatically uses the parent's constructor**.

```python
class Parent:
    def __init__(self, speak, name):
        self.speak = speak
        self.name = name
        print(self.speak)

    def greet(self):
        print(f"Hello, my name is {self.name}")

class Son(Parent):
    pass   # No own constructor → uses Parent's constructor automatically

obj = Son("Hello, I am the son", "Navya")
obj.greet()   # Hello, my name is Navya
```

---

## Types of Inheritance

### 1. Single Inheritance
- One child class inherits from **one** parent class.
- This is what we saw in all examples above.

```python
class Parent:
    def info(self):
        print("I am the parent")

class Child(Parent):
    pass
```

### 2. Multilevel Inheritance
- A chain: **Grandparent → Parent → Child**.
- Each class in the chain passes its features further down.

> [!note] Correction from original notes
> The original example had **bugs**: `details()` was wrongly indented inside `__init__`, and `super().details()` was called without `self`. Here's the corrected version:

```python
class BagFactory:
    def __init__(self, material, zips, pockets):
        self.material = material
        self.zips = zips
        self.pockets = pockets

    def details(self):
        print("Your bag details are:")
        print(self.material)
        print(self.zips)
        print(self.pockets)


class Reebok(BagFactory):              # Reebok inherits from BagFactory
    def __init__(self, material, zips, pockets, color):
        super().__init__(material, zips, pockets)   # call parent constructor
        self.color = color

    def details(self):
        super().details()    # reuse parent's method
        print(self.color)


class Campus(Reebok):                  # Campus inherits from Reebok → which inherits from BagFactory
    def __init__(self, material, zips, pockets, color, size):
        super().__init__(material, zips, pockets, color)
        self.size = size

    def details(self):
        super().details()
        print(self.size)

bag1 = BagFactory("Nylon", 3, 4)
bag2 = Reebok("Suede", 5, 6, "red")
bag3 = Campus("Canvas", 2, 3, "blue", "Large")

bag3.details()
# Your bag details are:
# Canvas
# 2
# 3
# blue
# Large
```

> [!tip] What is MRO (Method Resolution Order)?
> MRO is the order in which Python looks for a method/attribute across a chain of classes — usually **child → parent → grandparent**, in the order they are inherited. You can check it using `ClassName.__mro__`.

### 3. Multiple Inheritance
- A single child class inherits from **two or more parent classes at the same time**.

> [!note] Correction from original notes
> The original example called `super().__init__()` twice, which is wrong — it only calls the **first** parent's constructor twice, never reaching `Humans`. The correct way is to call each parent's `__init__` directly using the class name:

```python
class Animal:
    def __init__(self, name):
        self.name = name

class Humans:
    def __init__(self, id):
        self.id = id

class Robot(Humans, Animal):
    def __init__(self, id, name):
        Humans.__init__(self, id)     # explicitly call Humans constructor
        Animal.__init__(self, name)   # explicitly call Animal constructor

robo = Robot(12, "Dinesh")
print(robo.id)     # 12
print(robo.name)   # Dinesh
```

---

# Polymorphism (Detailed)

- Polymorphism means **"many forms"**.
- It allows the **same method name** to behave **differently** depending on the object/class calling it.

```python
class Animal:
    def speak(self):
        print("Animals make different sounds")

class Human:
    def speak(self):
        print("We humans can speak in words")

obj1 = Animal()
obj2 = Human()

obj1.speak()   # Animals make different sounds
obj2.speak()   # We humans can speak in words
```

## Types of Polymorphism in Python

Python supports **2 main types** practically (unlike Java/C++, which support 3 — Python does **not** support true Method Overloading).

### ❌ Method Overloading (not really supported in Python)
- Method Overloading means having multiple methods with the **same name** but **different parameters** in the same class.
- In Python, if you define the same method name twice, the **latest definition overwrites the previous one** — only the last one is kept.

```python
class Demo:
    def show(self, a):
        print("One argument:", a)

    def show(self, a, b):     # this overwrites the above method completely
        print("Two arguments:", a, b)

d = Demo()
d.show(1, 2)     # Works
# d.show(1)      # ❌ Error - the single-argument version no longer exists
```

### ✅ Method Overriding (fully supported)
- A **child class redefines** a method that already exists in its **parent class**, with the **same name**.
- Python decides **at runtime** which version to run, based on the actual object's type.

```python
class Animal:
    a = 10

    def __init__(self, name):
        self.name = name

    def details(self):
        print(f"Your name is {self.name}")

class Human(Animal):
    b = 12

    def details(self):   # overriding parent's details() method
        print(f"Your info is {self.name}, and that's all we have")

obj = Human("Harsh")
obj.details()     # Your info is Harsh, and that's all we have
print(obj.a)       # 10 (inherited class attribute)
```

> [!tip] Want to still use the parent's version?
> Use `super().details()` inside the child's method to call the parent's original version too.

---

# Encapsulation (Detailed)

- Encapsulation means **bundling data and the functions that act on that data together inside one class**.
- It also means **hiding internal details**, and only showing what is necessary.

**Benefits:**
- 🔒 Keeps data safe from accidental changes
- 🧹 Makes code clean and easy to use
- 🎛️ Gives control over what others can access or modify

## Access Modifiers in Python

| Modifier | Syntax | Accessible from outside? |
|---|---|---|
| **Public** | `name` | ✅ Yes, freely |
| **Protected** | `_name` | ⚠️ Technically yes, but convention says "don't touch unless you're a subclass" |
| **Private** | `__name` | ❌ No, only accessible inside the same class |

> [!info] Important note
> Python does **not truly enforce** private/protected access like Java or C++ — it's mostly a **naming convention** for other developers. However, Python does apply **name mangling** to `__private` attributes (e.g., `__number` internally becomes `_Factory__number`), making accidental outside access harder.

```python
class Factory:
    name = "Kia"              # public class attribute
    _old = 18                 # protected (just a convention, mostly for other devs)
    __number = 915865445351   # private class attribute
    __a = 20                  # private class attribute

    def __init__(self, type_, tyre, color, number):
        self.color = color        # public instance attribute
        self.__type = type_       # private instance attribute
        self.__tyre = tyre        # private instance attribute
        self.__number = number    # private instance attribute

    def detail(self):             # public method
        print(f"Hello, your details are: {self.color}, {self.__type}, {self.__tyre}")

    def __info(self):             # private method
        print(f"Mobile Number: {self.__number}")

    @classmethod
    def info(cls):
        print(cls.__a)

obj = Factory("Navya", "MRF", "black", 12)

obj.name = "NavtraX"     # ✅ allowed (public)
obj.detail()              # ✅ allowed (public method)
obj.info()                # ✅ allowed (classmethod)

print(obj.name)            # NavtraX
print(obj._old)            # 18 (protected, technically accessible)

# obj.__type = "A"         # ❌ This creates a NEW attribute, doesn't change original __type
# obj.__info()              # ❌ AttributeError - private method not accessible directly
# print(obj.__number)       # ❌ AttributeError - private attribute not accessible directly
```

---

# Abstraction (Detailed)

- An **Abstract Class** is a class that contains **one or more abstract methods**.
- An **abstract method** is a method that is **declared but not implemented** in the abstract (parent) class — every subclass is **forced** to provide its own implementation.
- To create abstract classes, Python provides the `abc` module (`ABC` = Abstract Base Class).

```python
from abc import ABC, abstractmethod

class Enforce(ABC):
    @abstractmethod
    def engine(self):
        pass

# class Bike(Enforce):
#     pass
# bike_obj = Bike()
# ❌ Error: Can't instantiate abstract class Bike
# without an implementation for abstract method 'engine'

class Car(Enforce):
    def engine(self):                 # implementation provided
        print("Car engine started")

class Truck(Enforce):
    def engine(self):                 # implementation provided
        print("Truck engine started")

car_obj = Car()
car_obj.engine()     # Car engine started

truck_obj = Truck()
truck_obj.engine()   # Truck engine started
```

> [!tip] Why use Abstraction?
> It forces every subclass to implement certain required methods, ensuring **consistency** across all child classes, while hiding *how* each one implements it.

---

# Dunder Methods (Magic Methods)

- **Dunder methods** ("Double UNDERscore") are special built-in methods that start and end with double underscores, like `__init__`, `__str__`, `__add__`, `__len__`, etc.
- They get **called automatically** when you perform certain actions on an object (like printing it, adding two objects, checking its length, etc.)
- They help you:
	- Customize the behavior of your class
	- Make your custom objects behave like Python's built-in types (strings, lists, numbers, etc.)

```python
class Human:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Hello, my name is {self.name}"

obj = Human("Dinesh")

print(obj)         # Hello, my name is Dinesh   (calls __str__ automatically)
print(obj.name)    # Dinesh
```

**Without `__str__`, printing an object would show something ugly like:**
```
<__main__.Human object at 0x000001BC8D3A86E0>
```

## A Few More Useful Dunder Methods

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Point({self.x}, {self.y})"

    def __add__(self, other):              # called when using '+' between two objects
        return Point(self.x + other.x, self.y + other.y)

    def __len__(self):                      # called when using len()
        return 2   # since a point has 2 coordinates

p1 = Point(1, 2)
p2 = Point(3, 4)

p3 = p1 + p2          # calls __add__
print(p3)              # Point(4, 6)
print(len(p1))          # 2
```

| Dunder Method | Triggered by |
|---|---|
| `__init__` | Creating an object |
| `__str__` | `print(obj)` |
| `__add__` | `obj1 + obj2` |
| `__len__` | `len(obj)` |
| `__eq__` | `obj1 == obj2` |

---

# Quick Summary (Cheat Sheet)

| Concept | One-line meaning |
|---|---|
| Class | Blueprint for creating objects |
| Object | Actual instance created from a class |
| `self` | Refers to the current object |
| Constructor (`__init__`) | Runs automatically when object is created |
| Class Attribute | Shared across all objects |
| Instance Attribute | Unique to each object |
| Instance Method | Works with object data (`self`) |
| Class Method | Works with class data (`cls`) |
| Static Method | Independent function inside a class |
| Inheritance | Child class reuses parent class code |
| Polymorphism | Same method name, different behavior |
| Encapsulation | Data hiding + bundling |
| Abstraction | Hide complexity, show only essentials |
| Dunder Methods | Special methods triggered by built-in operations |

---
