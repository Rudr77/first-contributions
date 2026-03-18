# Learn Python Basics

A beginner-friendly introduction to Python programming.

---

## 1. Hello, World!

```python
print("Hello, World!")
```

---

## 2. Variables and Data Types

```python
# Integer
age = 25

# Float
price = 9.99

# String
name = "Alice"

# Boolean
is_student = True

print(age, price, name, is_student)
```

---

## 3. String Operations

```python
first = "Hello"
second = "Python"

# Concatenation
greeting = first + ", " + second + "!"
print(greeting)  # Hello, Python!

# f-string (recommended)
message = f"My name is {name} and I am {age} years old."
print(message)

# String methods
print("hello".upper())       # HELLO
print("  hello  ".strip())   # hello
print("hello world".split()) # ['hello', 'world']
```

---

## 4. Lists

```python
fruits = ["apple", "banana", "cherry"]

# Access by index (0-based)
print(fruits[0])   # apple
print(fruits[-1])  # cherry (last item)

# Add and remove
fruits.append("mango")
fruits.remove("banana")

# Loop through a list
for fruit in fruits:
    print(fruit)

# List length
print(len(fruits))
```

---

## 5. Dictionaries

```python
person = {
    "name": "Bob",
    "age": 30,
    "city": "New York"
}

# Access values
print(person["name"])   # Bob

# Add or update
person["email"] = "bob@example.com"

# Loop through key-value pairs
for key, value in person.items():
    print(f"{key}: {value}")
```

---

## 6. Conditionals (if / elif / else)

```python
score = 75

if score >= 90:
    print("Grade: A")
elif score >= 75:
    print("Grade: B")
elif score >= 60:
    print("Grade: C")
else:
    print("Grade: F")
```

---

## 7. Loops

### for loop
```python
for i in range(5):
    print(i)  # 0 1 2 3 4
```

### while loop
```python
count = 0
while count < 3:
    print(f"count = {count}")
    count += 1
```

---

## 8. Functions

```python
def greet(name):
    return f"Hello, {name}!"

message = greet("Alice")
print(message)  # Hello, Alice!

# Default parameter
def power(base, exponent=2):
    return base ** exponent

print(power(3))     # 9
print(power(2, 10)) # 1024
```

---

## 9. Classes and Objects

```python
class Animal:
    def __init__(self, name, sound):
        self.name = name
        self.sound = sound

    def speak(self):
        return f"{self.name} says {self.sound}!"

dog = Animal("Dog", "Woof")
cat = Animal("Cat", "Meow")

print(dog.speak())  # Dog says Woof!
print(cat.speak())  # Cat says Meow!
```

---

## 10. Error Handling

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Error: Cannot divide by zero.")
finally:
    print("This always runs.")
```

---

## 11. List Comprehensions

```python
# Traditional approach
squares = []
for n in range(1, 6):
    squares.append(n ** 2)

# List comprehension (concise)
squares = [n ** 2 for n in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

# With condition
evens = [n for n in range(10) if n % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]
```

---

## 12. File Handling

```python
# Write to a file
with open("notes.txt", "w") as f:
    f.write("Learning Python is fun!\n")

# Read from a file
with open("notes.txt", "r") as f:
    content = f.read()
    print(content)
```

---

## Practice Exercises

1. Write a function that checks if a number is even or odd.
2. Create a list of numbers and print only those greater than 10.
3. Build a simple calculator that adds, subtracts, multiplies, and divides two numbers.
4. Write a program that counts how many vowels are in a given string.
5. Create a `Student` class with `name`, `grade`, and a method `is_passing()` that returns `True` if the grade is 60 or above.

---

## Next Steps

- [Python Official Docs](https://docs.python.org/3/)
- Practice on [LeetCode](https://leetcode.com/) or [HackerRank](https://www.hackerrank.com/domains/python)
- Explore libraries: `math`, `random`, `os`, `datetime`
