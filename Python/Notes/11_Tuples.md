# 11. Tuples

## What is a Tuple?

A **Tuple** is an **ordered collection of multiple values that cannot be modified after creation**.

- Ordered
- Immutable
- Allows duplicate values
- Supports indexing

### Syntax

```python
student = ("Harshit", 18, "CSE")
```

---

## Why do we need Tuples?

Tuples are used to store data that **should not change**.

Examples:
- Days of the week
- Months of the year
- RGB values
- Coordinates
- Fixed student records

---

## Creating Tuples

```python
numbers = (10, 20, 30)

fruits = ("Apple", "Banana", "Orange")
```

---

## Single Element Tuple

A comma is mandatory.

```python
t = (10,)
```

Without the comma:

```python
t = (10)
```

This is an integer, **not** a Tuple.

---

## Accessing Elements (Indexing)

```python
student = ("Harshit", 18, "CSE")

print(student[0])
print(student[1])
print(student[2])
```

Output

```
Harshit
18
CSE
```

---

## Negative Indexing

```python
student = ("Harshit", 18, "CSE")

print(student[-1])
print(student[-2])
```

Output

```
CSE
18
```

---

## Length of a Tuple

```python
student = ("Harshit", 18, "CSE")

print(len(student))
```

Output

```
3
```

---

## Membership Operators

### in

```python
student = ("Harshit", 18, "CSE")

print("Harshit" in student)
```

Output

```
True
```

### not in

```python
print("Python" not in student)
```

Output

```
True
```

---

## Tuple Methods

### count()

Returns the number of occurrences of a value.

```python
fruits = ("Apple", "Banana", "Apple")

print(fruits.count("Apple"))
```

Output

```
2
```

---

### index()

Returns the index of the first occurrence.

```python
fruits = ("Apple", "Banana", "Apple")

print(fruits.index("Banana"))
```

Output

```
1
```

---

## Tuple Packing

Packing means storing multiple values inside one Tuple.

```python
student = "Harshit", 18, "CSE"

print(student)
```

Output

```
('Harshit', 18, 'CSE')
```

Python automatically packs the values into a Tuple.

---

## Tuple Unpacking

Unpacking means assigning Tuple elements to separate variables.

```python
student = ("Harshit", 18, "CSE")

name, age, branch = student

print(name)
print(age)
print(branch)
```

Output

```
Harshit
18
CSE
```

### Rule

The number of variables must match the number of Tuple elements.

Correct

```python
a, b = (10, 20)
```

Incorrect

```python
a, b = (10, 20, 30)
```

Raises

```
ValueError: too many values to unpack
```

---

## Swapping Variables

Python uses Tuple packing and unpacking internally.

```python
a = 5
b = 10

a, b = b, a

print(a)
print(b)
```

Output

```
10
5
```

---

## Nested Tuples

A Tuple can contain other Tuples.

```python
students = (
    ("Harshit", 18, "CSE"),
    ("Ritika", 18, "ECE"),
    ("Rahul", 19, "AIML")
)
```

Access an inner Tuple

```python
print(students[1])
```

Output

```
('Ritika', 18, 'ECE')
```

Access an individual element

```python
print(students[1][2])
```

Output

```
ECE
```

---

## Immutability

Tuple elements cannot be modified.

```python
student = ("Harshit", 18, "CSE")

student[1] = 19
```

Raises

```
TypeError: 'tuple' object does not support item assignment
```

---

# List vs Tuple

| Feature | List | Tuple |
|----------|------|-------|
| Syntax | `[]` | `()` |
| Mutable | ✅ Yes | ❌ No |
| Ordered | ✅ Yes | ✅ Yes |
| Allows Duplicates | ✅ Yes | ✅ Yes |
| Indexing | ✅ Yes | ✅ Yes |
| append() | ✅ Yes | ❌ No |
| remove() | ✅ Yes | ❌ No |

---

# When to Use

Use **List** when data changes frequently.

Examples:
- Shopping cart
- Playlist
- To-do list

Use **Tuple** when data should remain fixed.

Examples:
- Days of the week
- Coordinates
- RGB values
- Student records

---

# Key Points

- Tuple is an ordered collection.
- Tuple is immutable.
- Supports indexing.
- Supports negative indexing.
- Allows duplicate values.
- Packing stores multiple values into one Tuple.
- Unpacking assigns Tuple values to multiple variables.
- Nested Tuples are Tuples inside another Tuple.
- Choose Lists for changing data and Tuples for fixed data.
