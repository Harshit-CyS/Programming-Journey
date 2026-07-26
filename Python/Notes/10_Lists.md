# Lists

---

## What is a List?

A list is a built-in Python data structure used to store multiple values in a single variable.

Lists are:

- Ordered
- Mutable (Can be modified)
- Allow duplicate values
- Can store different data types

Example

```python
numbers = [10, 20, 30]

data = [10, "Harshit", 95.5, True]
```

---

## Why do we use Lists?

Without lists

```python
mark1 = 85
mark2 = 90
mark3 = 95
mark4 = 88
mark5 = 91
```

Managing many variables becomes difficult.

Using a list

```python
marks = [85, 90, 95, 88, 91]
```

Lists help us to:

- Store multiple values together.
- Reduce the number of variables.
- Easily access and modify data.
- Loop through data efficiently.

---

## Creating a List

### Syntax

```python
list_name = [value1, value2, value3]
```

Example

```python
numbers = [10, 20, 30]
```

---

## List Indexing

Python uses **Zero-Based Indexing**.

Example

```python
numbers = [10, 20, 30, 40]

print(numbers[0])
print(numbers[2])
```

Output

```
10
30
```

---

## Negative Indexing

Negative indexing starts from the end of the list.

Example

```python
numbers = [10, 20, 30, 40]

print(numbers[-1])
print(numbers[-2])
```

Output

```
40
30
```

---

## Accessing List Elements

Example

```python
fruits = ["Apple", "Banana", "Mango"]

print(fruits[1])
```

Output

```
Banana
```

---

## Modifying List Elements

Lists are mutable.

Example

```python
numbers = [10, 20, 30]

numbers[1] = 100

print(numbers)
```

Output

```
[10, 100, 30]
```

---

## append()

Used to add an element at the end of the list.

Syntax

```python
list.append(value)
```

Example

```python
numbers = [10, 20]

numbers.append(30)

print(numbers)
```

Output

```
[10, 20, 30]
```

---

## insert()

Used to insert an element at a specific index.

Syntax

```python
list.insert(index, value)
```

Example

```python
numbers = [10, 20, 30]

numbers.insert(1, 15)

print(numbers)
```

Output

```
[10, 15, 20, 30]
```

---

## remove()

Used to remove an element by value.

Syntax

```python
list.remove(value)
```

Example

```python
numbers = [10, 20, 30]

numbers.remove(20)

print(numbers)
```

Output

```
[10, 30]
```

---

## pop()

Used to remove an element using its index.

Syntax

```python
list.pop(index)
```

Example

```python
numbers = [10, 20, 30]

numbers.pop(1)

print(numbers)
```

Output

```
[10, 30]
```

If no index is given,

```python
numbers.pop()
```

removes the last element.

---

## clear()

Used to remove all elements from the list.

Example

```python
numbers = [10, 20, 30]

numbers.clear()

print(numbers)
```

Output

```
[]
```

---

## len()

Returns the number of elements in a list.

Example

```python
numbers = [10, 20, 30]

print(len(numbers))
```

Output

```
3
```

---

## Membership Operators

Used to check whether an element exists in a list.

Example

```python
numbers = [10, 20, 30]

print(20 in numbers)

print(50 not in numbers)
```

Output

```
True
True
```

---

## Traversing a List using for Loop

A **for loop** visits each element one by one.

Example

```python
marks = [45, 78, 91]

for mark in marks:
    print(mark)
```

Output

```
45
78
91
```

---

## Traversing a List using while Loop

A **while loop** accesses elements using their index.

Example

```python
marks = [45, 78, 91]

i = 0

while i < len(marks):
    print(marks[i])
    i = i + 1
```

Output

```
45
78
91
```

---

## Example Program - Print Even Numbers

```python
numbers = [10, 25, 8, 17, 30]

for number in numbers:
    if number % 2 == 0:
        print(number)
```

Output

```
10
8
30
```

### Explanation

- The `for` loop visits every element in the list.
- The variable `number` stores one element at a time.
- `number % 2 == 0` checks whether the number is even.
- If the condition is True, the number is printed.
- No `else` statement is required because we only need even numbers.

---

## Difference between append() and insert()

| append() | insert() |
|-----------|----------|
| Adds at the end | Adds at a specified index |
| Takes one argument | Takes two arguments |

---

## Difference between remove() and pop()

| remove() | pop() |
|----------|-------|
| Removes by value | Removes by index |
| Removes first matching value | Removes element at the given index |

---

## Common Mistakes

### IndexError

Trying to access an index that does not exist.

Example

```python
numbers = [10, 20]

print(numbers[5])
```

---

### ValueError

Trying to remove a value that is not present.

Example

```python
numbers.remove(100)
```

---

### Confusing append() and insert()

```python
append()
```

Always adds to the end.

```python
insert()
```

Adds at a specific index.

---

## Important Points

- Lists are mutable.
- Lists are ordered.
- Lists allow duplicate values.
- Lists can store different data types.
- Index starts from 0.
- Negative indexing starts from -1.
- `append()` adds to the end.
- `insert()` adds at a specific index.
- `remove()` removes by value.
- `pop()` removes by index.
- `clear()` removes all elements.
- `len()` returns the number of elements.
- `in` and `not in` are membership operators.
- `for` loop is used to visit every element directly.
- `while` loop is used to access elements using indexes.

---

## Summary

- List = Ordered and Mutable Collection
- Index starts from 0
- Negative index starts from -1
- `append()` → End
- `insert()` → Specific Index
- `remove()` → By Value
- `pop()` → By Index
- `clear()` → Empty List
- `len()` → Number of Elements
- `in` / `not in` → Membership
- `for` → Traverse Directly
- `while` → Traverse using Index
