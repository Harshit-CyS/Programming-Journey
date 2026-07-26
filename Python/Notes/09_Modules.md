📦 MODULES IN PYTHON
📌 What is a Module?
A module is a Python file (.py) that contains functions, variables, or classes which can be used in another Python program.
Think of a module as a toolbox 🧰.
Instead of writing every tool yourself, you simply import the toolbox and use the tools you need.
🤔 Why do we need Modules?
Imagine writing the square root formula every time you need it.
Or writing random number logic every time.
That's unnecessary.
Python already provides these in modules.
Modules help us:
✅ Reuse code
✅ Reduce programming effort
✅ Make programs shorter
✅ Organize code
✅ Improve readability
📂 Types of Modules
There are 2 types of modules.
1. Built-in Modules
These are already provided by Python.
Examples:
math
random
os
time
2. User-defined Modules
Modules created by programmers.
Example:
Suppose we create a file named
calculator.py
Inside it
def add(a, b):
    return a + b
Now another file can use it.
📥 Importing a Module
Syntax
import module_name
Example
import math
Using Functions from a Module
Example
import math

print(math.sqrt(25))
Output
5.0
Importing Specific Functions
Instead of importing the whole module
from math import sqrt
Now
print(sqrt(25))
Output
5.0
Notice:
We don't need
math.sqrt()
because only sqrt was imported.
Aliasing a Module
Sometimes module names are long.
We can give them a shorter name.
Syntax
import module_name as alias
Example
import math as m

print(m.sqrt(49))
Output
7.0
Commonly Used Modules
Module	Purpose
math	Mathematical operations
random	Random numbers
os	Operating system operations
time	Time-related operations

Real Life Analogy
Imagine a hospital.
Doctors don't manufacture medicines.
They simply take medicines from the pharmacy.
Similarly,
A programmer doesn't write every function.
They simply import modules and use the functions already available.
Common Mistakes
❌ Forgetting to import the module
print(math.sqrt(25))
Error ❌
Because
import math
is missing.
❌ Forgetting the module name
import math

print(sqrt(25))
Wrong ❌
Correct
print(math.sqrt(25))
Unless you used
from math import sqrt
❌ Wrong alias
import math as m

print(math.sqrt(25))
Wrong ❌
Correct
print(m.sqrt(25))
⭐ Important Points
A module is a Python file.
Modules contain reusable code.
Built-in modules are provided by Python.
User-defined modules are created by programmers.
import imports the complete module.
from ... import ... imports specific functions.
as is used to create an alias.
🎯 Viva Questions
Q1. What is a module?
A module is a Python file containing reusable code such as functions, variables, and classes.
Q2. Why are modules used?
To reuse code, organize programs, and reduce programming effort.
Q3. Difference between
import math
and
from math import sqrt
import math
→ Imports the complete module.
from math import sqrt
→ Imports only the sqrt() function.
🧠 Mental Model
Think of a module as a toolbox.
🧰 math

├── sqrt()
├── factorial()
├── sin()
├── cos()
├── tan()
You first bring the toolbox into your room (import), then pick the tool you need.
⚡ One Minute Revision
✔ Module = Python file (.py)

✔ Built-in
    → math
    → random
    → os
    → time

✔ User-defined
    → Created by programmer

✔ import math

✔ math.sqrt()

✔ from math import sqrt

✔ import math as m

✔ Modules = Code Reusability
