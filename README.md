# 🧮 Arbitrary Precision Calculator (APC)

## 📌 Project Overview

The Arbitrary Precision Calculator (APC) is a C programming project designed to perform arithmetic operations on large integers that exceed the storage capacity of standard C data types such as `int` and `long`.

This project uses **Doubly Linked Lists (DLL)** to store and process individual digits of large numbers. It supports addition, subtraction, multiplication, and division through dynamic memory allocation and linked list operations.

## 🎯 Project Objectives

- Implement arithmetic operations on large numbers.
- Understand Doubly Linked List concepts.
- Overcome standard data type limitations.
- Perform dynamic memory allocation.
- Develop modular and reusable C programs.
- Understand number validation and sign handling.

## ✨ Features

The calculator supports the following operations:

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `x` | Multiplication |
| `/` | Division |

### Key Functionalities

- Handles large integer operands.
- Supports positive and negative numbers.
- Validates command-line arguments.
- Handles arithmetic operations using linked lists.
- Manages positive and negative results.
- Checks division by zero.

## 🛠️ Technologies Used

- Programming Language: C
- Data Structure: Doubly Linked List
- Dynamic Memory Allocation: `malloc()`, `free()`
- Pointers and Structures
- Command-Line Arguments (`argc`, `argv`)
- Modular Programming
- Input Validation

## 🧠 Data Structure Used

### Doubly Linked List

A Doubly Linked List is used to store each digit of a large integer.

Each node contains three fields:

- `prev` – Pointer to the previous node.
- `data` – Stores an individual digit.
- `next` – Pointer to the next node.

```c
typedef struct node
{
    struct node *prev;
    int data;
    struct node *next;
} Dlist;
```

The digits are stored in linked list nodes, allowing arithmetic operations on numbers of arbitrary length without relying on standard integer storage limits.

## 🔄 Project Workflow

1. Accept two operands and an arithmetic operator through command-line arguments.
2. Validate the number of arguments and operands.
3. Identify the operator.
4. Handle positive and negative signs separately.
5. Convert the operand digits into Doubly Linked Lists.
6. Perform the selected arithmetic operation.
7. Manage the sign of the result.
8. Display the final result.

## 📂 Project Structure

```text
APC/
│
├── main.c
├── apc.h
├── validation.c
├── validation.h
├── sign.c
├── sign.h
├── dll.c
├── dll.h
├── addition.c
├── subtraction.c
├── multiplication.c
├── division.c
├── cmp.c
└── Makefile
```

*File names may be adjusted according to the actual repository structure.*

## ⚙️ Compilation

Compile the project using GCC:

```bash
gcc main.c validation.c sign.c dll.c cmp.c addition.c subtraction.c multiplication.c division.c -o apc
```

Alternatively, use the Makefile:

```bash
make
```

## ▶️ Execution

The calculator accepts three command-line arguments:

```bash
./apc operand1 operator operand2
```

### Example Operations

**1. Addition**

```bash
./apc 123456789 + 987654321
```

**2. Subtraction**

```bash
./apc 987654321 - 123456789
```

**3. Multiplication**

```bash
./apc 12345 x 6789
```

**4. Division**

```bash
./apc 987654321 / 123
```

**5. Negative Number Operations**

```bash
./apc -12345 + 6789
```

## 📚 Concepts Learned

Through this project, I gained practical experience in:

- Doubly Linked List implementation.
- Dynamic memory allocation.
- Pointer manipulation.
- Arithmetic algorithms.
- Handling large integer values.
- Sign handling for negative numbers.
- Command-line argument validation.
- Modular programming in C.
- Memory management and debugging.

## 🚀 Future Enhancements

- Support floating-point arithmetic.
- Improve arithmetic operation efficiency.
- Extend support for additional mathematical operations.
- Improve error handling and input validation.

## 👩‍💻 Author

**Architha Mangannagari**

C Programming | Data Structures | Embedded Systems Enthusiast|
