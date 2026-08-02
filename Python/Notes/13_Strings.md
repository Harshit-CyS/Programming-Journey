# 13. Strings

## What is a String?

A String is a sequence of characters enclosed inside single quotes (`' '`), double quotes (`" "`), or triple quotes (`''' '''` / `""" """`).

Strings are:

- Ordered
- Immutable
- Allow duplicate characters
- Support indexing
- Support slicing

---

## Creating Strings

```python
name = "Harshit"

city = 'Hyderabad'

message = """Welcome to Python"""
```

---

## Accessing Characters (Indexing)

```python
name = "Harshit"

print(name[0])
print(name[1])
print(name[2])
```

Output

```
H
a
r
```

---

## Negative Indexing

```python
name = "Harshit"

print(name[-1])
print(name[-2])
```

Output

```
t
i
```

---

## String Slicing

Syntax

```python
string[start:end]
```

Example

```python
text = "Engineering"

print(text[0:4])
print(text[4:11])
print(text[8:])
print(text[:7])
```

Output

```
Engi
neering
ring
Enginee
```

---

## String Length

```python
text = "Python"

print(len(text))
```

Output

```
6
```

---

## Membership Operators

### in

```python
text = "Cyber Security"

print("Cyber" in text)
```

Output

```
True
```

---

### not in

```python
print("Java" not in text)
```

Output

```
True
```

---

## String Methods

### upper()

Converts all characters to uppercase.

```python
text = "harshit"

print(text.upper())
```

Output

```
HARSHIT
```

---

### lower()

Converts all characters to lowercase.

```python
text = "HARSHIT"

print(text.lower())
```

Output

```
harshit
```

---

### capitalize()

Capitalizes only the first character.

```python
text = "python"

print(text.capitalize())
```

Output

```
Python
```

---

### title()

Capitalizes the first letter of every word.

```python
text = "i love cyber security"

print(text.title())
```

Output

```
I Love Cyber Security
```

---

### swapcase()

Converts uppercase to lowercase and lowercase to uppercase.

```python
text = "cYBER sECURITY"

print(text.swapcase())
```

Output

```
Cyber Security
```

---

### replace()

Replaces one value with another.

```python
text = "b@n@na"

print(text.replace("@", "a"))
```

Output

```
banana
```

---

### count()

Returns the number of occurrences.

```python
text = "banana"

print(text.count("a"))
```

Output

```
3
```

---

### find()

Returns the index of the first occurrence.

```python
text = "Engineering"

print(text.find("g"))
print(text.find("z"))
```

Output

```
2
-1
```

---

### startswith()

Checks whether a string starts with a value.

```python
text = "Python"

print(text.startswith("P"))
print(text.startswith("p"))
```

Output

```
True
False
```

---

### endswith()

Checks whether a string ends with a value.

```python
text = "Python"

print(text.endswith("n"))
print(text.endswith("N"))
```

Output

```
True
False
```

---

### isalpha()

Returns True if all characters are alphabets.

```python
text = "Python"

print(text.isalpha())
```

Output

```
True
```

---

### isdigit()

Returns True if all characters are digits.

```python
text = "12345"

print(text.isdigit())
```

Output

```
True
```

---

### isalnum()

Returns True if the string contains only alphabets and numbers.

```python
text = "Python123"

print(text.isalnum())
```

Output

```
True
```
---

## split()

The `split()` method splits a string into a List.

```python
text = "Python Java C++"

print(text.split())
```

Output

```
['Python', 'Java', 'C++']
```

Using a custom separator

```python
text = "Apple,Banana,Mango"

print(text.split(","))
```

Output

```
['Apple', 'Banana', 'Mango']
```

---

## join()

The `join()` method joins multiple strings into a single string.

```python
languages = ["Python", "Java", "C++"]

print(" ".join(languages))
```

Output

```
Python Java C++
```

Another Example

```python
print("-".join(languages))
```

Output

```
Python-Java-C++
```

---

## strip()

Removes spaces from both the beginning and end of a string.

```python
text = "   Python   "

print(text.strip())
```

Output

```
Python
```

---

## lstrip()

Removes spaces from the left side.

```python
text = "   Python"

print(text.lstrip())
```

Output

```
Python
```

---

## rstrip()

Removes spaces from the right side.

```python
text = "Python   "

print(text.rstrip())
```

Output

```
Python
```

---

## String Concatenation

Strings can be joined using the `+` operator.

```python
first = "Hello"
second = "World"

print(first + " " + second)
```

Output

```
Hello World
```

---

## String Repetition

The `*` operator repeats a string.

```python
print("Python " * 3)
```

Output

```
Python Python Python
```

---

## Escape Characters

Escape characters begin with a backslash (`\`).

### New Line (`\n`)

```python
print("Hello\nWorld")
```

Output

```
Hello
World
```

---

### Tab (`\t`)

```python
print("Python\tJava")
```

Output

```
Python    Java
```

---

### Backslash (`\\`)

```python
print("\\")
```

Output

```
\
```

---

### Double Quotes (`\"`)

```python
print("He said \"Python\"")
```

Output

```
He said "Python"
```

---

### Single Quotes (`\'`)

```python
print('It\'s Python')
```

Output

```
It's Python
```

---

## f-Strings

f-Strings provide an easy way to insert variables into strings.

```python
name = "Harshit"
age = 18

print(f"My name is {name} and I am {age} years old.")
```

Output

```
My name is Harshit and I am 18 years old.
```

---

## String Immutability

Strings are immutable.

Characters cannot be modified directly.

```python
text = "Python"

text[0] = "J"
```

Raises

```
TypeError
```

Correct Way

```python
text = "Python"

text = "J" + text[1:]

print(text)
```

Output

```
Jython
```

---

## Common Mistakes

### Forgetting that Strings are Immutable

Incorrect

```python
text = "Python"

text[0] = "J"
```

Raises

```
TypeError
```

---

### Using find() Incorrectly

```python
text = "Python"

print(text.find("z"))
```

Output

```
-1
```

`find()` returns **-1** if the value is not found.

---

### Confusing replace() with modify()

```python
text = "banana"

text.replace("a", "@")

print(text)
```

Output

```
banana
```

Correct

```python
text = text.replace("a", "@")

print(text)
```

Output

```
b@n@n@
```

---

## Key Points

- Strings are immutable.
- Strings are ordered.
- Supports indexing.
- Supports negative indexing.
- Supports slicing.
- Supports duplicate characters.
- `upper()` converts to uppercase.
- `lower()` converts to lowercase.
- `replace()` replaces characters.
- `find()` returns the first index.
- `count()` counts occurrences.
- `split()` converts a string into a list.
- `join()` joins multiple strings.
- `strip()` removes extra spaces.
- `startswith()` checks the beginning.
- `endswith()` checks the ending.
- `isalpha()` checks alphabets.
- `isdigit()` checks digits.
- `isalnum()` checks alphabets and digits.
- Escape characters begin with `\`.
- f-Strings insert variables into strings easily.

---

## Quick Revision

- String = Sequence of characters.
- Immutable.
- Ordered.
- Supports indexing.
- Supports slicing.
- `split()` → String → List.
- `join()` → List → String.
- `replace()` returns a new string.
- Escape characters start with `\`.
- Use f-Strings for formatting.
