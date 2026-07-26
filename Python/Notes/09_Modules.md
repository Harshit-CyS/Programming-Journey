# Modules

---

## What is a Module?

A module is a Python file (`.py`) that contains functions, variables, or classes which can be used in another Python program.

Think of a module as a toolbox. Instead of writing every tool yourself, you simply import the toolbox and use the tools you need.

---

## Why do we use Modules?

Modules help us to:

- Reuse code.
- Reduce programming effort.
- Make programs shorter.
- Organize code.
- Improve readability.
- Avoid writing the same code repeatedly.

---

## Types of Modules

There are two types of modules.

### 1. Built-in Modules

These modules are already provided by Python.

Examples:

- math
- random
- os
- time

### 2. User-defined Modules

These modules are created by programmers.

Example:

```python
# calculator.py

def add(a, b):
    return a + b
```

Now another Python file can import and use this function.

---

## Importing a Module

### Syntax

```python
import module_name
```

Example

```python
import math
```

---

## Using Functions from a Module

Example

```python
import math

print(math.sqrt(25))
```

Output

```
5.0
```

---

## Importing Specific Functions

Instead of importing the whole module, we can import only the required function.

Syntax

```python
from module_name import function_name
```

Example

```python
from math import sqrt

print(sqrt(25))
```

Output

```
5.0
```

Notice that we don't need to write `math.sqrt()` because only the `sqrt()` function has been imported.

---

## Aliasing a Module

Sometimes module names are long.

We can give them a shorter name using `as`.

Syntax

```python
import module_name as alias
```

Example

```python
import math as m

print(m.sqrt(49))
```

Output

```
7.0
```

---

## Commonly Used Modules

| Module | Purpose |
|---------|---------|
| math | Mathematical operations |
| random | Generate random numbers |
| os | Operating system operations |
| time | Time-related operations |

---

## Real Life Analogy

Imagine a hospital.

Doctors don't manufacture medicines.

They simply take medicines from the pharmacy whenever required.

Similarly, programmers don't write every function from scratch.

They simply import modules and use the functions already available.

---

## Common Mistakes

### Forgetting to Import the Module

```python
print(math.sqrt(25))
```

Error because `math` has not been imported.

Correct

```python
import math

print(math.sqrt(25))
```

---

### Forgetting the Module Name

Wrong

```python
import math

print(sqrt(25))
```

Correct

```python
import math

print(math.sqrt(25))
```

Unless you have written

```python
from math import sqrt
```

---

### Wrong Alias

Wrong

```python
import math as m

print(math.sqrt(25))
```

Correct

```python
import math as m

print(m.sqrt(25))
```

---

## Important Points

- A module is a Python file (`.py`).
- Modules contain reusable code.
- Built-in modules are already provided by Python.
- User-defined modules are created by programmers.
- `import` imports the complete module.
- `from ... import ...` imports only specific functions.
- `as` is used to create an alias.

---

## Summary

- Module = Python file (`.py`)
- Used for code reusability
- Built-in modules are provided by Python
- User-defined modules are created by programmers
- `import math`
- `math.sqrt()`
- `from math import sqrt`
- `import math as m`
