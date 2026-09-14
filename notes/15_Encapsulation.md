# 15 — Encapsulation and Data Hiding

> Written notes. The runnable version with experiments and outputs is in
> [`notebooks/15_Encapsulation.ipynb`](../notebooks/15_Encapsulation.ipynb).

## Encapsulation vs Data Hiding

- **Encapsulation**: The wrapping of data (variables) and code (methods) together into a single unit (class).
- **Data Hiding**: Restricting direct access to internal state to prevent unauthorized or unintended modifications.

Encapsulation is the *container*; data hiding is the *access restriction* enforced through that container.

---

## Member Access Conventions in Python

Python does not possess genuine language-level access keywords like `private`, `protected`, or `public` in C++ or Java. Instead, Python relies on naming conventions:

| Access Type | Syntax Example | Meaning & Behavior |
|---|---|---|
| **Public** | `self.name` | Accessible anywhere, inside or outside the class. Default behavior. |
| **Protected** | `self._salary` | Single underscore prefix. An advisory warning meaning *"internal use only / subclasses"*. Still accessible externally. |
| **Private** | `self.__balance` | Double underscore prefix. Triggers **name mangling**. Not directly accessible by `obj.__balance`. |

```python
class Employee:
    def __init__(self):
        self.name = "Ram"          # public
        self._department = "IT"    # protected (convention only)
        self.__salary = 50000      # private (mangled)

emp = Employee()
print(emp.name)            # Ram
print(emp._department)     # IT (works, but violates convention)
# print(emp.__salary)      # raises AttributeError
```

---

## Name Mangling

When an identifier starts with two or more leading underscores (and at most one trailing underscore), Python textually alters the attribute name by prepending `_ClassName`:

$$\text{Attribute Name} \longrightarrow \text{\_ClassName\_\_AttributeName}$$

```python
emp = Employee()
print(emp.__dict__)
# {'name': 'Ram', '_department': 'IT', '_Employee__salary': 50000}

# Direct backdoor access via mangled name:
print(emp._Employee__salary)   # 50000
```

> [!NOTE]
> Name mangling is designed primarily to prevent **accidental attribute overriding in subclasses**, not to serve as an unbreakable security guarantee.

---

## Getters, Setters, and `@property`

Direct attribute mutation bypasses validation (e.g., `account.balance = -9999`). Data hiding controls access using methods or properties.

### Traditional Getter and Setter Methods

```python
class Student:
    def __init__(self, age):
        self.__age = age

    def get_age(self):
        return self.__age

    def set_age(self, age):
        if age > 0:
            self.__age = age
        else:
            raise ValueError("Age must be positive.")
```

### The Pythonic Approach: `@property`

Python provides the `@property` decorator to expose getter and setter methods with natural attribute syntax (`obj.age = 25`):

```python
class Student:
    def __init__(self, age):
        self.__age = age

    @property
    def age(self):
        # Getter: runs when reading obj.age
        return self.__age

    @age.setter
    def age(self, value):
        # Setter: runs when writing obj.age = value
        if value > 0:
            self.__age = value
        else:
            raise ValueError("Age must be positive.")

s = Student(20)
print(s.age)         # 20 (calls getter)
s.age = 25           # calls setter
# s.age = -5         # raises ValueError
```

### Read-Only Properties

To create a **read-only** property, define a getter with `@property` but omit the `@property.setter`:

```python
class Employee:
    def __init__(self, emp_id):
        self.__emp_id = emp_id

    @property
    def emp_id(self):
        return self.__emp_id

e = Employee(101)
print(e.emp_id)        # 101
# e.emp_id = 102       # AttributeError: property 'emp_id' of 'Employee' object has no setter
```

---

## Rules

1. Public attributes are accessible anywhere; protected use a single leading underscore `_`; private use double leading underscores `__`.
2. Python uses conventions rather than hard access restrictions: *"We are all consenting adults here."*
3. A single underscore `_var` indicates internal implementation details — callers should treat it as non-public.
4. Double underscores `__var` trigger name mangling to `_ClassName__var`.
5. Mangling prevents collisions with subclasses having variables of the same name.
6. Use `@property` instead of Java-style `get_x()` and `set_x()` methods for Pythonic APIs.
7. Always validate input inside the `@prop.setter` method before changing the internal state.
8. Omitting a setter makes a property read-only.
9. Avoid direct access to `_ClassName__var` from outside the class except in debugging or serialization.
10. Keep public interfaces minimal and stable; hide volatile internal representations.

---

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Accessing `obj.__attr` externally | `AttributeError: 'Obj' object has no attribute '__attr'` | Use property getter or mangled `_Class__attr` |
| Calling property as a method `obj.age()` | `TypeError: 'int' object is not callable` | Access as attribute: `obj.age` |
| Recursive loop inside setter `self.age = val` | `RecursionError: maximum recursion depth exceeded` | Store in internal variable `self.__age = val` |
| Defining setter with a different method name | Fails to link or overwrites property | Name the setter identically: `@age.setter def age(self, val):` |
| Relying on `__private` for true data security | Bypassable via `_Class__private` or `__dict__` | Use proper encryption/hashing for sensitive data |

---

## Quick reference

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.__balance = balance

    @property
    def balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self.__balance += amount

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
        else:
            raise ValueError("Invalid withdrawal amount")

acc = BankAccount("Sujan", 1000)
acc.deposit(500)
print(acc.balance)          # 1500
```

**References:** [Python Docs — Private Variables](https://docs.python.org/3/tutorial/classes.html#private-variables) ·
[Python Docs — property()](https://docs.python.org/3/library/functions.html#property)
