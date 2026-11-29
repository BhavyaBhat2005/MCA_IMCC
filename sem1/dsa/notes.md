# Python Programming  Notes
**FYMCA Semester 1 | Academic Year 2026–27**

# Topic 2.1 – Class, Object, Method Call and Accessing Class Members
## A 
## 1. What is a class in Python?

**Formal Answer:**

A class is a user-defined data type or blueprint used to create objects. It defines the attributes (data members) and methods (member functions) that its objects can have. A class is defined using the `class` keyword in Python.

**In Simple Words:**

A class is like a blueprint or design. It describes what an object will contain and what it can do. For example, a Student class can contain student details such as name, roll number and marks, along with methods to display those details.

**Example:**

```python
class Student:
    name = "Riya"
    roll_no = 101

    def display(self):
        print(self.name, self.roll_no)
```

**Output:** No output is displayed because we have only defined the class. We have not created an object or called the method.

---

## 2. What is an object?

**Formal Answer:**

An object is an instance of a class. It represents a specific entity and contains data and behaviour defined by its class. Objects are created by calling the class name.

**In Simple Words:**

An object is an actual instance created using a class. If Student is a class, then individual students such as Riya and Priya can be represented as separate objects.

**Example:**

```python
class Student:
    name = "Riya"

s1 = Student()

print(s1.name)
```

**Output:**

```text
Riya
```

Here, `s1` is an object of the Student class.

---

## 3. How is a class different from an object?

**Formal Answer:**

A class is a blueprint that defines the structure and behaviour of objects, whereas an object is an instance of that class. A class defines the attributes and methods, while objects use them.

**In Simple Words:**

A class is the design, and an object is the actual thing created using that design.

**Example:**

```python
class Student:
    name = "Riya"

s1 = Student()
s2 = Student()
```

Here:
- `Student` is the class.
- `s1` and `s2` are objects of the Student class.

---

## 4. Why do we create objects from a class?

**Formal Answer:**

Objects are created to access the attributes and methods defined in a class. They allow us to represent multiple independent entities using a common structure and reuse the code defined in the class.

**In Simple Words:**

We create objects so that we can actually use the class. We can create multiple students using one Student class, and each object can store different student information.

**Example:**

```python
class Student:
    def __init__(self, name):
        self.name = name

s1 = Student("Riya")
s2 = Student("Priya")

print(s1.name)
print(s2.name)
```

**Output:**

```text
Riya
Priya
```

---

## 5. How do you create an object in Python?

**Formal Answer:**

An object is created by calling the class name followed by parentheses. This process is also known as object instantiation. If the class has a constructor that accepts parameters, the required arguments must be passed.

**In Simple Words:**

To create an object, we write the class name followed by `()`, and store it in a variable.

**Syntax:**

```python
object_name = ClassName()
```

**Example:**

```python
class Student:
    pass

s1 = Student()
```

Here, `s1` is an object of the Student class.

---

## 6. What is a method?

**Formal Answer:**

A method is a function defined inside a class. It represents the behaviour of an object and is used to perform specific operations on the object's data or other class-related information.

**In Simple Words:**

A method is simply a function written inside a class. It tells an object what action it can perform.

**Example:**

```python
class Student:
    def display(self):
        print("Student Details")

s1 = Student()
s1.display()
```

**Output:**

```text
Student Details
```

Here, `display()` is a method of the Student class.

---

## 7. What is the purpose of the self parameter?

**Formal Answer:**

The `self` parameter is a reference to the current instance of a class. It is used to access instance variables and instance methods within the class. Python automatically passes the calling object as the first argument when an instance method is called through an object.

**In Simple Words:**

`self` refers to the object that is currently using the method. It helps Python identify which object's data should be accessed or modified.

**Example:**

```python
class Student:
    def display(self):
        print("Hello Student")

s1 = Student()
s1.display()
```

**Output:**

```text
Hello Student
```

Here, when `s1.display()` is called, Python automatically passes `s1` as the value of `self`.

**Important:** `self` is not a Python keyword. It is a naming convention, but it is the standard practice to use it.

---

## 8. How do you call a method using an object?

**Formal Answer:**

A method can be called using an object by using the dot (`.`) operator followed by the method name and parentheses. The object is automatically passed as the first argument to an instance method.

**In Simple Words:**

We use the object name, followed by a dot and the method name with parentheses, to execute a method.

**Syntax:**

```python
object_name.method_name()
```

**Example:**

```python
class Student:
    def display(self):
        print("Welcome to Python")

s1 = Student()
s1.display()
```

**Output:**

```text
Welcome to Python
```

Here, `s1.display()` calls the display method using the object `s1`.

---

## 9. What are data members and member functions?

**Formal Answer:**

Data members are variables associated with a class or its objects that store information or represent their state. Member functions are functions defined inside a class that perform operations on the data members or implement the behaviour of the class.

**In Simple Words:**

- Data members store information.
- Member functions perform actions.

For example, in a Student class, name and roll number are data members, whereas display() is a member function.

**Example:**

```python
class Student:
    def __init__(self):
        self.name = "Riya"       # Data member
        self.roll_no = 101       # Data member

    def display(self):           # Member function
        print(self.name)
        print(self.roll_no)

s1 = Student()
s1.display()
```

**Output:**

```text
Riya
101
```

---

## 10. How can class members be accessed outside the class?

**Formal Answer:**

Class members can be accessed outside the class using an object and the dot (`.`) operator. Public attributes and methods can be accessed directly through the object.

**In Simple Words:**

We can access variables and methods outside a class by creating an object and using the dot operator.

**Example:**

```python
class Student:
    def __init__(self):
        self.name = "Riya"

    def display(self):
        print("Student Name:", self.name)

s1 = Student()

# Accessing data member
print(s1.name)

# Calling member function
s1.display()
```

**Output:**

```text
Riya
Student Name: Riya
```

Here:
- `s1.name` accesses the data member.
- `s1.display()` calls the member function.

---

## Quick Revision – Topic 2.1

| Concept | Meaning |
|---|---|
| Class | Blueprint used to create objects |
| Object | Instance of a class |
| Method | Function defined inside a class |
| self | Reference to the current object |
| Data member | Variable associated with a class or object |
| Member function | Function defined inside a class |
| Object instantiation | Process of creating an object |
| Dot operator (`.`) | Used to access members of an object |
| `class` keyword | Used to define a class |

## Combined Example – Class and Object

```python
class Student:

    def __init__(self, name, roll_no):
        self.name = name
        self.roll_no = roll_no

    def display(self):
        print("Student Name:", self.name)
        print("Roll Number:", self.roll_no)


# Creating an object
s1 = Student("Riya", 101)

# Calling the method
s1.display()
```

**Output:**

```text
Student Name: Riya
Roll Number: 101
```

**Concepts demonstrated:**
1. `Student` – Class.
2. `s1` – Object.
3. `__init__()` – Constructor.
4. `self.name` and `self.roll_no` – Instance variables.
5. `display()` – Instance method.
6. `s1.display()` – Method call.
7. `.` – Dot operator used to access members.