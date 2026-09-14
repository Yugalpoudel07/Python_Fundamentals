# 14 — Object-Oriented Programming (OOP)

> Written notes. The runnable version with experiments and outputs is in
> [`notebooks/14_OOPs.ipynb`](../notebooks/14_OOPs.ipynb).

## What is OOP?

**Object-Oriented Programming (OOP)** is a programming paradigm that organizes code around **classes**
(blueprints) and **objects** (instances) that bundle together data (attributes) and behavior (methods).

### Advantages & the DRY Principle

- **Structure**: Groups related variables and functions into logical units.
- **Maintainability**: Makes code easier to debug, extend, and test in isolation.
- **DRY (Don't Repeat Yourself)**: Eliminates code duplication by sharing common functionality through
  methods, inheritance, and modular classes.

---

## Classes and Objects

- A **class** is a user-defined prototype or blueprint defining what attributes and methods its instances will have.
- An **object** is an individual instance created from that class.

```python
class MyClass:
    x = 5                   # class attribute

p1 = MyClass()              # object instantiation
print(p1.x)                 # 5
```

---

## The `__init__()` Method and `self`

The `__init__()` method is Python's instance initializer (constructor). It is executed automatically
whenever a new object is created from the class.

```python
class Person:
    def __init__(self, name, age):
        self.name = name    # instance attribute
        self.age = age

p1 = Person("Linus", 20)
print(p1.name, p1.age)      # Linus 20
```

### The `self` Parameter

- `self` represents the **current instance** of the class.
- When you call `p1.greet()`, Python automatically translates it under the hood to `Person.greet(p1)`.
- It must be the first parameter in any instance method definition. By convention, PEP 8 strictly recommends always naming it `self`.

---

## Instance Methods and Modifying Properties

Methods are functions defined inside a class that operate on instance data via `self`.

```python
class Person:
    def __init__(self, name):
        self.name = name

    def greet(self):
        print(f"Hello, my name is {self.name}")

p = Person("Emil")
p.greet()                   # Hello, my name is Emil

p.name = "Tobias"           # properties can be modified directly
del p.name                  # properties can be deleted
```

---

## Inheritance

Inheritance allows a child (derived) class to inherit attributes and methods from a parent (base) class.

```python
class Animal:
    def eat(self):
        print("Eating...")

class Dog(Animal):
    def bark(self):
        print("Barking...")

d = Dog()
d.eat()                     # inherited from Animal
d.bark()                    # defined in Dog
```

### Forms of Inheritance

| Type | Structure | Description |
|---|---|---|
| **Single** | `A → B` | One child inherits from one parent |
| **Multilevel** | `A → B → C` | A child inherits from a class that is itself a child |
| **Multiple** | `A, B → C` | One child inherits directly from multiple parents |
| **Hierarchical** | `A → B, C` | Multiple children inherit from the same parent |

### Multiple Inheritance & MRO

When a class inherits from multiple parents, Python determines attribute search order using
**Method Resolution Order (MRO)** (via the C3 Linearization algorithm).

```python
class Father:
    def show(self):
        print("Father show")

class Mother:
    def show(self):
        print("Mother show")

class Child(Father, Mother):
    pass

c = Child()
c.show()                    # prints "Father show" (left-to-right lookup)
print(Child.mro())          # [Child, Father, Mother, object]
```

### The `super()` Function

`super()` delegates method calls to the parent or next class in the MRO without naming it explicitly:

```python
class Parent:
    def __init__(self, name):
        self.name = name

class Child(Parent):
    def __init__(self, name, grade):
        super().__init__(name)
        self.grade = grade
```

---

## Polymorphism

**Polymorphism** means *"many forms"*: the same method name or interface behaves differently depending
on the object invoking it.

### Compile-time vs Runtime in Python

| Form | In Static Languages (Java/C++) | In Python |
|---|---|---|
| **Method Overloading** | Multiple methods same name, different signatures | **Not supported**. Later `def` overwrites earlier ones. Use default arguments (`*args`, `None`) instead. |
| **Method Overriding** | Child replaces parent's method | Fully supported at runtime. |
| **Duck Typing** | Interface matching | *"If it walks like a duck and quacks like a duck, it's a duck."* |

```python
class Shape:
    def area(self): pass

class Circle(Shape):
    def __init__(self, r): self.r = r
    def area(self): return 3.14159 * self.r ** 2

class Square(Shape):
    def __init__(self, s): self.s = s
    def area(self): return self.s ** 2

for shape in [Circle(5), Square(4)]:
    print(shape.area())     # polymorphic call
```

---

## Rules

1. Define classes with the `class` keyword followed by `PascalCase` naming.
2. `__init__` is an initializer, not a memory allocator; it sets up initial instance state.
3. Every instance method must accept `self` as its first parameter.
4. Python looks for attributes on the instance first, then on the class, then up the MRO chain.
5. `super().__init__()` should be used in child classes to initialize parent state.
6. MRO resolves multiple inheritance from left to right; view it with `ClassName.mro()`.
7. Python does not support compile-time method overloading; subsequent `def func` overwrites previous definitions.
8. To simulate overloading, use default parameters (`param=None`), variable-length arguments (`*args`, `**kwargs`), or `functools.singledispatch`.
9. `isinstance(obj, Class)` checks if an object belongs to a class or any of its subclasses.
10. `issubclass(Sub, Super)` checks class inheritance relationships.

---

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Omitting `self` in method definition | `TypeError: takes 0 positional arguments but 1 was given` | Add `self` as first parameter |
| Calling method without parentheses `obj.greet` | Returns method reference instead of executing | Add `()`: `obj.greet()` |
| Overwriting method with same name in same class | Only the last defined version exists | Use default arguments (`val=None`) |
| Forgetting `super().__init__()` | Parent attributes missing on child instance | Call `super().__init__(...)` |
| Modifying mutable class attribute on one instance | Changes value across all instances if mutated in place | Use instance attributes inside `__init__` |
| Calling `Child.mro` instead of `Child.mro()` | Prints method object repr | Call the method with `()` or use `Child.__mro__` |

---

## Quick reference

```python
class Animal:
    species_count = 0                       # class attribute

    def __init__(self, name):
        self.name = name                    # instance attribute
        Animal.species_count += 1

    def speak(self):                        # instance method
        return f"{self.name} makes a noise."

class Dog(Animal):
    def speak(self):                        # method override
        return f"{self.name} barks."

d = Dog("Buddy")
print(d.speak())                            # Buddy barks.
print(isinstance(d, Animal))                # True
print(Dog.mro())                            # [Dog, Animal, object]
```

**References:** [W3Schools — Python Classes and Objects](https://www.w3schools.com/python/python_classes.asp) ·
[Python Inheritance](https://www.w3schools.com/python/python_inheritance.asp) ·
[Python Polymorphism](https://www.w3schools.com/python/python_polymorphism.asp)
