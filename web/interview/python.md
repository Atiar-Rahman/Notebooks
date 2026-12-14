# Python 200 Interview Questions and Answers

Topics: Python Programming Language + Object-Oriented Programming (OOP)

এই ২০০টি প্রশ্ন Python Developer, Backend Developer (Django/DRF) এবং Junior Software Engineer interview preparation-এর জন্য সাজানো হয়েছে।

প্রতিটি প্রশ্নের উত্তর সহজ English-এ দেওয়া হলো, যাতে interview-তে সরাসরি বলতে পারো। গুরুত্বপূর্ণ জায়গায় code example-ও থাকবে।

## Section 1: Python Fundamentals (1–30)

1. What is Python?

Python is a high-level, interpreted, general-purpose programming language. It is known for its simple syntax and readability.

2. What are the main features of Python?

- Easy to learn and read.
    
- Interpreted language.
    
- Dynamically typed.
    
- Object-oriented.
    
- Cross-platform.
    
- Large standard library.
    
- Supports multiple programming paradigms.
    

3. Is Python compiled or interpreted?

Python is commonly called an interpreted language. In CPython, source code is first compiled into bytecode, which is then executed by the Python Virtual Machine.

4. What is PEP 8?

PEP 8 is the official Python style guide. It defines coding conventions for readable and consistent Python code.

5. What is a dynamically typed language?

A dynamically typed language does not require variable types to be declared explicitly. Types are determined at runtime.

```
x = 10
x = "Hello"
```

6. What is a variable in Python?

A variable is a name that refers to an object stored in memory.

```
name = "Atiar"
age = 25
```

7. What are the built-in data types in Python?

- Numeric: int, float, complex
    
- Sequence: str, list, tuple, range
    
- Mapping: dict
    
- Set: set, frozenset
    
- Boolean: bool
    
- Binary: bytes, bytearray
    
- None type: NoneType
    

8. What is the difference between mutable and immutable objects?

Mutable objects can be changed after creation, while immutable objects cannot.

- Mutable: list, dict, set.
    
- Immutable: int, float, str, tuple, frozenset.
    

9. What is the difference between a list and a tuple?

|List|Tuple|
|---|---|
|Mutable|Immutable|
|Uses `[]`|Uses `()`|
|Supports modification|Does not support modification|
|Suitable for changing data|Suitable for fixed collections|

10. What is a dictionary in Python?

A dictionary stores data in key-value pairs.

```
user = {
    "name": "Atiar",
    "age": 25
}
```

11. What is a set in Python?

A set is an unordered collection of unique elements.

```
numbers = {1, 2, 3, 3}
print(numbers)  # {1, 2, 3}
```

12. What is the difference between `==` and `is`?

- `==` compares values.
    
- `is` compares object identity.
    

```
a = [1, 2]
b = [1, 2]

print(a == b)  # True
print(a is b)  # False
```

13. What is None in Python?

None represents the absence of a value.

```
result = None
```

14. What is type casting?

Type casting means converting one data type into another.

```
x = "100"
y = int(x)
```

15. What is the difference between implicit and explicit type conversion?

- Implicit: Python automatically converts compatible types.
    
- Explicit: The programmer manually converts types.
    

```
x = 10
y = 2.5
result = x + y  # Implicit

age = int("25")  # Explicit
```

16. What are Python operators?

Operators perform operations on values.

Types include arithmetic, comparison, logical, assignment, bitwise, identity, and membership operators.

17. What is the difference between `and`, `or`, and `not`?

They are logical operators.

```
True and False  # False
True or False   # True
not True        # False
```

18. What is the difference between `break`, `continue`, and `pass`?

- `break`: Terminates the loop.
    
- `continue`: Skips the current iteration.
    
- `pass`: Does nothing; acts as a placeholder.
    

19. What is indentation in Python?

Indentation defines code blocks. Python generally uses four spaces per indentation level.

20. What is the difference between `for` and `while` loops?

- `for`: Iterates over an iterable.
    
- `while`: Executes while a condition remains true.
    

21. What is the range() function?

The range() function generates a sequence of integers.

```
for i in range(1, 5):
    print(i)
```

22. What is slicing in Python?

Slicing extracts a portion of a sequence.

```
numbers = [10, 20, 30, 40, 50]
print(numbers[1:4])
# [20, 30, 40]
```

23. What is negative indexing?

Negative indexing accesses elements from the end of a sequence.

```
items = [10, 20, 30]
print(items[-1])  # 30
```

24. What is string formatting?

String formatting inserts values into strings.

```
name = "Atiar"
print(f"Hello, {name}")
```

25. What is the difference between `append()` and `extend()`?

- `append()` adds one object.
    
- `extend()` adds elements from an iterable.
    

```
a = [1, 2]
a.append([3, 4])
# [1, 2, [3, 4]]

b = [1, 2]
b.extend([3, 4])
# [1, 2, 3, 4]
```

26. What is the difference between `remove()`, `pop()`, and `del`?

- `remove(value)`: Removes the first matching value.
    
- `pop(index)`: Removes and returns an element.
    
- `del`: Deletes an item, slice, or variable reference.
    

27. What is list comprehension?

List comprehension provides a concise way to create lists.

```
squares = [x**2 for x in range(5)]
```

28. What is dictionary comprehension?

It creates dictionaries using a compact syntax.

```
squares = {x: x**2 for x in range(5)}
```

29. What is the difference between local and global variables?

- Local variables are defined inside a function.
    
- Global variables are defined at module level.
    

30. What are `global` and `nonlocal` keywords?

- `global` refers to a module-level variable.
    
- `nonlocal` refers to a variable in an enclosing function scope.
    

## Section 2: Functions and Advanced Python (31–60)

31. What is a function in Python?

A function is a reusable block of code designed to perform a specific task.

```
def add(a, b):
    return a + b
```

32. What is the difference between parameters and arguments?

- Parameters are variables defined in a function declaration.
    
- Arguments are actual values passed when calling the function.
    

33. What is the difference between `return` and `print()`?

- `return` sends a value back to the caller.
    
- `print()` displays information on the screen.
    

34. What are default arguments?

Default arguments have predefined values used when an argument is omitted.

```
def greet(name="Guest"):
    return f"Hello {name}"
```

35. What are keyword arguments?

Arguments passed using parameter names.

```
def user(name, age):
    print(name, age)

user(age=25, name="Atiar")
```

36. What are `*args`?

`*args` allows a function to accept a variable number of positional arguments.

```
def add(*args):
    return sum(args)

print(add(1, 2, 3, 4))
```

37. What are `**kwargs`?

`**kwargs` allows a function to accept a variable number of keyword arguments.

```
def user(**kwargs):
    print(kwargs)

user(name="Atiar", age=25)
```

38. What is a lambda function?

A lambda function is a small anonymous function.

```
square = lambda x: x * x
```

39. What is recursion?

Recursion occurs when a function calls itself.

```
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)
```

40. What is a decorator?

A decorator modifies or extends the behavior of another function without directly changing its source code.

```
def my_decorator(func):
    def wrapper():
        print("Before")
        func()
        print("After")
    return wrapper

@my_decorator
def hello():
    print("Hello")
```

41. What is an iterator?

An iterator is an object that returns elements one at a time using `__next__()`.

42. What is an iterable?

An iterable is an object that can be iterated over, such as a list, tuple, or string.

43. What is a generator?

A generator produces values lazily using the `yield` keyword.

```
def numbers():
    yield 1
    yield 2
    yield 3
```

44. What is the difference between `yield` and `return`?

- `return` terminates a function.
    
- `yield` pauses a generator and preserves its execution state.
    

45. What is the difference between a generator and a list?

A list stores all its elements in memory, whereas a generator produces values on demand.

46. What is map() in Python?

`map()` applies a function to every element of an iterable.

```
numbers = [1, 2, 3]
result = list(map(lambda x: x * 2, numbers))
```

47. What is filter() in Python?

`filter()` selects elements that satisfy a condition.

```
numbers = [1, 2, 3, 4]
result = list(filter(lambda x: x % 2 == 0, numbers))
```

48. What is reduce()?

`reduce()` repeatedly applies a function to combine iterable elements into one result. It is available from `functools`.

49. What is the zip() function?

`zip()` combines corresponding elements from multiple iterables.

```
names = ["A", "B"]
ages = [20, 25]

print(list(zip(names, ages)))
```

50. What is enumerate()?

`enumerate()` returns an index and corresponding value during iteration.

```
for index, value in enumerate(["A", "B"]):
    print(index, value)
```

51. What is the difference between shallow copy and deep copy?

- Shallow copy creates a new outer object but shares nested objects.
    
- Deep copy recursively copies nested objects.
    

```
import copy

a = [[1, 2], [3, 4]]
b = copy.copy(a)
c = copy.deepcopy(a)
```

52. What is the difference between `sort()` and `sorted()`?

- `sort()` modifies the original list.
    
- `sorted()` returns a new sorted list.
    

53. What is exception handling?

Exception handling manages runtime errors using `try`, `except`, `else`, and `finally`.

```
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
finally:
    print("Finished")
```

54. What is the difference between an error and an exception?

An error is a general term for a problem in a program. An exception is a runtime event that can be raised and handled.

55. What is the purpose of `finally`?

The `finally` block executes whether an exception occurs or not, making it useful for cleanup operations.

56. What is the `raise` keyword?

`raise` explicitly raises an exception.

```
age = -5

if age < 0:
    raise ValueError("Age cannot be negative")
```

57. What is a custom exception?

A custom exception is a user-defined exception class.

```
class InvalidAgeError(Exception):
    pass
```

58. What is file handling in Python?

File handling allows programs to read and write files using functions such as `open()`.

59. What is the difference between file modes `r`, `w`, `a`, and `x`?

- `r`: Read.
    
- `w`: Write and truncate an existing file.
    
- `a`: Append.
    
- `x`: Create a new file; fail if it exists.
    

60. What is the `with` statement?

The `with` statement manages resources automatically, such as closing files after use.

```
with open("data.txt", "r") as file:
    content = file.read()
```

## Section 3: Modules, Packages and Memory Management (61–80)

61. What is a module in Python?

A module is a Python file containing functions, classes, and variables that can be reused in other Python files.

62. What is a package in Python?

A package is a collection of related Python modules organized in a directory. It can contain an `__init__.py` file.

63. What is the difference between a module and a package?

- Module: A single Python file.
    
- Package: A directory that organizes multiple modules and subpackages.
    

64. What is the purpose of the `import` statement?

It allows us to use functionality defined in another module or package.

```
import math

print(math.sqrt(25))
```

65. What is the difference between `import module` and `from module import function`?

- `import math`: Access using `math.sqrt()`.
    
- `from math import sqrt`: Access directly using `sqrt()`.
    

66. What is an alias in Python imports?

An alias provides an alternative name for a module or object.

```
import numpy as np
```

67. What is `__name__` in Python?

`__name__` is a special variable containing the module's name. When a file runs directly, its value is `"__main__"`.

68. What is the purpose of `if __name__ == "__main__"`?

It ensures that specific code executes only when the file is run directly, not when imported.

```
if __name__ == "__main__":
    print("Application started")
```

69. What is pip?

Pip is Python's package installer. It installs and manages third-party Python packages.

70. What is a virtual environment?

A virtual environment creates an isolated Python environment for a project, allowing it to have its own dependencies.

71. How do you create a virtual environment?

```
python -m venv venv
```

Activate on Ubuntu:

```
source venv/bin/activate
```

72. What is requirements.txt?

It is a file that lists project dependencies and their versions.

```
pip freeze > requirements.txt
pip install -r requirements.txt
```

73. What is garbage collection in Python?

Garbage collection automatically manages memory by identifying and reclaiming objects that are no longer needed.

74. What is reference counting?

Reference counting tracks how many references point to an object. In CPython, an object's memory can be reclaimed when its reference count reaches zero.

75. What is the Global Interpreter Lock (GIL)?

The GIL in traditional CPython builds allows only one thread at a time to execute Python bytecode within a process. It affects CPU-bound multithreaded programs.

76. What is the difference between multithreading and multiprocessing?

- Multithreading uses multiple threads within one process.
    
- Multiprocessing uses multiple processes.
    
- Multiprocessing can execute CPU-bound Python code in parallel.
    

77. What is the difference between concurrency and parallelism?

- Concurrency: Multiple tasks make progress during overlapping periods.
    
- Parallelism: Multiple tasks execute simultaneously.
    

78. What is asynchronous programming in Python?

Asynchronous programming allows tasks to cooperate without blocking while waiting for operations such as network requests.

```
import asyncio

async def hello():
    print("Hello")

asyncio.run(hello())
```

79. What are `async` and `await`?

- `async` defines a coroutine function.
    
- `await` suspends a coroutine until an awaitable operation completes.
    

80. What is the difference between synchronous and asynchronous programming?

Synchronous execution generally waits for one operation to finish before moving to the next. Asynchronous execution can work on other tasks while waiting for non-blocking operations.

## Section 4: Object-Oriented Programming Fundamentals (81–110)

81. What is Object-Oriented Programming (OOP)?

OOP is a programming paradigm that organizes code using classes and objects. It improves code reusability, modularity, and maintainability.

82. What are the four main pillars of OOP?

83. Encapsulation
    
84. Inheritance
    
85. Polymorphism
    
86. Abstraction
    

87. What is a class in Python?

A class is a blueprint for creating objects.

```
class Student:
    name = "Atiar"
```

84. What is an object in Python?

An object is an instance of a class containing data and behavior.

```
student = Student()
print(student.name)
```

85. What is the difference between a class and an object?

A class defines the structure and behavior. An object is a specific instance created from that class.

86. What is the `__init__()` method?

`__init__()` is an initializer method automatically called after an object is created. It initializes instance attributes.

```
class Student:
    def __init__(self, name):
        self.name = name

student = Student("Atiar")
```

87. What is `self` in Python?

`self` refers to the current instance of a class. It is used to access instance attributes and methods.

88. Is `self` a Python keyword?

No. `self` is a naming convention, not a reserved keyword.

89. What is an instance variable?

An instance variable belongs to a particular object. Each object can have different values.

```
class Student:
    def __init__(self, name):
        self.name = name
```

90. What is a class variable?

A class variable is shared by instances through the class, unless an instance overrides it with an attribute of the same name.

```
class Student:
    university = "GUB"
```

91. What is the difference between instance variables and class variables?

|Instance variable|Class variable|
|---|---|
|Belongs to an instance|Belongs to the class|
|Usually accessed through self|Usually accessed through class name|
|Can differ between objects|Shared by instances by default|

92. What are instance methods?

Instance methods operate on an object and receive `self` as the first parameter.

```
class Student:
    def show(self):
        return "Student"
```

93. What is a class method?

A class method operates on the class and receives `cls` as its first parameter. It is defined using `@classmethod`.

```
class Student:
    university = "GUB"

    @classmethod
    def get_university(cls):
        return cls.university
```

94. What is a static method?

A static method belongs to a class's namespace but does not automatically receive `self` or `cls`.

```
class Calculator:
    @staticmethod
    def add(a, b):
        return a + b
```

95. What is the difference between instance, class, and static methods?

|Method|First automatic argument|Main purpose|
|---|---|---|
|Instance|self|Object data|
|Class|cls|Class-level data|
|Static|None|Related utility logic|

96. What is encapsulation?

Encapsulation means grouping data and related methods inside a class and controlling how that data is accessed or modified.

97. Does Python support private variables?

Python uses naming conventions rather than strict access modifiers.

- `name`: Public.
    
- `_name`: Non-public convention.
    
- `__name`: Name-mangled attribute.
    

98. What is name mangling?

Name mangling changes the name of a double-underscore-prefixed attribute to reduce accidental access or overriding in subclasses.

```
class Student:
    def __init__(self):
        self.__name = "Atiar"

s = Student()
# Internally: _Student__name
```

99. What is inheritance?

Inheritance allows one class to acquire attributes and methods from another class.

```
class Animal:
    def eat(self):
        print("Eating")

class Dog(Animal):
    pass
```

100. What is a parent class?

A parent class is the class whose attributes and methods are inherited by another class.

101. What is a child class?

A child class is a class that inherits from another class.

102. What are the types of inheritance in Python?

103. Single inheritance.
    
104. Multiple inheritance.
    
105. Multilevel inheritance.
    
106. Hierarchical inheritance.
    
107. Hybrid inheritance.
    

108. What is single inheritance?

A child class inherits from one parent class.

```
class A:
    pass

class B(A):
    pass
```

104. What is multiple inheritance?

A child class inherits from more than one parent class.

```
class Father:
    pass

class Mother:
    pass

class Child(Father, Mother):
    pass
```

105. What is multilevel inheritance?

One class inherits from another child class, creating a chain of inheritance.

```
class A:
    pass

class B(A):
    pass

class C(B):
    pass
```

106. What is hierarchical inheritance?

Multiple child classes inherit from the same parent class.

```
class Animal:
    pass

class Dog(Animal):
    pass

class Cat(Animal):
    pass
```

107. What is method overriding?

Method overriding occurs when a child class provides its own implementation of a method inherited from its parent.

```
class Animal:
    def sound(self):
        print("Animal sound")

class Dog(Animal):
    def sound(self):
        print("Bark")
```

108. What is the `super()` function?

`super()` provides access to methods in the method resolution order (MRO), commonly used to call parent-class implementations.

```
class Animal:
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)
        self.breed = breed
```

109. What is method overloading?

Method overloading means defining multiple methods with the same name but different parameter signatures. Python does not support traditional signature-based method overloading directly. Similar behavior can be implemented with default arguments or `*args`.

110. What is polymorphism?

Polymorphism means different objects can provide different implementations of the same interface or method.

```
class Dog:
    def sound(self):
        return "Bark"

class Cat:
    def sound(self):
        return "Meow"

for animal in [Dog(), Cat()]:
    print(animal.sound())
```

## Section 5: Advanced OOP Concepts (111–140)

111. What is abstraction in Python?

Abstraction hides implementation details and exposes only essential functionality. Python supports abstraction through the `abc` module.

112. What is an abstract class?

An abstract class is a class that can define abstract methods and cannot be instantiated while it has unimplemented abstract methods.

```
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass
```

113. What is an abstract method?

An abstract method is a method declared in an abstract class that concrete subclasses are expected to implement.

114. What is the ABC module?

`abc` stands for Abstract Base Classes. It provides tools for defining and enforcing abstract interfaces.

115. What is the difference between abstraction and encapsulation?

- Abstraction hides implementation complexity.
    
- Encapsulation bundles data and methods and controls access to internal state.
    

116. What is the difference between inheritance and polymorphism?

- Inheritance allows a class to reuse or extend another class's functionality.
    
- Polymorphism allows different objects to respond to the same operation in different ways.
    

117. What is method resolution order (MRO)?

MRO defines the order in which Python searches classes for a method or attribute, especially with multiple inheritance.

```
class A:
    pass

class B(A):
    pass

class C(B):
    pass

print(C.mro())
```

118. What is the C3 linearization algorithm?

C3 linearization is the algorithm Python uses to calculate a consistent MRO for classes with multiple inheritance.

119. What is duck typing?

Duck typing means an object's suitability is determined by the methods and behavior it provides rather than its explicit type.

120. What is operator overloading?

Operator overloading allows classes to define how operators behave with their objects using special methods.

```
class Number:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        return self.value + other.value

a = Number(10)
b = Number(20)

print(a + b)  # 30
```

121. What are magic methods in Python?

Magic methods, also called dunder methods, are special methods with double underscores.

Examples:

- `__init__()`
    
- `__str__()`
    
- `__repr__()`
    
- `__len__()`
    
- `__add__()`
    
- `__eq__()`
    

122. What is `__str__()`?

`__str__()` returns a human-readable string representation of an object.

```
class Student:
    def __str__(self):
        return "Student Object"
```

123. What is `__repr__()`?

`__repr__()` returns a developer-oriented representation of an object, ideally one that helps understand or recreate it.

124. What is the difference between `__str__()` and `__repr__()`?

- `__str__`: Intended for readable output.
    
- `__repr__`: Intended for debugging and unambiguous representation.
    

125. What is `__len__()`?

`__len__()` defines the behavior of the built-in `len()` function for custom objects.

```
class Team:
    def __init__(self, members):
        self.members = members

    def __len__(self):
        return len(self.members)
```

126. What is `__call__()`?

`__call__()` makes an object callable like a function.

```
class Greeter:
    def __call__(self, name):
        return f"Hello {name}"

greet = Greeter()
print(greet("Atiar"))
```

127. What is `__del__()`?

`__del__()` is a finalizer method that may be called when an object is about to be finalized. It should not be relied upon for deterministic resource cleanup.

128. What is composition in OOP?

Composition is a design technique where one class contains an instance of another class to build more complex functionality.

```
class Engine:
    def start(self):
        print("Engine started")

class Car:
    def __init__(self):
        self.engine = Engine()

    def start(self):
        self.engine.start()
```

129. What is aggregation in OOP?

Aggregation is a relationship where one object references another independently existing object. The contained object can exist without the container.

130. What is the difference between composition and aggregation?

- Composition represents strong ownership and lifecycle dependency.
    
- Aggregation represents a weaker relationship where objects have independent lifecycles.
    

131. What is association in OOP?

Association is a general relationship between two independent classes or objects that interact with each other.

132. What is the difference between inheritance and composition?

Inheritance represents an "is-a" relationship, while composition represents a "has-a" relationship.

Example:

- Dog is an Animal: Inheritance.
    
- Car has an Engine: Composition.
    

133. What is dependency injection?

Dependency injection is a design technique where an object receives its dependencies from outside instead of creating them internally.

```
class EmailService:
    def send(self, message):
        print(message)

class UserService:
    def __init__(self, email_service):
        self.email_service = email_service
```

134. What is a property in Python?

A property provides controlled attribute access through getter, setter, and deleter methods.

```
class Student:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Invalid age")
        self._age = value
```

135. What is the `@property` decorator?

`@property` allows a method to be accessed like an attribute while retaining control over its behavior.

136. What is a descriptor in Python?

A descriptor is an object that defines one or more of `__get__()`, `__set__()`, and `__delete__()` to control attribute access.

137. What is a metaclass?

A metaclass is a class whose instances are classes. It controls how classes are created and customized.

138. What is the default metaclass in Python?

The default metaclass is `type`.

```
class Student:
    pass

print(type(Student))  # <class 'type'>
```

139. What is the difference between `type()` and `isinstance()`?

- `type(obj)` returns the exact type of an object.
    
- `isinstance(obj, Class)` checks whether an object is an instance of a class or its subclasses.
    

140. What is the difference between `isinstance()` and `issubclass()`?

- `isinstance()` checks an object's type relationship.
    
- `issubclass()` checks whether one class inherits from another.
    

```
class Animal:
    pass

class Dog(Animal):
    pass

print(isinstance(Dog(), Animal))  # True
print(issubclass(Dog, Animal))    # True
```

## Section 6: Advanced Python Concepts (141–165)

141. What is a context manager?

A context manager manages resources and ensures appropriate setup and cleanup operations. It is commonly used with the `with` statement.

142. What are `__enter__()` and `__exit__()`?

These are special methods used to implement context managers.

- `__enter__()`: Performs setup and returns a value.
    
- `__exit__()`: Performs cleanup and can handle exceptions.
    

143. What is a closure?

A closure is a function that remembers variables from its enclosing scope even after the outer function has finished executing.

```
def outer(x):
    def inner(y):
        return x + y
    return inner

add_five = outer(5)
print(add_five(10))  # 15
```

144. What is a nested function?

A nested function is a function defined inside another function.

145. What is a higher-order function?

A higher-order function accepts another function as an argument or returns a function.

146. What is a first-class function?

In Python, functions are first-class objects. They can be assigned to variables, passed as arguments, and returned from other functions.

147. What is LEGB in Python?

LEGB defines Python's variable name lookup order:

1. Local
    
2. Enclosing
    
3. Global
    
4. Built-in
    

5. What is the difference between `del` and `None`?

- `del` removes a reference or binding.
    
- `None` is a value representing the absence of a value.
    

149. What is the difference between `copy.copy()` and assignment?

Assignment creates another reference to the same object. Shallow copying creates a new outer object.

150. What is the difference between bytes and strings?

- `str` represents Unicode text.
    
- `bytes` represents immutable sequences of bytes.
    

151. What is encoding and decoding?

- Encoding converts text into bytes.
    
- Decoding converts bytes into text.
    

```
text = "Python"

encoded = text.encode("utf-8")
decoded = encoded.decode("utf-8")
```

152. What is JSON in Python?

JSON is a text-based data interchange format. Python provides the `json` module to encode and decode JSON.

```
import json

data = {"name": "Atiar"}

json_string = json.dumps(data)
python_data = json.loads(json_string)
```

153. What is serialization?

Serialization converts an object or data structure into a format that can be stored or transmitted.

154. What is deserialization?

Deserialization reconstructs data from a serialized representation.

155. What is the difference between `json.dumps()` and `json.dump()`?

- `json.dumps()`: Returns a JSON string.
    
- `json.dump()`: Writes JSON data to a file-like object.
    

156. What is the difference between `json.loads()` and `json.load()`?

- `json.loads()`: Parses a JSON string.
    
- `json.load()`: Reads and parses JSON from a file-like object.
    

157. What is regular expression in Python?

Regular expressions are patterns used to search, match, and manipulate text. Python provides the `re` module.

158. What is the difference between `re.match()` and `re.search()`?

- `re.match()` checks for a match at the beginning of a string.
    
- `re.search()` searches throughout the string for the first match.
    

159. What is the difference between `re.findall()` and `re.finditer()`?

- `findall()` returns all matches in a list.
    
- `finditer()` returns an iterator of match objects.
    

160. What is type hinting in Python?

Type hinting allows developers to annotate expected types of variables, parameters, and return values.

```
def add(a: int, b: int) -> int:
    return a + b
```

161. Does Python enforce type hints at runtime?

No. Python generally does not enforce type annotations at runtime. Static type checkers can analyze them.

162. What is a dataclass?

A dataclass is a class decorated with `@dataclass` that automatically generates common methods such as `__init__()` and `__repr__()`.

```
from dataclasses import dataclass

@dataclass
class Student:
    name: str
    age: int
```

163. What is the difference between a normal class and a dataclass?

A normal class generally requires manually defining common methods. A dataclass can generate them automatically based on its declared fields.

164. What is a frozen dataclass?

A frozen dataclass prevents normal reassignment of its fields after initialization.

```
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    x: int
    y: int
```

165. What is a namedtuple?

A namedtuple is a tuple subclass that allows accessing elements using named attributes.

```
from collections import namedtuple

Student = namedtuple("Student", ["name", "age"])

s = Student("Atiar", 25)
print(s.name)
```

## Section 7: Python Best Practices, Testing and Performance (166–180)

166. What is Pylint?

Pylint is a static code analysis tool that checks Python code for errors, coding standards, and potential issues.

167. What is Black in Python?

Black is an automatic Python code formatter that formats code consistently.

168. What is pytest?

Pytest is a Python testing framework used to write and execute automated tests.

169. What is unit testing?

Unit testing tests individual functions, methods, or components independently.

170. What is mocking in Python?

Mocking replaces real dependencies with simulated objects during testing.

171. What is the difference between unit testing and integration testing?

- Unit testing checks individual components.
    
- Integration testing checks whether multiple components work together correctly.
    

172. What is logging in Python?

Logging records application events, errors, and debugging information.

```
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Application started")
logging.error("Something went wrong")
```

173. What are the different logging levels?

174. DEBUG
    
175. INFO
    
176. WARNING
    
177. ERROR
    
178. CRITICAL
    

179. What is profiling in Python?

Profiling measures program performance to identify slow functions or operations.

175. What is time complexity?

Time complexity describes how an algorithm's execution time grows as input size increases.

176. What is space complexity?

Space complexity describes how an algorithm's memory usage grows with input size.

177. What is Big O notation?

Big O describes an upper-bound growth rate of an algorithm's time or space requirements.

Common examples:

- O(1): Constant.
    
- O(log n): Logarithmic.
    
- O(n): Linear.
    
- O(n log n): Linearithmic.
    
- O(n²): Quadratic.
    

178. How can you improve Python application performance?

- Choose efficient algorithms.
    
- Use appropriate data structures.
    
- Avoid unnecessary loops.
    
- Use generators for large sequences.
    
- Profile before optimizing.
    
- Use caching where appropriate.
    
- Optimize database queries.
    
- Use concurrency or multiprocessing when suitable.
    

179. What is caching?

Caching stores previously computed results so they can be reused instead of performing the same expensive operation repeatedly.

180. What is LRU cache?

LRU stands for Least Recently Used. It removes the least recently accessed cached item when the cache reaches its configured capacity.

```
from functools import lru_cache

@lru_cache(maxsize=128)
def square(n):
    return n * n
```

## Section 8: Real-World Python and OOP Interview Questions (181–200)

181. What is SOLID in OOP?

SOLID is a collection of five object-oriented design principles.

- S: Single Responsibility Principle.
    
- O: Open/Closed Principle.
    
- L: Liskov Substitution Principle.
    
- I: Interface Segregation Principle.
    
- D: Dependency Inversion Principle.
    

182. What is the Single Responsibility Principle?

A class should have one primary responsibility and one reason to change.

183. What is the Open/Closed Principle?

Software entities should be open for extension but closed for modification.

184. What is the Liskov Substitution Principle?

Objects of a subclass should be usable wherever objects of the parent class are expected without breaking program correctness.

185. What is the Interface Segregation Principle?

A class should not be forced to depend on methods it does not use. Prefer smaller, focused interfaces.

186. What is the Dependency Inversion Principle?

High-level modules should depend on abstractions rather than concrete implementations.

187. What is the difference between a tightly coupled and loosely coupled system?

- Tightly coupled: Components depend heavily on specific implementations.
    
- Loosely coupled: Components interact through well-defined interfaces and have fewer implementation dependencies.
    

188. What is the Factory Design Pattern?

The Factory Pattern creates objects through a dedicated function or class instead of exposing object-creation details to the caller.

```
class EmailNotification:
    def send(self):
        print("Email sent")

class SMSNotification:
    def send(self):
        print("SMS sent")

class NotificationFactory:
    @staticmethod
    def create(channel):
        if channel == "email":
            return EmailNotification()
        if channel == "sms":
            return SMSNotification()
        raise ValueError("Unsupported channel")
```

189. What is the Singleton Design Pattern?

Singleton is a design pattern intended to ensure that a class has only one instance and provides a common access point to it.

190. What is the Strategy Design Pattern?

The Strategy Pattern allows different algorithms to be implemented separately and selected at runtime.

191. What is the Observer Design Pattern?

The Observer Pattern allows multiple objects to receive notifications when another object's state changes.

192. What is the difference between an API and a library?

- API: An interface through which software components communicate.
    
- Library: Reusable code that developers can call to perform specific tasks.
    

193. What is Python's GIL limitation for web applications?

In traditional GIL-enabled CPython builds, threads cannot execute Python bytecode simultaneously within the same process. However, threads remain useful for I/O-bound web applications.

194. How does Python handle memory management?

Python manages memory automatically using mechanisms such as reference counting and garbage collection in CPython.

195. What is a race condition?

A race condition occurs when multiple threads or processes access shared data concurrently and the result depends on their execution timing.

196. What is thread safety?

Thread safety means code can be safely accessed by multiple threads without causing incorrect results or data corruption.

197. What is the difference between `threading` and `asyncio`?

- `threading`: Uses operating-system-managed threads.
    
- `asyncio`: Uses cooperative asynchronous execution, generally within an event loop.
    

198. What is the difference between `list`, `set`, and `dict` in practical applications?

|Data structure|Common use|
|---|---|
|List|Ordered collections|
|Set|Unique elements and membership checks|
|Dict|Key-value lookup|

199. How would you design a reusable Python application?

I would:

1. Separate responsibilities into modules.
    
2. Use classes where they improve organization.
    
3. Follow SOLID principles where appropriate.
    
4. Handle exceptions properly.
    
5. Write unit and integration tests.
    
6. Use configuration management.
    
7. Document important functions and classes.
    
8. Use version control.
    

9. Why should we hire you as a Python Developer?

"I have a strong understanding of Python fundamentals, object-oriented programming, data structures, and problem-solving. I can write reusable and maintainable code, work with APIs and databases, and develop backend applications. I am also continuously improving my programming and software development skills."

## How to prepare for Python interviews

I recommend practicing these topics in this order:

|Priority|Topics|Questions|
|---|---|---|
|1|Python Fundamentals|1–30|
|2|Functions & Advanced Python|31–60|
|3|Modules & Memory|61–80|
|4|OOP Fundamentals|81–110|
|5|Advanced OOP|111–140|
|6|Advanced Python|141–165|
|7|Testing & Performance|166–180|
|8|Real-world & Design Patterns|181–200|

My recommendation: Don't just memorize the answers. Write code for each important concept and explain why it works.

I can also prepare a daily Python interview practice session with questions, coding problems, and answer explanations.

🐍Daily Python interview practiceTap to set up

----
# 50 Most Important Python Coding Interview Questions & Answers

এই ৫০টি coding problem Python Developer, Junior Backend Developer এবং Django Developer interview-এর জন্য গুরুত্বপূর্ণ।

প্রতিটি প্রশ্নের সঙ্গে থাকবে:

- Problem statement
    
- Python solution
    
- Expected output
    
- Short explanation
    

সমস্যাগুলো Easy থেকে Advanced difficulty অনুযায়ী সাজানো হয়েছে।

## Section 1: String Coding Problems (1–10)

### 1. Reverse a string

Question: Write a Python program to reverse a string without using a built-in reverse function.

```
def reverse_string(text):
    return text[::-1]

print(reverse_string("python"))
```

Output:

```
nohtyp
```

Explanation: `[::-1]` returns the string in reverse order.

### 2. Check whether a string is a palindrome

Question: Check whether a string reads the same forward and backward.

```
def is_palindrome(text):
    text = text.lower()
    return text == text[::-1]

print(is_palindrome("madam"))
print(is_palindrome("python"))
```

Output:

```
True
False
```

### 3. Count vowels and consonants

```
def count_vowels_consonants(text):
    vowels = "aeiou"
    vowel_count = 0
    consonant_count = 0

    for char in text.lower():
        if char.isalpha():
            if char in vowels:
                vowel_count += 1
            else:
                consonant_count += 1

    return vowel_count, consonant_count

print(count_vowels_consonants("Python"))
```

Output:

```
(1, 5)
```

### 4. Count the frequency of each character

```
def char_frequency(text):
    frequency = {}

    for char in text:
        frequency[char] = frequency.get(char, 0) + 1

    return frequency

print(char_frequency("banana"))
```

Output:

```
{'b': 1, 'a': 3, 'n': 2}
```

### 5. Find the first non-repeating character

```
def first_non_repeating(text):
    frequency = {}

    for char in text:
        frequency[char] = frequency.get(char, 0) + 1

    for char in text:
        if frequency[char] == 1:
            return char

    return None

print(first_non_repeating("swiss"))
```

Output:

```
w
```

### 6. Remove duplicate characters from a string

```
def remove_duplicates(text):
    result = ""

    for char in text:
        if char not in result:
            result += char

    return result

print(remove_duplicates("programming"))
```

Output:

```
progamin
```

### 7. Check whether two strings are anagrams

Question: Two strings are anagrams if they contain the same characters with the same frequencies.

```
def is_anagram(str1, str2):
    return sorted(str1.lower()) == sorted(str2.lower())

print(is_anagram("listen", "silent"))
```

Output:

```
True
```

### 8. Find the longest word in a sentence

```
def longest_word(sentence):
    words = sentence.split()
    return max(words, key=len)

print(longest_word("Python is a powerful language"))
```

Output:

```
powerful
```

### 9. Count words in a sentence

```
def count_words(sentence):
    return len(sentence.split())

print(count_words("Python is easy to learn"))
```

Output:

```
5
```

### 10. Capitalize the first letter of each word

```
def capitalize_words(sentence):
    return sentence.title()

print(capitalize_words("python programming language"))
```

Output:

```
Python Programming Language
```

## Section 2: List and Array Coding Problems (11–20)

### 11. Find the largest number in a list

```
def find_max(numbers):
    maximum = numbers[0]

    for num in numbers:
        if num > maximum:
            maximum = num

    return maximum

print(find_max([10, 50, 20, 80, 30]))
```

Output:

```
80
```

### 12. Find the second-largest unique number

```
def second_largest(numbers):
    unique_numbers = list(set(numbers))

    if len(unique_numbers) < 2:
        return None

    unique_numbers.sort(reverse=True)

    return unique_numbers[1]

print(second_largest([10, 50, 20, 80, 80]))
```

Output:

```
50
```

### 13. Find the smallest number in a list

```
def find_min(numbers):
    minimum = numbers[0]

    for num in numbers:
        if num < minimum:
            minimum = num

    return minimum

print(find_min([10, 5, 30, 2, 20]))
```

Output:

```
2
```

### 14. Remove duplicate elements from a list

```
def remove_duplicates(numbers):
    result = []

    for num in numbers:
        if num not in result:
            result.append(num)

    return result

print(remove_duplicates([1, 2, 2, 3, 4, 4, 5]))
```

Output:

```
[1, 2, 3, 4, 5]
```

### 15. Find common elements between two lists

```
def common_elements(a, b):
    return list(set(a) & set(b))

print(common_elements([1, 2, 3, 4], [3, 4, 5, 6]))
```

Output:

```
[3, 4]
```

### 16. Find missing number in a sequence

Question: Given numbers from 1 to n with one missing number, find the missing number.

```
def missing_number(numbers, n):
    expected_sum = n * (n + 1) // 2
    actual_sum = sum(numbers)

    return expected_sum - actual_sum

print(missing_number([1, 2, 4, 5, 6], 6))
```

Output:

```
3
```

### 17. Move all zeros to the end

```
def move_zeros(numbers):
    non_zeros = [num for num in numbers if num != 0]
    zeros = [num for num in numbers if num == 0]

    return non_zeros + zeros

print(move_zeros([0, 1, 0, 3, 12]))
```

Output:

```
[1, 3, 12, 0, 0]
```

### 18. Find pairs whose sum equals a target

```
def two_sum(numbers, target):
    seen = set()
    result = []

    for num in numbers:
        complement = target - num

        if complement in seen:
            result.append((complement, num))

        seen.add(num)

    return result

print(two_sum([2, 7, 11, 15], 9))
```

Output:

```
[(2, 7)]
```

### 19. Rotate a list to the right by k positions

```
def rotate_list(numbers, k):
    if not numbers:
        return []

    k = k % len(numbers)

    return numbers[-k:] + numbers[:-k] if k else numbers[:]

print(rotate_list([1, 2, 3, 4, 5], 2))
```

Output:

```
[4, 5, 1, 2, 3]
```

### 20. Find the maximum sum of a contiguous subarray

Question: Use Kadane's algorithm to find the maximum subarray sum.

```
def max_subarray_sum(numbers):
    current_sum = numbers[0]
    max_sum = numbers[0]

    for num in numbers[1:]:
        current_sum = max(num, current_sum + num)
        max_sum = max(max_sum, current_sum)

    return max_sum

print(max_subarray_sum([-2, 1, -3, 4, -1, 2, 1, -5, 4]))
```

Output:

```
6
```

Explanation: The maximum-sum subarray is `[4, -1, 2, 1]`.

## Section 3: Number and Mathematical Coding Problems (21–30)

### 21. Check whether a number is prime

Question: Write a program to check whether a number is prime.

```
def is_prime(n):
    if n < 2:
        return False

    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False

    return True

print(is_prime(17))
print(is_prime(20))
```

Output:

```
True
False
```

Explanation: A prime number has exactly two positive divisors. We only need to check divisors up to the square root of n.

### 22. Print Fibonacci series

```
def fibonacci(n):
    a, b = 0, 1
    result = []

    for _ in range(n):
        result.append(a)
        a, b = b, a + b

    return result

print(fibonacci(8))
```

Output:

```
[0, 1, 1, 2, 3, 5, 8, 13]
```

### 23. Find the factorial of a number

```
def factorial(n):
    if n < 0:
        raise ValueError("Negative numbers are not allowed")

    result = 1

    for i in range(1, n + 1):
        result *= i

    return result

print(factorial(5))
```

Output:

```
120
```

### 24. Check whether a number is an Armstrong number

Question: An Armstrong number equals the sum of its digits, each raised to the power of the number of digits.

```
def is_armstrong(n):
    digits = str(n)
    power = len(digits)

    total = sum(int(digit) ** power for digit in digits)

    return total == n

print(is_armstrong(153))
```

Output:

```
True
```

Explanation: \(1^3 + 5^3 + 3^3 = 153\).

### 25. Reverse an integer

```
def reverse_number(n):
    sign = -1 if n < 0 else 1
    reversed_num = int(str(abs(n))[::-1])

    return sign * reversed_num

print(reverse_number(12345))
```

Output:

```
54321
```

### 26. Find the sum of digits of a number

```
def sum_digits(n):
    return sum(int(digit) for digit in str(abs(n)))

print(sum_digits(12345))
```

Output:

```
15
```

### 27. Find the GCD of two numbers

Question: Find the greatest common divisor using the Euclidean algorithm.

```
def gcd(a, b):
    while b:
        a, b = b, a % b

    return abs(a)

print(gcd(48, 18))
```

Output:

```
6
```

### 28. Find the LCM of two numbers

```
def lcm(a, b):
    if a == 0 or b == 0:
        return 0

    x, y = abs(a), abs(b)

    while y:
        x, y = y, x % y

    return abs(a * b) // x

print(lcm(12, 18))
```

Output:

```
36
```

### 29. Check whether a number is a perfect number

Question: A perfect number equals the sum of its positive divisors excluding itself.

```
def is_perfect(n):
    if n <= 1:
        return False

    total = 1

    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            total += i

            if i != n // i:
                total += n // i

    return total == n

print(is_perfect(28))
```

Output:

```
True
```

Explanation: \(1 + 2 + 4 + 7 + 14 = 28\).

### 30. Convert decimal to binary

```
def decimal_to_binary(n):
    if n == 0:
        return "0"

    result = ""

    while n > 0:
        result = str(n % 2) + result
        n //= 2

    return result

print(decimal_to_binary(10))
```

Output:

```
1010
```

## Section 4: Searching and Sorting Algorithms (31–40)

### 31. Implement linear search

Question: Find an element in a list using linear search.

```
def linear_search(numbers, target):
    for index, value in enumerate(numbers):
        if value == target:
            return index

    return -1

print(linear_search([10, 20, 30, 40], 30))
```

Output:

```
2
```

Time complexity: O(n).

### 32. Implement binary search

Question: Find an element in a sorted list using binary search.

```
def binary_search(numbers, target):
    left = 0
    right = len(numbers) - 1

    while left <= right:
        mid = (left + right) // 2

        if numbers[mid] == target:
            return mid

        elif numbers[mid] < target:
            left = mid + 1

        else:
            right = mid - 1

    return -1

print(binary_search([10, 20, 30, 40, 50], 40))
```

Output:

```
3
```

Time complexity: O(log n).

Important: Binary search requires sorted input.

### 33. Implement bubble sort

```
def bubble_sort(numbers):
    arr = numbers.copy()
    n = len(arr)

    for i in range(n):
        swapped = False

        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True

        if not swapped:
            break

    return arr

print(bubble_sort([5, 2, 8, 1, 3]))
```

Output:

```
[1, 2, 3, 5, 8]
```

Average and worst-case time complexity: O(n²).

### 34. Implement selection sort

```
def selection_sort(numbers):
    arr = numbers.copy()
    n = len(arr)

    for i in range(n):
        min_index = i

        for j in range(i + 1, n):
            if arr[j] < arr[min_index]:
                min_index = j

        arr[i], arr[min_index] = arr[min_index], arr[i]

    return arr

print(selection_sort([64, 25, 12, 22, 11]))
```

Output:

```
[11, 12, 22, 25, 64]
```

Time complexity: O(n²).

### 35. Implement insertion sort

```
def insertion_sort(numbers):
    arr = numbers.copy()

    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1

        arr[j + 1] = key

    return arr

print(insertion_sort([5, 3, 4, 1, 2]))
```

Output:

```
[1, 2, 3, 4, 5]
```

Average and worst-case time complexity: O(n²).

### 36. Merge two sorted lists

```
def merge_sorted(a, b):
    i = j = 0
    result = []

    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            result.append(a[i])
            i += 1
        else:
            result.append(b[j])
            j += 1

    result.extend(a[i:])
    result.extend(b[j:])

    return result

print(merge_sorted([1, 3, 5], [2, 4, 6]))
```

Output:

```
[1, 2, 3, 4, 5, 6]
```

Time complexity: O(n + m).

### 37. Find the intersection of two arrays

```
def intersection(a, b):
    return list(set(a) & set(b))

print(intersection([1, 2, 2, 3], [2, 2, 4]))
```

Output:

```
[2]
```

Explanation: This solution returns unique common elements. If duplicates must be preserved, use `collections.Counter`.

### 38. Find the frequency of elements in a list

```
from collections import Counter

def frequency(numbers):
    return dict(Counter(numbers))

print(frequency([1, 2, 2, 3, 3, 3]))
```

Output:

```
{1: 1, 2: 2, 3: 3}
```

### 39. Find the top K largest elements

```
import heapq

def top_k_largest(numbers, k):
    if k < 0 or k > len(numbers):
        raise ValueError("Invalid k")

    return heapq.nlargest(k, numbers)

print(top_k_largest([10, 50, 20, 80, 30], 3))
```

Output:

```
[80, 50, 30]
```

### 40. Find the maximum occurring element

```
from collections import Counter

def most_frequent(numbers):
    if not numbers:
        return None

    counts = Counter(numbers)

    return max(counts, key=counts.get)

print(most_frequent([1, 2, 2, 3, 3, 3, 4]))
```

Output:

```
3
```

## Section 5: OOP and Advanced Coding Problems (41–50)

### 41. Create a Student class

Question: Create a Student class with name, age, and a display method.

```
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        return f"Name: {self.name}, Age: {self.age}"


student = Student("Atiar", 25)

print(student.display())
```

Output:

```
Name: Atiar, Age: 25
```

### 42. Implement inheritance

```
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def display(self):
        return self.name, self.salary


class Developer(Employee):
    def __init__(self, name, salary, language):
        super().__init__(name, salary)
        self.language = language

    def show_details(self):
        return self.name, self.salary, self.language


dev = Developer("Atiar", 30000, "Python")

print(dev.show_details())
```

Output:

```
('Atiar', 30000, 'Python')
```

### 43. Implement encapsulation

```
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Invalid amount")

        self.__balance += amount

    def get_balance(self):
        return self.__balance


account = BankAccount(1000)

account.deposit(500)

print(account.get_balance())
```

Output:

```
1500
```

Explanation: The balance is stored in a name-mangled attribute and accessed through methods.

### 44. Implement polymorphism

```
class Dog:
    def sound(self):
        return "Bark"


class Cat:
    def sound(self):
        return "Meow"


def animal_sound(animal):
    return animal.sound()


print(animal_sound(Dog()))
print(animal_sound(Cat()))
```

Output:

```
Bark
Meow
```

### 45. Implement abstraction

```
from abc import ABC, abstractmethod

class Payment(ABC):

    @abstractmethod
    def pay(self, amount):
        pass


class CardPayment(Payment):
    def pay(self, amount):
        return f"Paid {amount} using card"


payment = CardPayment()

print(payment.pay(1000))
```

Output:

```
Paid 1000 using card
```

### 46. Create a class using classmethod and staticmethod

```
class Employee:
    company = "ABC Ltd"

    def __init__(self, name):
        self.name = name

    @classmethod
    def change_company(cls, company):
        cls.company = company

    @staticmethod
    def is_valid_salary(salary):
        return salary > 0


Employee.change_company("XYZ Ltd")

employee = Employee("Atiar")

print(employee.company)
print(Employee.is_valid_salary(30000))
```

Output:

```
XYZ Ltd
True
```

### 47. Overload the + operator

Question: Create a class that supports addition using the `+` operator.

```
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Vector(
            self.x + other.x,
            self.y + other.y
        )

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"


v1 = Vector(2, 3)
v2 = Vector(4, 5)

print(v1 + v2)
```

Output:

```
Vector(6, 8)
```

### 48. Create a custom iterator

```
class Count:
    def __init__(self, limit):
        self.limit = limit
        self.current = 1

    def __iter__(self):
        return self

    def __next__(self):
        if self.current > self.limit:
            raise StopIteration

        value = self.current
        self.current += 1

        return value


for number in Count(5):
    print(number)
```

Output:

```
1
2
3
4
5
```

### 49. Implement a decorator to calculate execution time

```
import time

def execution_time(func):
    def wrapper(*args, **kwargs):
        start = time.perf_counter()

        result = func(*args, **kwargs)

        end = time.perf_counter()

        print(f"Execution time: {end - start:.6f} seconds")

        return result

    return wrapper


@execution_time
def calculate():
    return sum(range(100000))


print(calculate())
```

Output: Prints the calculated sum and execution time.

Note: The exact execution time depends on the computer.

### 50. Implement a simple shopping cart using OOP

Question: Create a shopping cart that supports adding products, removing products, and calculating the total price.

```
class ShoppingCart:
    def __init__(self):
        self.items = {}

    def add_product(self, name, price, quantity=1):
        if price < 0 or quantity <= 0:
            raise ValueError("Invalid product details")

        if name in self.items:
            self.items[name]["quantity"] += quantity
        else:
            self.items[name] = {
                "price": price,
                "quantity": quantity
            }

    def remove_product(self, name):
        self.items.pop(name, None)

    def calculate_total(self):
        return sum(
            item["price"] * item["quantity"]
            for item in self.items.values()
        )

    def display_cart(self):
        return self.items


cart = ShoppingCart()

cart.add_product("Laptop", 50000, 1)
cart.add_product("Mouse", 1000, 2)

print(cart.display_cart())
print("Total:", cart.calculate_total())

cart.remove_product("Mouse")

print("Updated Total:", cart.calculate_total())
```

Output:

```
{
    'Laptop': {'price': 50000, 'quantity': 1},
    'Mouse': {'price': 1000, 'quantity': 2}
}
Total: 52000
Updated Total: 50000
```

This problem demonstrates:

- Class and object.
    
- Encapsulation.
    
- Dictionary operations.
    
- Methods.
    
- Business logic.
    
- Input validation.
    

## Important: Coding Interview Complexity Cheat Sheet

|Problem|Time complexity|
|---|---|
|Reverse string|O(n)|
|Palindrome|O(n)|
|Character frequency|O(n)|
|Find maximum|O(n)|
|Remove duplicates (set)|O(n) average|
|Two Sum|O(n) average|
|Binary Search|O(log n)|
|Linear Search|O(n)|
|Bubble Sort|O(n²)|
|Selection Sort|O(n²)|
|Insertion Sort|O(n²)|
|Merge Sorted Lists|O(n + m)|
|Fibonacci (iterative)|O(n)|
|Factorial (iterative)|O(n)|
|GCD|O(log(min(a,b)))|

## How to practice these 50 questions

My recommendation is to follow this sequence:

1. First solve each problem without looking at the solution.
    
2. Explain your approach verbally.
    
3. Write the code without copying.
    
4. Test edge cases (empty list, duplicate values, negative numbers).
    
5. Explain time and space complexity.
    

Next step: Practice 5 Python coding interview problems daily, with hints, test cases, and detailed code reviews.

🐍Send 5 Python coding challenges dailyTap to set up

---
