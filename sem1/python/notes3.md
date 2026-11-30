# Python Programming – Viva Notes
**FYMCA Semester 1 | Academic Year 2026–27**

# Topic 2.3 – Constructor and Destructor

## 21. What is a constructor?

**Formal Answer:**

A constructor is a special method of a class that is automatically executed when an object is created. It is mainly used to initialize the data members of an object by assigning their initial values.

**In Simple Words:**

A constructor is a special method that runs automatically when we create an object. It helps us give initial values to the variables of that object.

**Example:**

```python
class Student:
    def __init__(self):
        self.name = "Riya"
        self.roll_no = 101

s1 = Student()

print(s1.name)
print(s1.roll_no)
```

**Output:**

```text
Riya
101
```

Here:
- `__init__()` is the constructor.
- `s1` is the object.
- The constructor automatically initializes the name and roll number when `s1` is created.

---

## 22. Which method acts as a constructor in Python?

**Formal Answer:**

The `__init__()` method acts as the initializer in Python. It is automatically called when an object is created and is used to initialize the object's attributes.

**In Simple Words:**

In Python, `__init__()` is the method used to initialize an object. It runs automatically when we create an object.

**Example:**

```python
class Student:
    def __init__(self):
        print("Constructor Called")

s1 = Student()
```

**Output:**

```text
Constructor Called
```

Here, `__init__()` executes automatically when the object `s1` is created.

**Important Note:** Technically, `__new__()` creates and returns the object, whereas `__init__()` initializes the already-created object. In basic Python programming, `__init__()` is commonly referred to as the constructor.

---

## 23. When is `__init__()` executed?

**Formal Answer:**

The `__init__()` method is executed automatically after an object has been created. It initializes the attributes of the newly created object. It does not need to be called explicitly by the programmer.

**In Simple Words:**

`__init__()` runs automatically whenever we create an object of a class. We do not need to call it separately.

**Example:**

```python
class Student:
    def __init__(self):
        print("Object Initialized")

s1 = Student()
s2 = Student()
```

**Output:**

```text
Object Initialized
Object Initialized
```

Here, the constructor executes separately for both objects.

---

## 24. Can a constructor accept parameters?

**Formal Answer:**

Yes, a constructor can accept parameters. The `__init__()` method can receive arguments to initialize an object's attributes with different values. The `self` parameter refers to the current object, while additional parameters receive the values passed during object creation.

**In Simple Words:**

Yes, a constructor can accept values. We can pass different information while creating objects, and the constructor stores those values in the object's variables.

**Example:**

```python
class Student:
    def __init__(self, name, roll_no):
        self.name = name
        self.roll_no = roll_no

s1 = Student("Riya", 101)
s2 = Student("Priya", 102)

print(s1.name, s1.roll_no)
print(s2.name, s2.roll_no)
```

**Output:**

```text
Riya 101
Priya 102
```

Here:
- `name` and `roll_no` are constructor parameters.
- `"Riya"` and `101` are passed to the first object.
- `"Priya"` and `102` are passed to the second object.
- Each object stores its own values.

---

## 25. What is the role of a constructor in object initialization?

**Formal Answer:**

The primary role of a constructor is to initialize an object's attributes when it is created. It assigns initial values to data members and prepares the object for use. It can also perform initial setup operations required by the object.

**In Simple Words:**

A constructor gives an object its initial values. Without initialization, we may have to assign values separately after creating every object. A constructor makes this process easier and organized.

**Example:**

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

e1 = Employee("Riya", 30000)

print(e1.name)
print(e1.salary)
```

**Output:**

```text
Riya
30000
```

Here, the constructor initializes the employee's name and salary as soon as the object is created.

---

## 26. What is a destructor?

**Formal Answer:**

A destructor is a special method that is called when an object is being finalized or destroyed. It is generally used to perform cleanup operations, such as releasing resources associated with the object.

**In Simple Words:**

A destructor is a special method used when an object is being destroyed. It can perform cleanup activities, such as closing files or releasing resources.

**Example:**

```python
class Student:
    def __del__(self):
        print("Destructor Called")

s1 = Student()

del s1
```

**Output:**

```text
Destructor Called
```

Here:
- `__del__()` is the destructor method.
- `del s1` removes the reference named `s1`.
- Since there are no other references to the object, it can be finalized and the destructor is called.

---

## 27. Which method acts as a destructor in Python?

**Formal Answer:**

The `__del__()` method acts as a destructor in Python. It is a special method that may be called when an object is about to be finalized. It can be used to perform cleanup operations.

**In Simple Words:**

In Python, `__del__()` is the special method used as a destructor. It is associated with the cleanup of an object when the object is being destroyed.

**Example:**

```python
class Demo:
    def __del__(self):
        print("Object Destroyed")

d = Demo()

del d
```

**Output:**

```text
Object Destroyed
```

Here, `__del__()` is called when the object is finalized.

---

## 28. When is `__del__()` called?

**Formal Answer:**

The `__del__()` method may be called when an object is about to be finalized, generally when it becomes unreachable and is garbage-collected. However, its exact execution time is not guaranteed and may depend on the Python implementation and program execution.

**In Simple Words:**

`__del__()` is generally called when an object is no longer being used and Python is cleaning it up. However, we cannot always predict exactly when it will execute.

**Example:**

```python
class Demo:
    def __del__(self):
        print("Object Finalized")

d = Demo()

del d
```

**Output (typically):**

```text
Object Finalized
```

Here, `del d` removes the reference to the object. Since no other reference exists, the object can be finalized.

**Important Note:**

`del d` deletes the reference named `d`; it does not directly guarantee that the object is immediately destroyed. If another reference to the same object exists, the object continues to exist.

---

## 29. What is the difference between a constructor and a destructor?

**Formal Answer:**

A constructor is a special method used to initialize an object when it is created, whereas a destructor is a special method associated with finalizing an object when it is being destroyed. In Python, `__init__()` is used for initialization and `__del__()` is used for finalization.

**In Simple Words:**

A constructor works when an object is created, while a destructor is associated with the cleanup of an object when it is being destroyed.

**Difference Table:**

| Constructor | Destructor |
|---|---|
| Used to initialize an object. | Used for cleanup when an object is finalized. |
| Uses `__init__()`. | Uses `__del__()`. |
| Executed during object initialization. | Executed during object finalization. |
| Assigns initial values to attributes. | Can release resources and perform cleanup. |
| Usually called automatically when an object is created. | Called by Python during finalization, but exact timing is not guaranteed. |
| Can accept parameters. | Does not normally accept additional arguments apart from `self`. |

**Example:**

```python
class Demo:

    def __init__(self):
        print("Constructor Called")

    def __del__(self):
        print("Destructor Called")

d = Demo()

del d
```

**Output (typically):**

```text
Constructor Called
Destructor Called
```

Here, the constructor runs during object initialization, and the destructor runs when the object is finalized.

---

## 30. Give one practical use case of a destructor.

**Formal Answer:**

A destructor can be used in applications where an object manages external resources. For example, a file-handling object may use a destructor to attempt to close an opened file when the object is finalized. However, explicit resource management using a `with` statement is generally preferred in Python.

**In Simple Words:**

Suppose a program opens a file. After working with the file, it should be closed. A destructor can be used to perform cleanup when the object is destroyed.

**Example:**

```python
class FileDemo:
    def __init__(self):
        self.file = open("sample.txt", "w")
        print("File Opened")

    def __del__(self):
        if not self.file.closed:
            self.file.close()
        print("File Closed")

f1 = FileDemo()

del f1
```

**Output (typically):**

```text
File Opened
File Closed
```

Here:
- `__init__()` opens the file.
- `__del__()` checks whether the file is already closed.
- If it is still open, it closes the file.

**Note:** This is an illustrative use of a destructor. In actual Python programs, using `with open(...)` is safer because it closes the file automatically when the block ends, even if an exception occurs.

---

# Quick Revision – Topic 2.3

| Concept | Meaning |
|---|---|
| Constructor | Initializes an object |
| `__init__()` | Initializer method |
| `__new__()` | Creates and returns an object |
| Object initialization | Assigning initial values to an object |
| Parameterized constructor | Constructor that accepts additional arguments |
| Destructor | Method associated with object finalization |
| `__del__()` | Finalization method |
| `del` | Deletes a reference or name |
| Garbage collection | Process of reclaiming memory occupied by unreachable objects |

## Combined Example – Constructor and Destructor

```python
class Student:

    # Constructor
    def __init__(self, name, roll_no):
        self.name = name
        self.roll_no = roll_no
        print("Constructor Called")

    # Instance method
    def display(self):
        print("Name:", self.name)
        print("Roll Number:", self.roll_no)

    # Destructor
    def __del__(self):
        print("Destructor Called")


# Creating object
s1 = Student("Riya", 101)

# Calling method
s1.display()

# Deleting reference
del s1
```

**Output (typically):**

```text
Constructor Called
Name: Riya
Roll Number: 101
Destructor Called
```

**Concepts demonstrated:**

1. `Student` – Class.
2. `s1` – Object.
3. `__init__()` – Constructor/initializer.
4. `name` and `roll_no` – Constructor parameters.
5. `self.name` and `self.roll_no` – Instance variables.
6. `display()` – Instance method.
7. `__del__()` – Destructor/finalization method.
8. `del s1` – Deletes the reference named `s1`.