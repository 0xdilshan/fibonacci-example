# Fibonacci Example (Java, Python, JavaScript)

This repository demonstrates a simple recursive implementation of the
**Fibonacci sequence** in:

-   Java
-   Python
-   JavaScript

------------------------------------------------------------------------

## 📘 What is the Fibonacci Sequence?

The **Fibonacci sequence** is a series of numbers where each number is
the sum of the two preceding ones.

It starts like this:

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...

### Mathematical Definition

-   F(0) = 0
-   F(1) = 1
-   F(n) = F(n - 1) + F(n - 2), for n > 1

------------------------------------------------------------------------

## 🧠 How It Works (Recursive Approach)

To compute `F(n)`:

-   If `n` is 0 or 1 → return `n`
-   Otherwise → return `F(n-1) + F(n-2)`

Example breakdown:

F(5) = F(4) + F(3) = (F(3) + F(2)) + (F(2) + F(1))

Each function call breaks into smaller Fibonacci calls.

------------------------------------------------------------------------

## 🚀 How to Run

### ☕ Java

``` bash

javac path/of/Fibonacci.java
java Fibonacci
```

### 🐍 Python

``` bash
python path/of/fibonacci.py
```

### 🌐 JavaScript (Node.js)

``` bash
node path/of/fibonacci.js
```

------------------------------------------------------------------------

## ⚠️ Performance Note

This recursive solution has:

-   Time Complexity: **O(2\^n)**
-   Space Complexity: **O(n)** (due to recursion stack)

It becomes very slow for large `n`.

------------------------------------------------------------------------

## 📚 Why is Fibonacci Important?

The Fibonacci sequence appears in:

-   Nature (sunflowers, pinecones, shells)
-   Algorithm design and recursion examples
-   Dynamic programming problems
-   Financial market analysis
-   The Golden Ratio (φ ≈ 1.618)

------------------------------------------------------------------------

## 📜 License

`MIT` License