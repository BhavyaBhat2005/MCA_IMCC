# Python Programming – Viva Notes
**FYMCA Semester 1 | Academic Year 2026–27**

# Topic 2.2 – Setter and Getter Methods

## 11. What is the purpose of a getter method?

**Formal Answer:**

A getter method is a method used to retrieve or read the value of an object's data member. It provides controlled access to the private or protected attributes of a class without directly accessing them.

**In Simple Words:**

A getter method is used to get or read the value of a variable inside a class. Instead of accessing the variable directly, we call a method to retrieve its value.

**Example:**

```python
class Student:
    def __init__(self):
        self.__name = "Riya"

    def get_name(self):
        return self.__name

s1 = Student()

print(s1.get_name())
```

**Output:**

```text
Riya
```

Here:
- `__name` is a private attribute.
- `get_name()` is the getter method.
- `return` sends the value back to the calling statement.

---

## 12. What is the purpose of a setter method?

**Formal Answer:**

A setter method is a method used to modify or update the value of an object's data member. It provides controlled access to the attributes of a class and can include validation conditions before changing the value.

**In Simple Words:**

A setter method is used to set or change the value of a variable inside a class. It allows us to update the data through a method instead of changing it directly.

**Example:**

```python
class Student:
    def __init__(self):
        self.__name = "Riya"

    def set_name(self, name):
        self.__name = name

    def get_name(self):
        return self.__name

s1 = Student()

s1.set_name("Priya")
print(s1.get_name())
```

**Output:**

```text
Priya
```

Here:
- `set_name()` is the setter method.
- It updates the value of `__name`.
- `get_name()` retrieves the updated value.

---

## 13. Why should data members not always be accessed directly?

**Formal Answer:**

Direct access to data members may allow unwanted or invalid modifications. Using getter and setter methods provides controlled access, supports data validation, maintains data integrity and helps implement encapsulation.

**In Simple Words:**

If we directly change a variable, we might accidentally enter an incorrect value. Getter and setter methods allow us to control how data is accessed and modified.

**Example:**

```python
class Student:
    def __init__(self):
        self.__marks = 80

    def set_marks(self, marks):
        if marks >= 0 and marks <= 100:
            self.__marks = marks
        else:
            print("Invalid Marks")

    def get_marks(self):
        return self.__marks

s1 = Student()

s1.set_marks(95)
print(s1.get_marks())
```

**Output:**

```text
95
```

Here, the setter ensures that marks remain within the valid range of 0 to 100.

---

## 14. How does a setter method help in data validation?

**Formal Answer:**

A setter method helps in data validation by checking whether the new value satisfies predefined conditions before assigning it to an object's data member. If the value is invalid, the setter can reject it or display an appropriate error message.

**In Simple Words:**

A setter checks whether the entered value is correct before storing it. If the value is invalid, it does not allow the variable to be updated.

**Example:**

```python
class Student:
    def __init__(self):
        self.__marks = 0

    def set_marks(self, marks):
        if marks >= 0 and marks <= 100:
            self.__marks = marks
            print("Marks Updated")
        else:
            print("Invalid Marks")

    def get_marks(self):
        return self.__marks

s1 = Student()

s1.set_marks(85)
s1.set_marks(150)

print(s1.get_marks())
```

**Output:**

```text
Marks Updated
Invalid Marks
85
```

Here, 150 is rejected because marks cannot be greater than 100. The previous valid value, 85, remains unchanged.

---

## 15. What is encapsulation?

**Formal Answer:**

Encapsulation is one of the fundamental principles of Object-Oriented Programming (OOP). It refers to the process of combining data members and methods into a single unit called a class and controlling access to the data.

**In Simple Words:**

Encapsulation means keeping data and the methods that work on that data together inside a class. It also helps control how the data can be accessed or modified.

**Example:**

```python
class BankAccount:
    def __init__(self):
        self.__balance = 5000

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance = self.__balance + amount

b1 = BankAccount()

b1.deposit(1000)
print(b1.get_balance())
```

**Output:**

```text
6000
```

Here:
- `__balance` stores the account balance.
- `deposit()` modifies the balance.
- `get_balance()` retrieves the balance.

The data and methods are combined inside the BankAccount class.

---

## 16. How are getter and setter methods related to encapsulation?

**Formal Answer:**

Getter and setter methods support encapsulation by providing controlled access to the data members of a class. Getters allow data to be retrieved, while setters allow data to be modified with appropriate validation conditions. This prevents uncontrolled access to the object's internal data.

**In Simple Words:**

Encapsulation protects and controls the data inside a class. Getters help us read the data, and setters help us change the data safely.

**Example:**

```python
class Student:
    def __init__(self):
        self.__age = 20

    def get_age(self):
        return self.__age

    def set_age(self, age):
        if age > 0:
            self.__age = age
        else:
            print("Invalid Age")

s1 = Student()

s1.set_age(22)
print(s1.get_age())
```

**Output:**

```text
22
```

Here, getter and setter methods provide controlled access to the private attribute `__age`.

---

## 17. Can a getter method modify an object's data? Explain.

**Formal Answer:**

Normally, a getter method is designed only to retrieve and return the value of an object's data member without modifying it. However, Python does not technically prevent a getter method from modifying data. It is a programming convention that getters should be used for reading values.

**In Simple Words:**

A getter is normally used only to read data, not change it. Although Python allows us to write a getter that changes data, it is not considered good programming practice.

**Example:**

```python
class Student:
    def __init__(self):
        self.__name = "Riya"

    def get_name(self):
        return self.__name

s1 = Student()

print(s1.get_name())
```

**Output:**

```text
Riya
```

Here, the getter only returns the name. It does not modify the original value.

---

## 18. Give a real-life example where setters are useful.

**Formal Answer:**

Setters are useful in applications where data must be validated before it is updated. For example, in a banking application, a setter can validate an account balance or transaction amount before allowing changes to the account information.

**In Simple Words:**

Consider a bank account. A person should not be allowed to deposit a negative amount. A setter can check whether the entered amount is valid before updating the account balance.

**Example:**

```python
class BankAccount:
    def __init__(self):
        self.__balance = 5000

    def set_balance(self, amount):
        if amount >= 0:
            self.__balance = amount
        else:
            print("Invalid Balance")

    def get_balance(self):
        return self.__balance

b1 = BankAccount()

b1.set_balance(8000)
print(b1.get_balance())

b1.set_balance(-500)
print(b1.get_balance())
```

**Output:**

```text
8000
Invalid Balance
8000
```

Here, the setter rejects a negative balance and preserves the previous valid balance.

---

## 19. What happens if invalid data is passed to a setter?

**Formal Answer:**

When invalid data is passed to a setter, the validation conditions defined inside the method are checked. If the value does not satisfy the conditions, the setter can reject the value, display an error message or raise an exception. The original value remains unchanged if the setter does not assign the invalid value.

**In Simple Words:**

If we enter an incorrect value, the setter checks it and rejects it instead of storing it. The old value remains unchanged if the setter is written to handle invalid data this way.

**Example:**

```python
class Student:
    def __init__(self):
        self.__marks = 80

    def set_marks(self, marks):
        if marks >= 0 and marks <= 100:
            self.__marks = marks
        else:
            print("Invalid Marks")

    def get_marks(self):
        return self.__marks

s1 = Student()

s1.set_marks(120)
print(s1.get_marks())
```

**Output:**

```text
Invalid Marks
80
```

Here, 120 is rejected because the valid marks range is 0 to 100. The original marks remain 80.

---

## 20. What is the difference between direct access and using getters/setters?

**Formal Answer:**

Direct access means reading or modifying an object's data members directly using the object and dot operator. Getter and setter access means using methods to retrieve or modify data. Getters and setters provide better control, validation and support for encapsulation.

**In Simple Words:**

In direct access, we change or read the variable ourselves. Using getters and setters, we access or modify the variable through methods, which gives us more control over the data.

**Example – Direct Access:**

```python
class Student:
    def __init__(self):
        self.marks = 80

s1 = Student()

s1.marks = 95
print(s1.marks)
```

**Output:**

```text
95
```

Here, the marks are accessed and modified directly using the dot operator.

**Example – Using Getter and Setter:**

```python
class Student:
    def __init__(self):
        self.__marks = 80

    def set_marks(self, marks):
        if marks >= 0 and marks <= 100:
            self.__marks = marks
        else:
            print("Invalid Marks")

    def get_marks(self):
        return self.__marks

s1 = Student()

s1.set_marks(95)
print(s1.get_marks())
```

**Output:**

```text
95
```

Here, the marks are modified using a setter and retrieved using a getter.

### Difference Table

| Direct Access | Getter and Setter |
|---|---|
| Data is accessed directly using the dot operator. | Data is accessed through methods. |
| Provides less control over modifications. | Provides controlled access to data. |
| Validation is not automatically performed. | Validation conditions can be added. |
| Does not necessarily support encapsulation. | Supports encapsulation. |
| Example: `s1.marks` | Example: `s1.get_marks()` |

---

## Quick Revision – Topic 2.2

| Concept | Meaning |
|---|---|
| Getter | Retrieves or reads data |
| Setter | Modifies or updates data |
| Encapsulation | Combining data and methods into a class and controlling access |
| Data validation | Checking whether data is valid before storing it |
| Private attribute | An attribute prefixed with double underscores (`__`) |
| `return` | Sends a value back to the calling statement |
| `self` | Refers to the current object |

## Combined Example – Getter, Setter and Encapsulation

```python
class Student:

    def __init__(self, name, marks):
        self.__name = name
        self.__marks = marks

    # Getter method
    def get_name(self):
        return self.__name

    def get_marks(self):
        return self.__marks

    # Setter method
    def set_marks(self, marks):
        if marks >= 0 and marks <= 100:
            self.__marks = marks
            print("Marks Updated")
        else:
            print("Invalid Marks")

# Creating object
s1 = Student("Riya", 80)

# Accessing values using getters
print("Name:", s1.get_name())
print("Marks:", s1.get_marks())

# Updating marks using setter
s1.set_marks(95)

# Displaying updated marks
print("Updated Marks:", s1.get_marks())
```

**Output:**

```text
Name: Riya
Marks: 80
Marks Updated
Updated Marks: 95
```

**Concepts demonstrated:**

1. `Student` – Class.
2. `s1` – Object.
3. `__name` and `__marks` – Private attributes.
4. `get_name()` and `get_marks()` – Getter methods.
5. `set_marks()` – Setter method.
6. `if` condition – Data validation.
7. Encapsulation – Data and methods combined inside a class.

**Important Python Note:**

- A double underscore prefix, such as `__marks`, triggers name mangling in Python. It does not provide absolute privacy.
- Python also supports the `@property` decorator for implementing getter and setter behaviour using attribute-like syntax.
- Getter and setter methods are useful when controlled access or validation is required; they are not compulsory for every class.