# 12. Dictionaries

## What is a Dictionary?

A Dictionary is an ordered collection of data stored as **Key : Value** pairs.

- Stores data using Keys and Values.
- Keys must be unique.
- Values can be duplicated.
- Mutable (can be modified).
- Ordered (Python 3.7+).

---

## Why do we need Dictionaries?

Lists store values using indexes.

Example:

```python
student = ["Harshit", 18, "CSE"]

print(student[0])
```

Output

```
Harshit
```

Remembering indexes becomes difficult.

Dictionaries allow us to use meaningful names instead of indexes.

Example:

```python
student = {
    "name": "Harshit",
    "age": 18,
    "branch": "CSE"
}

print(student["name"])
```

Output

```
Harshit
```

---

## Dictionary Syntax

```python
student = {
    "name": "Harshit",
    "age": 18,
    "branch": "CSE"
}
```

Here,

- `"name"` → Key
- `"Harshit"` → Value
- `"age"` → Key
- `18` → Value
- `"branch"` → Key
- `"CSE"` → Value

---

## Creating Dictionaries

```python
student = {
    "name": "Harshit",
    "age": 18
}
```

Empty Dictionary

```python
student = {}
```

or

```python
student = dict()
```

---

## Accessing Values

```python
student = {
    "name": "Harshit",
    "age": 18,
    "branch": "CSE"
}

print(student["name"])
print(student["age"])
print(student["branch"])
```

Output

```
Harshit
18
CSE
```

---

## Accessing a Non-Existing Key

```python
student = {
    "name": "Harshit"
}

print(student["branch"])
```

Raises

```
KeyError
```

---

## Adding New Items

```python
student = {
    "name": "Harshit",
    "age": 18
}

student["branch"] = "CSE"

print(student)
```

Output

```python
{
    'name': 'Harshit',
    'age': 18,
    'branch': 'CSE'
}
```

---

## Updating Existing Values

```python
student = {
    "name": "Harshit",
    "age": 18
}

student["age"] = 19

print(student)
```

Output

```python
{
    'name': 'Harshit',
    'age': 19
}
```

---

## Multiple Dictionaries inside a List

A List can contain multiple Dictionaries.

```python
students = [
    {
        "name": "Harshit",
        "age": 18,
        "branch": "CSE"
    },
    {
        "name": "Ritika",
        "age": 18,
        "branch": "ECE"
    },
    {
        "name": "Rahul",
        "age": 19,
        "branch": "AIML"
    }
]
```

Access the first Dictionary

```python
print(students[0])
```

Output

```python
{
    'name': 'Harshit',
    'age': 18,
    'branch': 'CSE'
}
```

Access an individual value

```python
print(students[1]["name"])
```

Output

```
Ritika
```

Another Example

```python
print(students[2]["branch"])
```

Output

```
AIML
```

---

## Mutable Nature of Dictionaries

Dictionaries are mutable.

This means values can be added and modified.

Example

```python
student = {
    "name": "Harshit",
    "age": 18
}

student["age"] = 19
student["branch"] = "CSE"

print(student)
```

Output

```python
{
    'name': 'Harshit',
    'age': 19,
    'branch': 'CSE'
}
```
---

## Dictionary vs List

| Feature | List | Dictionary |
|---------|------|------------|
| Stores Data Using | Index | Key |
| Ordered | ✅ Yes | ✅ Yes |
| Mutable | ✅ Yes | ✅ Yes |
| Duplicate Values | ✅ Yes | ✅ Yes |
| Duplicate Keys | ❌ Not Applicable | ❌ No |
| Access Using | Index | Key |

---

## When to Use

### Use Lists when

- Order matters.
- Data is accessed using indexes.
- Similar values are stored.

Examples

- Shopping Cart
- Playlist
- To-do List

---

### Use Dictionaries when

- Every value needs a meaningful name.
- Fast access using keys is required.
- Related information is stored together.

Examples

- Student Details
- Employee Records
- Contact Details
- Product Information

---

## Common Mistakes

### Using Duplicate Keys

```python
student = {
    "name": "Harshit",
    "name": "Ritika"
}

print(student)
```

Output

```python
{
    'name': 'Ritika'
}
```

The second value replaces the first one because Dictionary keys must be unique.

---

### Accessing a Missing Key

```python
student = {
    "name": "Harshit"
}

print(student["age"])
```

Raises

```
KeyError
```

---

### Forgetting Quotes Around String Keys

Incorrect

```python
student = {
    name: "Harshit"
}
```

Raises

```
NameError
```

Correct

```python
student = {
    "name": "Harshit"
}
```

---

## Practice

### Example 1

```python
student = {
    "name": "Harshit",
    "age": 18,
    "branch": "CSE"
}

print(student["branch"])
```

Output

```
CSE
```

---

### Example 2

```python
student = {
    "name": "Harshit"
}

student["age"] = 18

print(student)
```

Output

```python
{
    'name': 'Harshit',
    'age': 18
}
```

---

### Example 3

```python
students = [
    {
        "name": "Harshit",
        "age": 18
    },
    {
        "name": "Ritika",
        "age": 18
    }
]

print(students[1]["name"])
```

Output

```
Ritika
```

---

## Key Points

- Dictionary stores data as Key : Value pairs.
- Keys must be unique.
- Values can be duplicated.
- Dictionaries are mutable.
- Dictionaries are ordered (Python 3.7+).
- Values are accessed using keys.
- New items can be added using a new key.
- Existing values can be updated using an existing key.
- A List can contain multiple Dictionaries.

---

## Quick Revision

- Dictionary = Key : Value pairs.
- Keys are unique.
- Values can repeat.
- Uses `{}`.
- Access values using keys.
- Dictionaries are mutable.
- Add a new item using a new key.
- Update an item using an existing key.
- Multiple Dictionaries can be stored inside a List.
- Use Dictionaries when meaningful names are better than indexes.
