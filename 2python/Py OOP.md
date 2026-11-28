# 🐍 Python — OOPS Notes

> Handwritten notes converted to Markdown. Same order and same examples as my notebook.
> 
> - ⚠️ **Correction**: something in the original notes was wrong or would not run
> - ➕ **Extra**: a small detail added on top of the original notes

---

## 📑 Index

1. [Class and Object](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#1-class-and-object)
2. [Local & Global Variable](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#2-local--global-variable)
3. [OOPS: Principles](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#3-oops--object-oriented-programming)
4. [Class is a Definition of an Object (Rectangle)](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#4-class-is-a-definition-of-an-object)
5. [Writing the Rectangle Class](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#5-writing-the-rectangle-class)
6. [Constructor and `self`](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#6-constructor-and-self)
7. [Default Arguments & `self` = Object Reference](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#7-default-arguments--self-has-the-reference-of-the-object)
8. [Instance & Instance Variable](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#8-instance--instance-variable)
9. [Class Variables and Methods](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#9-class-variables-and-methods)
10. [Static Methods](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#10-static-methods)
11. [Property Method (Getter / Setter)](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#11-property-method)
12. [Inheritance](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#12-inheritance)
13. [Data Hiding: Public / Protected / Private](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#13-data-hiding)
14. [Inner (Nested) Classes](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#14-inner-classes--nested-class)
15. [Polymorphism](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#15-polymorphism)
16. [Duck Typing & `hasattr`](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#16-duck-typing--hasattr)
17. [Function as Objects & Nested Function](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#17-function-as-objects)
18. [User Defined Exception](https://claude.ai/chat/f1415451-6957-4e92-a646-577fb369b6c1#18-user-defined-exception)

---

## 1. Class and Object

### ➡️ Object / Instance

An **object (instance)** is a _thing_ with **attributes**.

```
                              Attributes
                          ┌──▶ Its variables / data
     An object has ───────┤
                          └──▶ Its behaviour
                               (methods / functions)
```

**Example: Phone**

```
                 ┌──▶ Made of materials like silicon, chips, etc.   (data)
     Phone ──────┤
                 └──▶ function / method to make a phone call        (behaviour)
```

### ➡️ Class → **Blueprint of an object**

- There can be **many objects of a class**
- i.e. **many instances of a class**
- An active event / work case is an object _(like a case in PEGA: the case type is the class, each running case is an object)_

**Example**

```
   Motorola Phones   ◀── class (blueprint)
        │
        ├──▶ Phone 1  ┐
        ├──▶ Phone 2  ├── objects / instances
        └──▶ Phone 3  ┘
```

```mermaid
flowchart TD
    C["class: MotorolaPhone (blueprint)"] --> P1["object: Phone 1"]
    C --> P2["object: Phone 2"]
    C --> P3["object: Phone 3"]
```

---

## 2. Local & Global Variable

- **Global variable**: defined outside every function and usable everywhere.
- **Local variable**: defined inside a function and usable only inside that function.

```python
g = 5.25            # global variable

def fun():
    a = 10          # local variable
    print(a)        # 10
    print(g)        # 5.25  (reading a global is allowed)

fun()
print(g)            # 5.25
```

### To change the global value inside a function → use `global g`

```python
g = 5.25

def fun():
    global g        # 👈 "I mean the GLOBAL g"
    g = 100         # changes the global variable
    print(g)        # 100

fun()
print(g)            # 100  ✅ global value changed
```

```
 Without `global g`                 With `global g`
 ┌───────────────────────┐          ┌───────────────────────┐
 │ global scope  g = 5.25│          │ global scope  g = 100 │◀─┐
 │  ┌─────────────────┐  │          │  ┌─────────────────┐  │  │
 │  │ fun()  g = 100  │  │          │  │ fun()  global g │──┼──┘
 │  │ (new LOCAL g)   │  │          │  │        g = 100  │  │
 │  └─────────────────┘  │          │  └─────────────────┘  │
 └───────────────────────┘          └───────────────────────┘
   print(g) → 5.25                     print(g) → 100
```

> ⚠️ **Correction:** In my notes, `fun()` did `print(g)` first and then `g = 100` **inside the same function**, with the output written as `10, 5.25, 100, 5.25`. Python doesn't work like that. If a function **assigns** to `g` anywhere, `g` is treated as **local for the whole function**, so the earlier `print(g)` raises: `UnboundLocalError: cannot access local variable 'g' where it is not associated with a value`

```python
g = 5.25
def fun():
    print(g)    # ❌ UnboundLocalError
    g = 100     # this line makes g local for the WHOLE function
```

> Either only _read_ the global, or declare `global g` at the top of the function before using it.

> ⭐ **Note:** Declare the variable **before the function call**. The global must exist before `fun()` runs and reads it.

### `locals()` and `globals()`

```python
print(locals())     # prints the local variables as a dictionary
print(globals())    # prints the global variables as a dictionary
```

> ⚠️ **Correction:** It's `globals()` with an **s**, not `global()`. `global` (no s) is a keyword, not a function.

> ➕ **Extra:** `globals()['g'] = 100` also changes a global variable from inside a function.

---

## 3. OOPS → Object Oriented Programming

### Principles of Object Oriented Programming

|#|Principle|One-line meaning|
|---|---|---|
|1|**Encapsulation**|Wrapping data + methods together inside a class|
|2|**Abstraction**|Using functions without knowing how they work inside|
|3|**Inheritance**|A child class reuses a parent class's properties and methods|
|4|**Polymorphism**|One name / operator, many forms|

### Encapsulation

```
  Class contains
     • properties / data members   ┐
                                   ├──▶  Class encapsulates properties
     • methods / functions         ┘     and methods = ENCAPSULATION
```

```
 ┌──────────── class (capsule) ────────────┐
 │   data:     length, breadth             │
 │   methods:  area(), perimeter()         │
 └─────────────────────────────────────────┘
```

### Abstraction

**Abstraction** → using the functions **without knowing the working** (the implementation is hidden).

- Can be used anywhere (write once, reuse)

> ➕ **Extra:** Example: you call `len(my_list)` or `list.sort()` without knowing the algorithm inside. In Python, formal abstraction uses the `abc` module (`ABC` + `@abstractmethod`).

---

## 4. Class is a Definition of an Object

### Example: Rectangle

```
      ┌──────────────────┐  ▲
      │                  │  │ b
      │                  │  │
      └──────────────────┘  ▼
      ◀─────── l ────────▶
```

```
 class Rectangle
     │
     ├──▶ properties / variables
     │        ├── l = length
     │        └── b = breadth
     │
     └──▶ methods() / functions()
              ├── area()       →  l × b
              └── perimeter()  →  2 (l + b)
```

### Writing a class & object

```python
r = Rectangle()     # object
```

```
   ┌───┐             ┌──────────────┐
   │ r │ ──────────▶ │ length = 10  │
   └───┘             ├──────────────┤
  (reference)        │ breadth = 5  │
                     ├──────────────┤
                     │ area()       │
                     ├──────────────┤
                     │ perimeter()  │
                     └──────────────┘
                       object in memory
```

---

## 5. Writing the Rectangle Class

```python
class Rectangle:

    def __init__(self):             # Constructor: function to INITIALISE
        self.length = 10            #   variables / properties / fields
        self.breadth = 5

    def area(self):                 # ┐
        return self.length * self.breadth   # │ Methods / functions
                                            # │
    def perimeter(self):                    # │
        return 2 * (self.length + self.breadth)  # ┘
```

- `def __init__(self):` is called **by default** when the object is created. It creates the properties of the class.

> ⚠️ **Correction:** In `perimeter` my notes had `self.breath`. It should be `self.breadth`, otherwise you get `AttributeError`.

### Creating an object

```python
r = Rectangle()
print(r.area())         # 50
print(r.perimeter())    # 30
```

---

## 6. Constructor and `self`

```python
r = Rectangle()
```

When you **create an object**, `def __init__(self)` is **automatically called**. It is the **initialize function**.

> `__init__` method is a **constructor** in Python.

```python
def __init__(self):         # ┐
    self.length = 10        # ├── constructor
    self.breadth = 5        # ┘
```

> **`self` is the reference (object name) of the object created.**

#### 🐍 Understanding `self` in Python

---

#### What is `self`?

`self` is **the object a method is currently working on**.

Think of it as the word **"me"** or **"my"** inside the class.

> 💡 **Analogy:** A class is like a form that says _"My name is ___"_. Everyone fills in the same form, but "my" means a different person each time. `self` works the same way: it points to **whichever object is using the method right now**.

---

#### Example: Rectangle

```python
class Rectangle:
    def __init__(self, l, b):
        self.length = l      # "MY length = l"
        self.breadth = b     # "MY breadth = b"

    def area(self):
        return self.length * self.breadth   # "MY length × MY breadth"


r1 = Rectangle(10, 5)
r2 = Rectangle(3, 2)

print(r1.area())   # 50  → here self = r1
print(r2.area())   # 6   → here self = r2
```

```
   r1 ──▶ ┌──────────────┐          r2 ──▶ ┌──────────────┐
          │ length  = 10 │                 │ length  = 3  │
          │ breadth = 5  │                 │ breadth = 2  │
          └──────────────┘                 └──────────────┘

   r1.area()  →  self = r1  →  10 × 5 = 50
   r2.area()  →  self = r2  →   3 × 2 = 6
```

---

#### What Python Does Behind the Scenes

When you write:

```python
r1.area()
```

Python internally converts it to:

```python
Rectangle.area(r1)
```

#### Step by step

1. Python sees `r1` and checks which class it belongs to → `Rectangle`
2. It finds the method `area` inside that class
3. It calls the method and **passes `r1` as the first argument** → `self = r1`

```
   r1.area()
      │
      ▼
   Rectangle.area(r1)
                  │
                  ▼
   def area(self):      ← self receives r1
```

#### Try it yourself: both give the same result

```python
r1 = Rectangle(10, 5)

print(r1.area())            # 50
print(Rectangle.area(r1))   # 50  (same thing, done manually)
```

---

#### With Extra Arguments

`self` **always comes first**, then the other arguments.

```python
class Rectangle:
    def __init__(self, l, b):
        self.length = l
        self.breadth = b

    def resize(self, new_length):
        self.length = new_length


r1 = Rectangle(10, 5)
r1.resize(20)
print(r1.length)    # 20
```

```
   r1.resize(20)   ──▶   Rectangle.resize(r1, 20)
                                          │    │
                                        self  new_length
```

---

#### Why is `self` Needed?

|Without `self`|With `self`|
|---|---|
|`length = l`|`self.length = l`|
|Creates a **local variable**|Stores the value **inside the object**|
|Lost when `__init__` ends|Stays with the object|
|Can't be used in other methods|Usable in `area()`, `perimeter()` and other methods|

```python
class Wrong:
    def __init__(self, l):
        length = l              # ❌ local variable, lost after __init__

    def show(self):
        print(length)           # ❌ NameError: name 'length' is not defined


class Right:
    def __init__(self, l):
        self.length = l         # ✅ stored in the object

    def show(self):
        print(self.length)      # ✅ works
```

---

#### Common Error: Forgetting `self`

```python
class Rectangle:
    def area():                 # ❌ no self
        return 10 * 5

r = Rectangle()
r.area()
```

```
TypeError: Rectangle.area() takes 0 positional arguments but 1 was given
```

**Why?** Python passes the object anyway (`Rectangle.area(r)`), but the method has no parameter to receive it.

---

#### Proof: `self` and the Object Are the Same

```python
class Demo:
    def check(self):
        print(id(self))

d = Demo()
print(id(d))     # e.g. 140234567890
d.check()        # 140234567890  ← same id, so self IS d
```

---

####  Key Points

- `self` = **"this particular object"**
- `obj.method()` → Python runs `ClassName.method(obj)`
- `self` must be the **first parameter** of every instance method
- `self.variable` → an **instance variable** (each object has its own copy)
- `self` is a **convention, not a keyword**. You could name it anything, but always use `self`.
- Class methods use `cls` instead, and static methods have neither `self` nor `cls`.

> ➕ **Extra:** Technically `__new__` _creates_ the object and `__init__` _initialises_ it. In everyday Python, `__init__` is what people call the constructor.

---

## 7. Default Arguments & `self` has the Reference of the Object

```python
class Rectangle:

    def __init__(self, l=10, b=5):      # l=10, b=5 → default arguments
        self.length = l
        self.breadth = b

    def area(self):
        return self.length * self.breadth
```

### Objects

```python
r1 = Rectangle(10, 5)   # l=10, b=5
r2 = Rectangle(5)       # l=5,  b=5 (default)
r3 = Rectangle()        # l=10, b=5 (both default)

print(id(r1))           # e.g. 1234 → memory address of r1
```

```
   r1 ──▶ self ──▶ 1234   ┌ length = 10, breadth = 5 ┐
   r2 ──▶ self ──▶ 152    ┌ length = 5,  breadth = 5 ┐
   r3 ──▶ self ──▶ ...    ┌ length = 10, breadth = 5 ┐

   When r1.area() runs  →  self = r1   (id 1234)
   When r2.area() runs  →  self = r2   (id 152)
```

> **`self` has the reference of the object.** `r1.area()` is really `Rectangle.area(r1)`, so Python passes the object as `self` automatically.

> ⚠️ **Correction:** In the class line my notes had `class Rectangle` and in `area` they had `self.breath`. The correct names are `Rectangle` and `self.breadth`. Real `id()` values are big numbers like `140234…`. `1234` / `152` are just placeholders.

---

## 8. Instance & Instance Variable

### Instance

An **object is called an instance of a class**.

```
 r1 ── instance
 r2 ── instance
```

### Instance Variable

**Any variable with `self`** is an **instance variable**.

- ⊕ Should be defined in the `__init__` method
- ⊕ Can also be created in another `def` function, **but that function needs to be called** before you can use the variable
- ⊕ Can also be created from the main program:

```python
r1 = Rectangle()
r1.c = 30       # ✅ you can create a variable from outside
```

```python
class Rectangle:
    def __init__(self):
        self.length = 10            # instance variable (in __init__)

    def set_colour(self):
        self.colour = "red"         # instance variable created in a method

r = Rectangle()
# print(r.colour)   ❌ AttributeError: set_colour() not called yet
r.set_colour()
print(r.colour)     # ✅ red
```

> ➕ **Extra:** `r1.c = 30` creates `c` **only for `r1`**, not for `r2` or other objects. Each object has its own copy of instance variables. Use `r1.__dict__` to see them all.

---

## 9. Class Variables and Methods

> ⭐ **Class variable and static variable are the same.**

### Class Variables

- Information about the class, OR the **metadata of the class** (a "class of a class")

**Example 1: Architect**

```
                    ┌──▶ Architect blueprint  → class
   class of a class ┤
                    └──▶ Architect name
                         Project name
                         No. of houses        → class-level info
```

**Example 2: Rectangle**

```
   rectangle
      └──▶ No. of objects / rectangles created   → class variable
```

### Code

```python
class Rectangle:

    count = 0                       # ◀── Class variable
    class_var = 0

    def __init__(self, l=10, b=5):
        Rectangle.count += 1        # ◀── using class variable
        self.length = l
        self.breadth = b

    def area(self):
        return self.length * self.breadth

    @classmethod                    # ◀── decorator
    def func(cls):                  # ◀── class method (uses `cls`: best practice)
        cls.class_var += 1
        return cls.class_var
```

**Accessing**

```python
Rectangle.count     # ✅ class variable, via class name
Rectangle.func()    # ✅ class method, via class name
```

> ⚠️ **Correction:** My notes had `return = self.length * self.breadth`. There's no `=` after `return`: it's `return self.length * self.breadth`. They also said "Decorates"; the correct term is **Decorators**.

### Visualisation: shared vs own data

```
        ┌──────────── SHARED by all objects (class level) ────────────┐
        │                 count            class_var                  │
        │                 ┌───┐              ┌───┐                    │
        │                 │ 2 │              │ 0 │                    │
        │                 └───┘              └───┘                    │
        └─────────▲───────────────────────────────────────▲───────────┘
                  │                                       │
       ┌────┐     │                            ┌────┐     │
       │ r1 │─────┤                            │ r2 │─────┤
       └────┘     ▼                            └────┘     ▼
           ┌──────────────┐                        ┌──────────────┐
           │ l            │  own copy               │ l            │  own copy
           │ b            │                        │ b            │
           │ area()       │                        │ area()       │
           │ perimeter()  │                        │ perimeter()  │
           └──────────────┘                        └──────────────┘
```

> ➕ **Extra:** Doing `r1.count = 50` does **not** change the class variable. It creates a new _instance_ variable `count` on `r1` only. Always update class variables through the class name or `cls`.

---

## 10. Static Methods

**Static method:** a function that can be used **without creating an object**.

```python
class Rectangle:

    def __init__(self, l, b):
        self.length = l
        self.breadth = b

    @staticmethod                       # ◀── decorator
    def area(length, breadth):          # no self, no cls
        return length * breadth
```

**Calling**

```python
Rectangle.area(10, 7)       # 70, no object needed
```

> ⚠️ **Correction:** My notes were missing the `:` after `def area(length, breadth)`.

> ⭐ **Static methods and class methods should be called by class name.**

> ➕ **Extra:** They _can_ also be called through an object (`r.area(10, 7)` works), but calling by class name is the recommended style.

||Instance method|Class method|Static method|
|---|---|---|---|
|Decorator|none|`@classmethod`|`@staticmethod`|
|First parameter|`self` (object)|`cls` (class)|nothing|
|Can access instance data?|✅|❌|❌|
|Can access class data?|✅|✅|❌ (only by hard-coding the class name)|
|Called by|object|class name|class name|

---

## 11. Property Method

**Use case:** data validation, like _length / breadth should be positive_.

```python
class Rectangle:

    def __init__(self, l, b):
        self.length = l             # 👈 goes through the setter below
        self.breadth = b

    @property                       # ◀── getter (decorator)
    def length(self):
        return self._length

    @length.setter                  # ◀── setter (decorator)
    def length(self, l):
        if l >= 0:
            self._length = l
        else:
            self._length = 1        # invalid value → set to 1
```

```python
r = Rectangle(10, 5)
r.length = -9           # setter runs → -9 is invalid → _length = 1
print(r.length)         # getter runs → 1
```

```
   r.length = -9  ──▶  @length.setter  ──▶  check l >= 0 ? ── no ──▶ _length = 1
   print(r.length) ──▶ @property (getter) ──▶ return _length  ──▶ 1
```

> ⚠️ **Correction:** In my notes `@length.setter` was written **before** `@property`. The order must be:
> 
> 1. `@property` first (it creates the `length` property)
> 2. then `@length.setter`
> 
> Written the other way round, Python raises `NameError: name 'length' is not defined`.

> ⚠️ **Small note:** The condition `l >= 0` allows `0`. If length must be strictly _positive_, use `l > 0`.

> ➕ **Extra:** The underscore name `_length` is needed. If the setter did `self.length = l`, it would call itself forever (`RecursionError`).

---

## 12. Inheritance

```python
class Cuboid(Rectangle):                # Cuboid INHERITS from Rectangle

    def __init__(self, l, b, h):
        super().__init__(l, b)          # 👈 calling constructor of Parent class
        self.height = h
```

```
        ┌──────────────────────┐
        │  Rectangle (Parent)  │   length, breadth, area()
        └──────────▲───────────┘
                   │ inherits
        ┌──────────┴───────────┐
        │   Cuboid  (Child)    │   + height  (+ gets length, breadth, area())
        └──────────────────────┘
```

```mermaid
classDiagram
    Rectangle <|-- Cuboid
    class Rectangle {
        length
        breadth
        area()
    }
    class Cuboid {
        height
        volume()
    }
```

> ⚠️ **Correction:** My notes had `self.heigth`. The spelling is `self.height`. Also, `class Cuboid(self, l, b, h)` (crossed out in the notes) is wrong: the brackets after a **class** name hold the **parent class**, not parameters.

> ➕ **Extra:** Adding a method in the child:

```python
class Cuboid(Rectangle):
    def __init__(self, l, b, h):
        super().__init__(l, b)
        self.height = h

    def volume(self):
        return self.area() * self.height   # area() inherited from Rectangle

c = Cuboid(10, 5, 2)
print(c.volume())   # 100
```

---

## 13. Data Hiding

**Types of data**

|Type|Syntax|
|---|---|
|**Public** data|`var`|
|**Private** data|`__var` (2 underscores)|
|**Protected** data|`_var` (1 underscore)|

### Accessibility

||Inside class|Child class|Using object|
|---|:-:|:-:|:-:|
|**Private** `__var`|✅|❌|❌|
|**Protected** `_var`|✅|✅|✅ _(allowed, but shouldn't)_|
|**Public** `var`|✅|✅|✅|

> ⭐ **Protected data should be treated as private** (recommended).

> ⚠️ **Correction:** My notes said "protected data issues only a warning". Python itself gives **no warning or error** when you use `_var` from outside. It's purely a **naming convention**. Only IDEs / linters (PyCharm, pylint) show a warning.

> ➕ **Extra:** Private isn't 100% private either. Python does **name mangling**: `__pvt` inside class `Parent` is stored as `_Parent__pvt`. So `obj._Parent__pvt` still works from outside, but you shouldn't use it.

### Example: Parent / Child

```python
class Parent:

    def __init__(self, a, b):
        self.var = a                # public
        self.__pvt = b              # private

    def show(self):
        print(self.__pvt)           # ✅ private is accessible INSIDE the class

class Child(Parent):

    def __init__(self, a, b):
        super().__init__(a, b)

    def display(self):
        print(self.var)             # ✅ public is accessible in the child
        # print(self.__pvt)         # ❌ AttributeError: private not accessible in the child
```

```python
c = Child(10, 20)
c.display()     # 10
c.show()        # 20  ← works because show() is a Parent method
# c.__pvt       # ❌ AttributeError
```

> ⚠️ **Correction:** My notes had `self.super().__init__(a, b)` and `self.print(...)`. The correct forms are `super().__init__(a, b)` and `print(...)`: `super()` and `print()` are not attributes of `self`. Also add `:` after `def __init__(self, a, b)` and `def display(self)`.

---

## 14. Inner Classes / Nested Class

A **class defined inside another class**.

```python
class Outer:

    def __init__(self):
        self.in_obj = self.Inner()      # creating Inner object inside Outer

    def show(self):
        self.in_obj.display()

    class Inner:

        def __init__(self):
            self.idata = 'Inner Data'

        def display(self):
            print(self.idata)
```

```python
o = Outer()
o.show()            # Inner Data
```

```
  ┌──────────────── Outer ────────────────┐
  │  in_obj ───────────┐                  │
  │  show()            │                  │
  │                    ▼                  │
  │   ┌──────────── Inner ────────────┐   │
  │   │  idata = 'Inner Data'         │   │
  │   │  display()                    │   │
  │   └───────────────────────────────┘   │
  └───────────────────────────────────────┘
```

> ➕ **Extra:** You can also create an inner object directly: `i = Outer.Inner()`.

---

## 15. Polymorphism

_(Revise from YouTube)_

**Poly** = many, **morph** = forms → _one thing, many forms._

```
 Polymorphism
     ├──▶ Duck Typing
     ├──▶ Method Overloading
     ├──▶ Method Overriding
     └──▶ Operator Overloading
```

### Operator Overloading

```python
'Hello' + 'World'       # → 'HelloWorld'   (joins strings)
3 + 2                   # → 5              (adds numbers)
(1+2j) + (2+3j)         # → (3+5j)         (adds complex numbers)
```

> **The `+` operator performs multiple functions. This is operator overloading.**

> ➕ **Extra:** Overloading `+` for your own class using the magic method `__add__`:

```python
class Rectangle:
    def __init__(self, l, b):
        self.length = l
        self.breadth = b

    def __add__(self, other):
        return Rectangle(self.length + other.length,
                         self.breadth + other.breadth)

r = Rectangle(1, 2) + Rectangle(3, 4)
print(r.length, r.breadth)    # 4 6
```

> Others: `__sub__` (-), `__mul__` (*), `__eq__` (==), `__lt__` (<), `__str__` (print).

> ➕ **Extra: Method Overriding**: the child class redefines a parent method with the same name:

```python
class Animal:
    def sound(self): print("Some sound")

class Dog(Animal):
    def sound(self): print("Bark")     # overrides Animal.sound

Dog().sound()    # Bark
```

> ⚠️ **Note on Method Overloading:** Python does **not** support true method overloading (same name, different parameters). If you define `add()` twice, the **last one wins**. In Python you get the same effect with default arguments or `*args`:

```python
def add(a, b=0, c=0):
    return a + b + c

add(1)        # 1
add(1, 2)     # 3
add(1, 2, 3)  # 6
```

---

## 16. Duck Typing & `hasattr`

```python
if hasattr(pet, 'walk'):
    pet.walk()
```

`hasattr(pet, 'walk')` checks whether the object (`pet`) has the attribute (function or variable) `'walk'`.

> ➕ **Extra: Duck typing:** _"If it walks like a duck and quacks like a duck, it's a duck."_ Python doesn't care about an object's class, only whether it has the method you need.

```python
class Dog:
    def walk(self): print("Dog walks")

class Robot:
    def walk(self): print("Robot walks")

class Fish:
    def swim(self): print("Fish swims")

for pet in [Dog(), Robot(), Fish()]:
    if hasattr(pet, 'walk'):
        pet.walk()          # Dog walks, Robot walks (Fish skipped)
```

---

## 17. Function as Objects

> **A function is an object.**

```python
print(print.__doc__)    # functions have attributes, e.g. their docstring
```

⭐ **You can assign a function to a variable**

```python
show = print
show('Hello')           # ✅ this will work → Hello

take = input
take('Var')             # ✅ works like input('Var')
```

```
   print ──┐
           ├──▶  [ built-in function object ]
   show  ──┘        (two names, same object)
```

### ➡️ Nested Function

```python
def Outer():
    def Inner():
        print('Inner')
    print('Outer')
    Inner()             # 👈 must call Inner, otherwise it never runs

Outer()
# Outer
# Inner
```

> ⚠️ **Correction:** In my notes `Inner()` was defined but **never called**, so only `Outer` would print. `Inner()` has to be called inside `Outer()`. You can't call `Inner()` from outside: it's local to `Outer`.

---

## 18. User Defined Exception

⭐ **Any user-defined exception should be a child of the parent `Exception` class.**

**Simplest form**

```python
class Negative(Exception):
    pass
```

**With a custom message**

```python
class NegativeError(Exception):

    def __init__(self):
        self.msg = '-ve Dimensions'
        super().__init__(self.msg)      # ➕ good practice

    def __str__(self):
        return self.msg
```

> ➕ **Extra: raising and catching it**, tied to the Rectangle example:

```python
class Rectangle:
    def __init__(self, l, b):
        if l < 0 or b < 0:
            raise NegativeError()     # 👈 raise the custom exception
        self.length = l
        self.breadth = b

try:
    r = Rectangle(-5, 3)
except NegativeError as e:
    print("Error:", e)               # Error: -ve Dimensions
```

```
   Exception  (Python built-in parent)
       ├── ValueError
       ├── TypeError
       ├── ...
       └── NegativeError   ◀── our user-defined exception
```

---

## 🧾 Quick Revision Sheet

|Concept|Key point|
|---|---|
|Class|Blueprint of an object|
|Object / Instance|Thing created from a class: has data + behaviour|
|`__init__`|Constructor, called automatically when the object is created|
|`self`|Reference to the current object|
|Instance variable|`self.x`: separate copy per object|
|Class / static variable|Defined in the class body: shared by all objects|
|`@classmethod`|Takes `cls`, works on class data|
|`@staticmethod`|No `self` / `cls`, a plain function inside the class|
|`@property` / `.setter`|Getter/setter for validation; `@property` comes **first**|
|Inheritance|`class Child(Parent)` + `super().__init__()`|
|Public / `_protected` / `__private`|`_` is convention only, `__` uses name mangling|
|Polymorphism|Duck typing, overriding, operator overloading (`__add__`); no true overloading|
|`global`|Needed to _change_ a global variable inside a function|
|Custom exception|`class MyError(Exception)`, then `raise MyError()`|