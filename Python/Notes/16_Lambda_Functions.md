# Python Topic 16: Lambda Functions

## 1. Definition

A **lambda function** is a small anonymous function in Python. It is defined using the `lambda` keyword and can contain any number of arguments, but only one expression.

A lambda function returns the value of its expression automatically. It does not need an explicit `return` statement.

Example:

```python
square = lambda x: x * x

print(square(5))
```

Output:

```text
25
```

Here:
- `lambda` defines the function.
- `x` is the argument.
- `x * x` is the expression.
- The result is returned automatically.

---

## 2. Why Do We Need Lambda Functions?

Sometimes we need a short function for a simple operation, especially when passing a function as an argument to another function.

Lambda functions are useful to:
- Write small functions in a single expression.
- Avoid defining a separate function with `def` for a simple operation.
- Pass functions to tools such as `map()`, `filter()`, and `sorted()`.
- Make short data-processing operations concise.

**Cybersecurity connection:** Lambda functions can be useful when processing data such as log entries, filtering event values, or sorting records using a particular field.

---

## 3. Lambda Function Syntax

**Syntax:**

```python
lambda arguments: expression
```

Important points:
- The `lambda` keyword begins the function.
- Arguments are written before the colon.
- A single expression is written after the colon.
- The expression's result is returned automatically.
- A lambda function can have multiple arguments.

---

## 4. Creating Lambda Functions

### 4.1 Lambda Function with One Argument

```python
double = lambda x: x * 2

print(double(5))
```

Output:

```text
10
```

### 4.2 Lambda Function with Multiple Arguments

```python
add = lambda a, b: a + b

print(add(10, 20))
```

Output:

```text
30
```

### 4.3 Lambda Function without Arguments

```python
message = lambda: "Hello Python"

print(message())
```

Output:

```text
Hello Python
```

### 4.4 Lambda Function with a Conditional Expression

A conditional expression can be used inside a lambda function.

```python
check = lambda x: "Even" if x % 2 == 0 else "Odd"

print(check(8))
print(check(5))
```

Output:

```text
Even
Odd
```

Remember: A lambda function contains one expression. It cannot contain multiple statements like a normal function body.

---

## 5. Lambda Functions with Built-in Functions

Lambda functions are commonly used with other functions that accept a function as an argument.

### 5.1 Lambda with map()

The `map()` function applies a given function to every element of an iterable.

**Syntax:**

```python
map(function, iterable)
```

Example:

```python
numbers = [1, 2, 3, 4]

result = list(map(lambda x: x * 2, numbers))

print(result)
```

Output:

```text
[2, 4, 6, 8]
```

Explanation:
- `lambda x: x * 2` doubles one value.
- `map()` applies the lambda function to every element.
- `list()` converts the map iterator into a list so the results can be displayed.

### 5.2 Lambda with filter()

The `filter()` function selects elements for which a function returns a true value.

**Syntax:**

```python
filter(function, iterable)
```

Example:

```python
numbers = [1, 2, 3, 4, 5, 6]

result = list(filter(lambda x: x % 2 == 0, numbers))

print(result)
```

Output:

```text
[2, 4, 6]
```

Explanation:
- The lambda expression checks whether a number is even.
- `filter()` keeps only the elements for which the condition is true.
- `list()` converts the result into a list.

### 5.3 Lambda with sorted()

The `sorted()` function can use a lambda function through its `key` parameter to decide how elements should be sorted.

Example:

```python
students = [("Ravi", 80), ("Asha", 95), ("Kiran", 75)]

result = sorted(students, key=lambda student: student[1])

print(result)
```

Output:

```text
[('Kiran', 75), ('Ravi', 80), ('Asha', 95)]
```

Explanation:
- Each item is a tuple containing a name and a score.
- `student[1]` accesses the score.
- The `key` parameter tells `sorted()` to sort using the score.

To sort in descending order:

```python
result = sorted(students, key=lambda student: student[1], reverse=True)
```

---

## 6. Lambda Function vs Normal Function

| Lambda Function | Normal Function |
|---|---|
| Defined using `lambda` | Defined using `def` |
| Anonymous function, often assigned to a variable | Has a function name |
| Contains one expression | Can contain multiple statements |
| Returns the expression's value automatically | Can use an explicit `return` statement |
| Best for short operations | Better for larger and reusable logic |

Example using `def`:

```python
def square(x):
    return x * x

print(square(5))
```

Equivalent lambda function:

```python
square = lambda x: x * x

print(square(5))
```

Both produce:

```text
25
```

---

## 7. Limitations of Lambda Functions

1. A lambda function contains only one expression.
2. It is not suitable for complex logic involving multiple statements.
3. Long lambda expressions can become difficult to read.
4. A normal function defined with `def` is generally better when the logic needs explanation, documentation, or reuse.

**Best practice:** Use lambda for short and simple operations. Use `def` when the function becomes complex or needs a clear name and documentation.

---

## 8. Common Mistakes and Best Practices

### Mistake 1: Using an assignment statement inside a lambda

A lambda function cannot contain ordinary assignment statements in its expression body.

### Mistake 2: Forgetting the colon

Incorrect:

```python
lambda x x * 2
```

Correct:

```python
lambda x: x * 2
```

### Mistake 3: Expecting multiple statements

A lambda function supports one expression, not a sequence of statements.

### Mistake 4: Forgetting that map() and filter() return iterators

In Python 3, `map()` and `filter()` return iterator objects. Use `list()` when you need to display or store all results as a list.

### Best Practices

1. Keep lambda expressions short and readable.
2. Use `def` for complex operations.
3. Use `map()` when transforming every element.
4. Use `filter()` when selecting elements based on a condition.
5. Use the `key` parameter with `sorted()` when sorting by a particular value.
6. Avoid deeply nested or complicated lambda expressions.

---

## 9. Important Points

1. Lambda functions are small anonymous functions.
2. They are defined using the `lambda` keyword.
3. They can accept any number of arguments.
4. They contain only one expression.
5. The expression's value is returned automatically.
6. Lambda functions can be used with `map()`, `filter()`, and `sorted()`.
7. `map()` applies a function to every element.
8. `filter()` selects elements based on a condition.
9. `sorted()` can use a lambda function through its `key` parameter.
10. Use normal functions when the logic is complex.

---

## 10. Mental Model

Think of a lambda function as a compact, one-expression function:

- `lambda` = Create a small anonymous function.
- Arguments = Values received by the function.
- Expression = Operation performed.
- Automatic return = Result produced by the expression.
- `map()` = Transform every element.
- `filter()` = Keep elements that pass a condition.
- `sorted(key=...)` = Choose the value used for sorting.

The main purpose of lambda functions is to provide a concise function for simple operations, especially when another function needs a function as an argument.

---

## 11. One-Minute Revision

| Concept | Purpose |
|---|---|
| `lambda` | Defines an anonymous function |
| `lambda x: x * 2` | Doubles a value |
| One expression | Main limitation of lambda |
| Automatic return | Returns the expression's value |
| `map()` | Applies a function to every element |
| `filter()` | Selects elements based on a condition |
| `sorted(key=...)` | Sorts using a chosen value |
| `def` | Defines a normal named function |

---

## 12. Knowledge Check

### Question 1: What does a lambda function return?

**Answer:** The value of its expression is returned automatically.

**Explanation:** A lambda function does not need an explicit `return` statement.

### Question 2: What is the output?

```python
square = lambda x: x * x
print(square(4))
```

**Answer:** `16`

**Explanation:** The function multiplies 4 by itself.

### Question 3: Which keyword is used to define a normal Python function?

**Answer:** `def`

**Explanation:** Normal named functions are defined using `def`, while lambda functions use `lambda`.

### Question 4: What does map() do?

**Answer:** It applies a function to every element of an iterable.

**Explanation:** It produces an iterator containing the results of applying the function.

### Question 5: Which statements about lambda functions are correct?

- They can accept multiple arguments.
- They can contain multiple statements.
- They return the expression's value automatically.
- They can be used with `filter()`.

**Answer:** They can accept multiple arguments, return the expression's value automatically, and be used with `filter()`.

**Explanation:** A lambda function can accept multiple arguments but its body contains only one expression.

---

## 13. Interview Questions

**Q1. What is a lambda function in Python?**

A lambda function is a small anonymous function defined using the `lambda` keyword. It can accept multiple arguments but contains only one expression.

**Q2. What is the syntax of a lambda function?**

`lambda arguments: expression`

**Q3. What is the difference between lambda and def?**

Lambda defines a short anonymous function with one expression, whereas `def` defines a normal named function that can contain multiple statements.

**Q4. What is map() used for?**

`map()` applies a specified function to every element of an iterable and returns an iterator of results.

**Q5. What is filter() used for?**

`filter()` selects elements from an iterable for which a specified function returns a true value.

**Q6. How can lambda be used with sorted()?**

A lambda function can be passed to the `key` parameter to specify which value should be used for sorting.

**Q7. Can a lambda function contain multiple statements?**

No. A lambda function contains only one expression.

**Q8. When should we use a normal function instead of lambda?**

A normal function is preferable when the logic is complex, contains multiple statements, or needs clear documentation and reuse.

---

## 14. Summary Revision

Lambda Functions provide a concise way to define small anonymous functions in Python.

The essential concepts are:

- Understanding anonymous functions.
- Defining lambda functions using the correct syntax.
- Using zero, one, or multiple arguments.
- Using conditional expressions.
- Applying lambda with `map()`.
- Selecting elements with `filter()`.
- Sorting data with `sorted()` and its `key` parameter.
- Understanding the differences between lambda and normal functions.
- Recognising the limitations and best practices of lambda functions.

**Remember:** Lambda is best suited for short, simple, one-expression operations.

**Topic 16 completed: Lambda Functions.**
