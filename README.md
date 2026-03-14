# java-test-0001-final-18794-ganesh
Final Project Assignment - This repository contains the complete final project code and documentation.

# Hollow Diamond Star Pattern in Java

This project contains a Java program that prints a **hollow diamond star pattern** using loops. The program takes an integer input from the user and generates a symmetric hollow diamond shape using `*`.

## 📌 Features

* Uses **Java loops (for loops)** to generate patterns
* Demonstrates **nested loop logic**
* Handles **even and odd inputs**
* Prints a **hollow diamond structure**

## 🧠 How the Program Works

1. The program reads an integer `n` from the user.
2. If `n` is odd, it converts it to the next even number for symmetry.
3. It calculates the **middle point (`mid`)**.
4. The pattern is printed in **two parts**:

   * Upper half of the diamond
   * Lower half of the diamond
5. Spaces and stars are printed strategically to create a **hollow structure**.


### 1️⃣ Compile the Program

```bash
javac Main.java
```

### 2️⃣ Run the Program

```bash
java Main
```

### 3️⃣ Enter Input

Enter a number when prompted.

Example:

```
Input:
6
```

### 4️⃣ Output

```
  *
 * *
*   *
 * *
  *
```

## 🛠 Technologies Used

* Java
* Scanner class for user input
* Nested loops
  

⏱ Time Complexity

O(n²)

Reason:

The program uses nested loops.

For every row, another loop runs to print spaces and stars.

Therefore the total operations grow roughly proportional to n × n.

💾 Space Complexity

O(1) (Constant Space)

Reason:

The program only uses a few variables (i, j, mid, n).

No extra memory structures like arrays or lists are used.


