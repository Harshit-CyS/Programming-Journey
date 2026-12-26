# Python Topic 15: Exception Handling

## 1. Definition

Exception Handling in Python is the process of detecting and managing runtime errors so that a program can respond to unexpected situations in a controlled way.

An **exception** is an event that occurs during program execution and interrupts the normal flow of instructions.

Example:

```python
number = int("hello")
```

This raises a `ValueError` because the string `"hello"` cannot be converted into an integer.

Exception handling lets us manage such situations instead of allowing the program to terminate unexpectedly.

---

## 2. Why Do We Need Exception Handling?

A program may receive unexpected input, encounter missing files, perform invalid operations, or face other runtime problems.

Without exception handling, an unhandled exception interrupts normal execution.

We use exception handling to:

- Prevent unexpected errors from terminating a program abruptly.
- Display meaningful error messages.
- Handle different error conditions appropriately.
- Keep normal program logic separate from error-handling logic.
- Perform cleanup operations when necessary.

**Cybersecurity connection:** Security scripts often process log files, parse external input, communicate with systems, and read configuration files. Exception handling helps these tools deal safely with missing files, malformed data, and unexpected values.

---

## 3. Understanding Exceptions

### 3.1 Syntax Errors vs Exceptions

A **syntax error** occurs when Python code does not follow the language's grammar.

```python
if 10 > 5
    print("Hello")
```

The colon is missing, so Python reports a `SyntaxError`.

An **exception** occurs while syntactically valid code is running.

```python
number = 10 / 0
```

This raises a `ZeroDivisionError`.

In short:

- Syntax errors prevent code from being parsed correctly.
- Exceptions arise during execution when an operation cannot be completed normally.

### 3.2 Common Built-in Exceptions

| Exception | When it occurs |
|---|---|
| `ValueError` | A value has the correct general type but an invalid value for the operation |
| `TypeError` | An operation or function is used with an inappropriate type |
| `ZeroDivisionError` | A number is divided or modulo-divided by zero |
| `IndexError` | A sequence index is outside its valid range |
| `KeyError` | A dictionary key is not found |
| `NameError` | A name is not defined |
| `FileNotFoundError` | A requested file or directory cannot be found |
| `ModuleNotFoundError` | An imported module cannot be found |
| `AttributeError` | An object does not have the requested attribute |
| `ImportError` | An import operation cannot be completed |

---

## 4. The Main Exception-Handling Keywords

Python provides four important keywords for structured exception handling:

| Keyword | Purpose |
|---|---|
| `try` | Contains code that may raise an exception |
| `except` | Handles a matching exception |
| `else` | Runs when the `try` block completes without an exception |
| `finally` | Runs whether an exception occurs or not, subject to normal control-flow termination |

### 4.1 The `try` and `except` Blocks

**Syntax:**

```python
try:
    # Code that may raise an exception

except ExceptionType:
    # Code that handles the exception
```

Example:

```python
try:
    number = int(input("Enter a number: "))
    print(number)

except ValueError:
    print("Please enter a valid integer.")
```

If the user enters text that cannot be converted into an integer, Python raises `ValueError`. The matching `except` block handles it.

### 4.2 Handling Multiple Exceptions

A single `try` block can have multiple `except` blocks.

```python
try:
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))
    print(a / b)

except ValueError:
    print("Please enter valid integers.")

except ZeroDivisionError:
    print("Cannot divide by zero.")
```

Python checks the exception handlers in order and executes the first matching handler.

### 4.3 Handling Multiple Exception Types in One Block

Multiple exception types can be grouped in a tuple.

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except (ValueError, ZeroDivisionError):
    print("The operation could not be completed.")
```

This is useful when different exceptions need the same handling.

### 4.4 Using `as` to Access Exception Details

The `as` keyword stores the exception object in a variable.

```python
try:
    result = 10 / 0

except ZeroDivisionError as error:
    print("Error:", error)
```

Output:

```text
Error: division by zero
```

The variable `error` contains information about the exception.

### 4.5 The `else` Block

The `else` block executes only when the `try` block completes without raising an exception.

```python
try:
    number = int(input("Enter a number: "))

except ValueError:
    print("Invalid input.")

else:
    print("You entered:", number)
```

Important: The `else` block is optional. It is useful for keeping code that should run only after successful execution separate from the risky code.

### 4.6 The `finally` Block

The `finally` block executes whether an exception occurs or not, including when an exception is not handled, as long as normal control flow reaches it.

```python
try:
    number = 10 / 2
    print(number)

except ZeroDivisionError:
    print("Cannot divide by zero.")

finally:
    print("Execution reached the finally block.")
```

Output:

```text
5.0
Execution reached the finally block.
```

The `finally` block is commonly used for cleanup operations, such as releasing resources.

### 4.7 Complete Structure: try, except, else, finally

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except ValueError:
    print("Invalid input.")

except ZeroDivisionError:
    print("Cannot divide by zero.")

else:
    print("Result:", result)

finally:
    print("Program execution completed.")
```

Remember:

- `try`: attempt the operation.
- `except`: handle a matching exception.
- `else`: run if no exception occurred in `try`.
- `finally`: run during normal control flow whether an exception occurred or not.

---

## 5. Raising Exceptions

### 5.1 The `raise` Keyword

The `raise` keyword deliberately generates an exception.

Syntax:

```python
raise ExceptionType("Error message")
```

Example:

```python
age = -5

if age < 0:
    raise ValueError("Age cannot be negative.")
```

Output:

```text
ValueError: Age cannot be negative.
```

The exception interrupts normal execution unless it is handled by an appropriate exception handler.

### 5.2 Re-raising an Exception

An exception handler can use `raise` without specifying an exception to re-raise the currently handled exception.

```python
try:
    number = 10 / 0

except ZeroDivisionError:
    print("An error occurred.")
    raise
```

This allows code to perform some handling and then pass the exception to a higher level.

---

## 6. Custom Exceptions

Python allows programmers to define their own exception classes for application-specific error conditions.

A custom exception normally inherits from the built-in `Exception` class.

Example:

```python
class InvalidAgeError(Exception):
    pass

age = -5

if age < 0:
    raise InvalidAgeError("Age cannot be negative.")
```

Explanation:

- `InvalidAgeError` is a custom exception class.
- It inherits from `Exception`.
- `pass` means the class has no additional body implementation.
- `raise` creates and raises the custom exception.

Custom exceptions make programs easier to understand when built-in exception types do not clearly describe an application-specific problem.

---

## 7. Exception Hierarchy

Python exceptions are organised into a class hierarchy.

A simplified view:

```text
BaseException
|
+-- SystemExit
+-- KeyboardInterrupt
+-- GeneratorExit
+-- Exception
    |
    +-- ArithmeticError
    |   +-- ZeroDivisionError
    |
    +-- LookupError
    |   +-- IndexError
    |   +-- KeyError
    |
    +-- ValueError
    +-- TypeError
    +-- NameError
    +-- OSError
    |   +-- FileNotFoundError
    |
    +-- ImportError
        +-- ModuleNotFoundError
```

Important points:

- Most application errors inherit from `Exception`.
- `Exception` itself inherits from `BaseException`.
- `KeyboardInterrupt`, `SystemExit`, and `GeneratorExit` inherit directly from `BaseException`, not from `Exception`.
- Catching `Exception` is generally more appropriate than catching `BaseException` for ordinary application error handling.

---

## 8. Common Mistakes and Best Practices

### Mistake 1: Using a bare `except`

```python
try:
    number = int("hello")

except:
    print("Something went wrong.")
```

A bare `except` catches almost every exception, including exceptions that ordinary application code usually should not suppress.

**Better approach:** Catch the specific exception expected.

```python
try:
    number = int("hello")

except ValueError:
    print("Invalid integer.")
```

### Mistake 2: Using an overly broad exception handler

Catching `Exception` can be useful at a deliberate application boundary, but it should not replace specific handling when the expected error is known.

### Mistake 3: Putting too much code inside try

Keep the `try` block focused on the operations that may raise the exceptions being handled. This makes it easier to identify the source of an error.

### Mistake 4: Silently ignoring exceptions

An empty or uninformative exception handler can hide bugs and make troubleshooting difficult. Handle the error meaningfully or allow it to propagate.

### Best Practices

1. Catch specific exceptions whenever possible.
2. Use meaningful error messages.
3. Keep `try` blocks focused.
4. Use `else` for code that should run only after successful execution.
5. Use `finally` for cleanup operations.
6. Use custom exceptions for meaningful application-specific errors.
7. Do not suppress exceptions without a good reason.
8. Avoid catching `BaseException` in ordinary application code.

---

## 9. Important Points

1. An exception is an error event that occurs during program execution.
2. `try` contains code that may raise an exception.
3. `except` handles a matching exception.
4. Multiple `except` blocks can handle different exception types.
5. Multiple exception types can be grouped in a tuple.
6. `as` provides access to the exception object.
7. `else` runs when the `try` block succeeds without an exception.
8. `finally` is used for cleanup and runs during normal control flow whether an exception occurs or not.
9. `raise` deliberately generates an exception.
10. Custom exceptions are created by defining classes, usually inheriting from `Exception`.
11. Most application exceptions inherit from `Exception`.
12. Specific exception handling is preferred over a bare `except`.

---

## 10. Mental Model

Think of exception handling as a controlled response system:

- `try` = Attempt the operation.
- `except` = Respond when a matching error occurs.
- `as` = Capture the error details.
- `else` = Continue with success-only work.
- `finally` = Perform cleanup regardless of success or failure.
- `raise` = Deliberately report an error.
- Custom exception = Define an error specific to your application.

The goal is not to hide errors. The goal is to handle expected problems clearly and allow unexpected problems to be investigated.

---

## 11. One-Minute Revision

| Keyword / Concept | Purpose |
|---|---|
| Exception | Runtime event that interrupts normal execution |
| `try` | Contains potentially failing code |
| `except` | Handles a matching exception |
| `as` | Stores the exception object in a variable |
| `else` | Runs if no exception occurs in `try` |
| `finally` | Runs during normal control flow regardless of exception |
| `raise` | Deliberately raises an exception |
| Custom exception | Programmer-defined exception class |
| `ValueError` | Invalid value |
| `TypeError` | Inappropriate type |
| `ZeroDivisionError` | Division by zero |
| `IndexError` | Invalid sequence index |
| `KeyError` | Missing dictionary key |
| `FileNotFoundError` | File or directory not found |


---

## 13. Knowledge Check

### Question 1: What happens when this code runs?

```python
try:
    print(10 / 0)

except ZeroDivisionError:
    print("Error")

else:
    print("Success")
```

**Answer:** Only `Error` is printed.

**Explanation:** Division by zero raises `ZeroDivisionError`. The matching `except` block runs, and the `else` block is skipped because the `try` block did not complete successfully.

### Question 2: Which keyword deliberately raises an exception?

**Answer:** `raise`

**Explanation:** The `raise` keyword explicitly generates an exception. The `except` keyword handles a matching exception.

### Question 3: When does the `else` block execute?

**Answer:** When the `try` block completes without raising an exception.

**Explanation:** The `else` block is intended for code that should run only after successful execution of the `try` block.

### Question 4: Which statements about `finally` are correct?

- It can be used for cleanup operations.
- It normally runs whether an exception occurs or not.

**Answer:** Both statements are correct.

**Explanation:** The `finally` block is commonly used to release resources or perform cleanup. It does not itself handle exceptions. An `except` block handles matching exceptions.

### Question 5: What exception does `int("hello")` raise?

**Answer:** `ValueError`

**Explanation:** The argument is a string, which is an accepted input type for `int()`, but its contents do not represent a valid integer.

---

## 14. Interview Questions

**Q1. What is exception handling in Python?**

Exception handling is the process of detecting and managing runtime errors so that a program can respond to unexpected situations in a controlled way.

**Q2. What is the difference between a syntax error and an exception?**

A syntax error occurs when code does not follow Python's grammar. An exception occurs during execution when an operation cannot be completed normally.

**Q3. What is the difference between `except` and `finally`?**

`except` handles a matching exception, whereas `finally` is used for code that should run during normal control flow whether an exception occurs or not.

**Q4. What is the purpose of the `else` block?**

The `else` block executes only when the `try` block completes without raising an exception.

**Q5. What is the purpose of the `raise` keyword?**

The `raise` keyword deliberately generates an exception.

**Q6. What is a custom exception?**

A custom exception is a programmer-defined exception class, usually created by inheriting from Python's built-in `Exception` class.

**Q7. Why should we avoid a bare `except`?**

A bare `except` can catch exceptions that ordinary application code should not suppress. Catching specific exception types makes programs easier to debug and maintain.

**Q8. What is the difference between `ValueError` and `TypeError`?**

`ValueError` occurs when an operation receives an acceptable type but an inappropriate value. `TypeError` occurs when an operation is used with an inappropriate type.

---

## 15. Summary Revision

Exception Handling allows Python programs to respond to runtime errors in a controlled and understandable way.

The essential concepts are:

- Understanding exceptions and common built-in exception types.
- Using `try` and `except` to handle errors.
- Handling multiple exception types.
- Accessing exception details with `as`.
- Using `else` for successful execution.
- Using `finally` for cleanup.
- Raising exceptions with `raise`.
- Defining custom exception classes.
- Understanding Python's exception hierarchy.
- Following good exception-handling practices.

**Remember:** Exception handling should make errors manageable, not hide them.

**Topic 15 completed: Exception Handling.**
