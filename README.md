#  OOP + SOLID Quick Notes

This is a small collection of concepts I like to keep handy while studying Object-Oriented Programming and design principles.

---

##  Objects & Classes (Basic Idea First)

### Class
A class works like a template — it defines what data an object will hold and what actions it can perform.

### Object
An object is simply a real “instance” created from that class.

```python
class Student:
    def __init__(self, name, roll):
        self.name = name
        self.roll = roll

    def info(self):
        print(self.name, self.roll)

s = Student("Jahnavi", 101)
s.info()
```

---

##  Constructors (Initialization Method)
Whenever an object is made, Python automatically runs __init__.

```python
class Demo:
    def __init__(self):
        print("Object created")

obj = Demo()
```

---

##  Encapsulation (Data Protection)
Encapsulation means keeping sensitive variables hidden by marking them private and exposing them through methods.

```python
class Bank:
    def __init__(self, bal):
        self.__bal = bal

    def add(self, amt):
        self.__bal += amt

    def balance(self):
        return self.__bal
```

---

##  Abstraction
Abstraction hides unnecessary implementation details.

```python
from abc import ABC, abstractmethod

class Car(ABC):
    @abstractmethod
    def start(self):
        pass

class Tesla(Car):
    def start(self):
        print("Starting…")

Tesla().start()
```

---

##  Inheritance
Five types: Single, Multiple, Multilevel, Hierarchical, Hybrid.

Example (Single):

```python
class A:
    def show(self):
        print("A")

class B(A):
    def display(self):
        print("B")

B().show()
B().display()
```

Example (Multiple):

```python
class X:
    def x(self): print("X")

class Y:
    def y(self): print("Y")

class Z(X, Y):
    pass
```

---

##  Polymorphism
Same method name, different behaviors.

```python
class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

def noise(animal):
    animal.sound()

noise(Dog())
noise(Cat())
```

---

##  Method Overriding & Overloading

Overriding:
```python
class A:
    def show(self):
        print("A")

class B(A):
    def show(self):
        print("B")

B().show()
```

Overloading (simulated):
```python
class Math:
    def add(self, a, b, c=0):
        return a + b + c
```

---

##  super()
Used to call parent methods.

```python
class A:
    def __init__(self):
        print("A init")

class B(A):
    def __init__(self):
        super().__init__()
        print("B init")

B()
```

---

#  SOLID Principles

SOLID helps write clean, scalable code.

---

## S – Single Responsibility
One class = one job.

```python
class StudentDB:
    def save(self): pass

class StudentReport:
    def print(self): pass
```

## O – Open/Closed
Extend behavior, don’t modify old code.

```python
class Discount:
    def calc(self, amt):
        return amt * 0.10

class PremiumDiscount(Discount):
    def calc(self, amt):
        return amt * 0.20
```

## L – Liskov Substitution
Child classes should safely replace parents.

## I – Interface Segregation
Don't force unnecessary methods.

```python
class Coder:
    def code(self): pass

class Chef:
    def cook(self): pass
```

## D – Dependency Inversion
Depend on abstractions.

```python
class DB:
    def connect(self): pass

class MySQL(DB):
    def connect(self): pass

class App:
    def __init__(self, db: DB):
        self.db = db
```

---

## Summary Table

Principle | Meaning
--------- | -------
S | One class → one duty
O | Extend without modifying old code
L | Subclasses must behave like parents
I | No unnecessary methods
D | Rely on interfaces


## References

- https://www.geeksforgeeks.org/python/python-oops-concepts/
- https://www.w3schools.com/python/python_oop.asp
- https://www.geeksforgeeks.org/system-design/solid-principle-in-programming-understand-with-real-life-examples/
