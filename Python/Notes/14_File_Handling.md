# Python Topic 14: File Handling

## 1. Definition

File Handling in Python is the process of creating, opening, reading, writing, appending, and managing files using Python programs.

Normally, variables store data temporarily in memory. When a program finishes, that data is generally lost.

Files allow us to store information permanently so that it can be accessed even after the program terminates.

**Example:** A program that stores usernames in a text file can retrieve those usernames the next time it runs.

---

## 2. Why Do We Need File Handling?

Imagine creating a program that asks for a user's name and age.

```python
name = input("Enter your name: ")
age = input("Enter your age: ")
```

The values are stored in variables.

But when the program terminates, those values are not automatically saved for the next execution.

File handling solves this problem.

We can use it to:

- Store information permanently.
- Read previously stored information.
- Update existing information.
- Maintain logs and records.
- Store configuration settings.
- Process large amounts of text data.

**Cybersecurity connection:** Security tools frequently read log files, write reports, store configuration information, and analyse suspicious activity.

---

## 3. Understanding File Handling

### 3.1 Opening a file

Python provides the built-in `open()` function to open files.

**Syntax:**

```python
file = open("filename.txt", "mode")
```

Here:

- `file` is a file object.
- `filename.txt` is the name of the file.
- `mode` specifies what operation we want to perform.

Example:

```python
file = open("data.txt", "r")
```

This opens `data.txt` in read mode.

### 3.2 File Modes

A file mode determines how Python interacts with a file.

| Mode | Meaning |
|---|---|
| `r` | Read an existing file |
| `w` | Write to a file, replacing existing content |
| `a` | Append content to the end of a file |
| `x` | Create a new file, failing if it already exists |
| `r+` | Read and write |
| `w+` | Read and write, replacing existing content |
| `a+` | Read and append |

Important distinctions:

**Read (`r`)**
- Opens an existing file.
- Raises `FileNotFoundError` if the file does not exist.
- Does not modify its content.

**Write (`w`)**
- Creates the file if it does not exist.
- If the file already exists, its previous content is erased.
- New content is written from the beginning.

**Append (`a`)**
- Creates the file if it does not exist.
- Preserves existing content.
- Adds new content at the end.

**Exclusive creation (`x`)**
- Creates a new file.
- Raises `FileExistsError` if the filename already exists.

### 3.3 Reading a File

Python provides several methods to read file contents.

#### A. `read()`

Reads the entire file content as a string.

```python
file = open("data.txt", "r")

content = file.read()

print(content)

file.close()
```

Assume `data.txt` contains:

```text
Hello Harshit
Welcome to Python
```

Output:

```text
Hello Harshit
Welcome to Python
```

You can also specify how many characters to read:

```python
file = open("data.txt", "r")

content = file.read(5)

print(content)

file.close()
```

Output:

```text
Hello
```

#### B. `readline()`

Reads one line at a time.

```python
file = open("data.txt", "r")

print(file.readline())
print(file.readline())

file.close()
```

Output:

```text
Hello Harshit

Welcome to Python
```

Note: `readline()` includes the newline character `\n` when one is present. The `print()` function adds its own newline, which can produce an extra blank line.

#### C. `readlines()`

Reads all lines and returns them as a list of strings.

```python
file = open("data.txt", "r")

lines = file.readlines()

print(lines)

file.close()
```

Output:

```python
['Hello Harshit\n', 'Welcome to Python']
```

**Difference between the three methods:**

| Method | What it returns |
|---|---|
| `read()` | Entire content as a string |
| `readline()` | One line as a string |
| `readlines()` | All lines as a list |

### 3.4 Writing to a File

Python provides the `write()` method to write data into a file.

```python
file = open("data.txt", "w")

file.write("Learning Python")

file.close()
```

The file now contains:

```text
Learning Python
```

Important: If `data.txt` already contained information, opening it with `w` erased the previous content.

The `write()` method does not automatically add a newline.

Example:

```python
file = open("data.txt", "w")

file.write("Hello\n")
file.write("World")

file.close()
```

File content:

```text
Hello
World
```

### 3.5 Appending to a File

Appending means adding new content without deleting existing content.

```python
file = open("data.txt", "a")

file.write("\nWelcome Harshit")

file.close()
```

If the file previously contained:

```text
Hello
World
```

It will now contain:

```text
Hello
World
Welcome Harshit
```

**Remember:**

- `w` replaces existing content.
- `a` preserves existing content and adds new content.

### 3.6 Closing a File

After completing file operations, we should close the file.

```python
file = open("data.txt", "r")

content = file.read()

file.close()
```

Why close files?

- Releases system resources.
- Prevents unnecessary open file handles.
- Helps ensure buffered data is properly written.
- Avoids problems when other programs need to access the file.

### 3.7 The `with open()` Statement

Python provides a cleaner and safer way to work with files.

```python
with open("data.txt", "r") as file:
    content = file.read()
    print(content)
```

The file automatically closes when execution leaves the `with` block, even if an exception occurs.

Therefore, we don't need to manually call `file.close()`.

**This is the recommended approach for normal file handling.**

Compare:

Without `with`:

```python
file = open("data.txt", "r")

content = file.read()

file.close()
```

With `with`:

```python
with open("data.txt", "r") as file:
    content = file.read()
```

The second approach is shorter and manages the file's lifetime automatically.

### 3.8 File Cursor

A file cursor is the position from which Python reads or writes data in a file.

Imagine a cursor moving through the contents of a document.

Python provides:

- `tell()` to find the current cursor position.
- `seek()` to move the cursor to a specified position.

Example:

```python
with open("data.txt", "r") as file:
    print(file.tell())

    print(file.read(5))

    print(file.tell())

    file.seek(0)

    print(file.read(5))
```

Assume `data.txt` contains:

```text
Hello World
```

Output:

```text
0
Hello
5
Hello
```

Explanation:

1. Initially, the cursor is at position 0.
2. `read(5)` reads five characters.
3. The cursor moves to position 5.
4. `seek(0)` moves it back to the beginning.
5. `read(5)` reads the same five characters again.

---

## 4. Common Mistakes

### Mistake 1: Using `r` for a file that doesn't exist

```python
file = open("unknown.txt", "r")
```

This raises `FileNotFoundError`.

### Mistake 2: Accidentally using `w`

```python
file = open("data.txt", "w")
```

This erases existing content.

Use `a` if you want to preserve the existing content and add more.

### Mistake 3: Forgetting to close a file

When not using `with open()`, remember to close the file after finishing operations.

### Mistake 4: Expecting `write()` to add a newline

```python
file.write("Hello")
file.write("World")
```

The result is:

```text
HelloWorld
```

Use `\n` when you want a line break.

### Mistake 5: Confusing `read()` and `readline()`

`read()` reads the remaining content, whereas `readline()` reads only the next line.

### Mistake 6: Reading twice without resetting the cursor

After reading the entire file, the cursor is at the end.

```python
content = file.read()
content_again = file.read()
```

The second read usually returns an empty string.

Use `file.seek(0)` to return to the beginning.

---

## 5. Important Points

1. `open()` is used to open a file.
2. `read()` reads the entire remaining content.
3. `readline()` reads one line.
4. `readlines()` returns all lines as a list.
5. `write()` writes content to a file.
6. `w` overwrites existing content.
7. `a` appends content.
8. `r` reads an existing file.
9. `close()` closes an opened file.
10. `with open()` automatically closes the file.
11. `tell()` returns the current cursor position.
12. `seek()` changes the cursor position.

---

## 6. Mental Model

Think of a file as a notebook.

- `open()` = Opening the notebook.
- `r` = Reading what's already written.
- `w` = Erasing the old page and writing new content.
- `a` = Adding something at the end.
- `read()` = Reading everything remaining.
- `readline()` = Reading one line.
- `readlines()` = Collecting all lines into a list.
- `tell()` = Checking where you're currently reading.
- `seek()` = Moving to another position.
- `close()` = Closing the notebook.
- `with open()` = Automatically closing the notebook when you're done.

---

## 7. Interview Questions

**Q1. What is file handling in Python?**

File handling is the process of creating, opening, reading, writing, appending, and managing files using Python.

**Q2. What is the difference between `w` and `a` modes?**

`w` overwrites existing content, whereas `a` preserves existing content and adds new content at the end.

**Q3. What is the difference between `read()` and `readline()`?**

`read()` reads all remaining content, while `readline()` reads one line at a time.

**Q4. Why do we use `with open()`?**

It automatically closes the file after the block finishes, even when an exception occurs.

**Q5. What is the purpose of `tell()` and `seek()`?**

`tell()` returns the current file cursor position, while `seek()` moves the cursor to another position.

**Q6. What happens if we open a non-existent file in `r` mode?**

Python raises `FileNotFoundError`.

**Q7. What happens if we open an existing file in `w` mode?**

Its existing content is erased before new content is written.

---

## 8. Mini Challenge

Create a Python program that:

1. Asks the user for their name.
2. Asks the user for their age.
3. Saves both details in a file named `student.txt`.
4. Reads the saved information.
5. Displays the information on the screen.
6. Adds a new line saying `Learning Python!` without deleting the previous information.

**Expected file content:**

```text
Name: Harshit
Age: 18
Learning Python!
```

### One possible solution

```python
name = input("Enter your name: ")
age = input("Enter your age: ")

with open("student.txt", "w") as file:
    file.write("Name: " + name + "\n")
    file.write("Age: " + age + "\n")

with open("student.txt", "r") as file:
    print(file.read())

with open("student.txt", "a") as file:
    file.write("Learning Python!\n")
```

Note: The program displays the name and age before appending the final line. Reading the file again after appending would display all three lines.

---

## 9. One-Minute Revision

| Function / Mode | Purpose |
|---|---|
| `open()` | Opens a file |
| `read()` | Reads remaining content |
| `readline()` | Reads one line |
| `readlines()` | Reads lines into a list |
| `write()` | Writes content |
| `close()` | Closes a file |
| `with open()` | Automatically closes a file |
| `tell()` | Returns cursor position |
| `seek()` | Moves cursor position |
| `r` | Read |
| `w` | Write / overwrite |
| `a` | Append |
| `x` | Create exclusively |

---

## 10. Summary

File handling allows Python programs to store and retrieve information permanently.

The most important concepts are:

- Opening files with `open()`.
- Choosing the correct file mode.
- Reading using `read()`, `readline()`, and `readlines()`.
- Writing using `write()`.
- Appending using `a` mode.
- Managing files using `with open()`.
- Understanding file cursor movement through `tell()` and `seek()`.

**Remember:** Prefer `with open()` for normal file operations because it automatically handles closing the file.

**Topic 14 completed: File Handling.**
