

# Linear Equation Solver (C++)

A robust command-line tool designed to solve systems of linear equations using the **Gauss-Jordan Elimination** method. The program bridges the gap between human-readable equations and matrix mathematics by parsing string-based inputs into a solvable augmented matrix.

## 🚀 Features

* **Natural Input Parsing:** Processes equations with spaces and standard operators (e.g., `2x1 + 3x2 = 10`).
* **Automated Validation:**
* Scans for missing variables within the system.
* Ensures variable indices match the user-defined range.
* Filters out invalid characters to prevent runtime crashes.


* **Matrix Visualization:** Displays the transformation from the initial **Augmented Matrix** to the final **Reduced Row Echelon Form (RREF)**.
* **Scalable Solver:** Supports systems of up to 100 equations.

---

## 🛠 How to Use

### 1. Compile the Code

Use any C++ compiler (such as `g++` or the Visual Studio compiler).

```bash
g++ ConsoleApplication1.cpp -o solver

```

### 2. Run the Program

```bash
./solver

```

### 3. Define the System

1. Enter the **number of equations** (and variables) when prompted.
2. **Input Equations:** Type your equations one by one.
* *Example format:* `1x1 + 2x2 = 5`
* *Requirement:* Ensure you include all variables $x_1$ through $x_n$ for the validation logic to process the system correctly.



---

## 📐 Mathematical Method

The program automates the process of solving linear systems by converting them into an **Augmented Matrix**:

$$\left[
\begin{array}{cc|c}
a_{11} & a_{12} & b_1 \\
a_{21} & a_{22} & b_2
\end{array}
\right]$$

It then applies the **Gauss-Jordan Algorithm** through two primary row operations:

1. **Normalization:** Dividing a row by its pivot element to achieve a leading 1.
2. **Elimination:** Subtracting the normalized row from all other rows to create zeros in the current column, eventually reaching the identity matrix on the left side.

---

## ⚠️ Limitations

* **Variable Naming:** The parser is hardcoded to look for the character `x` followed by an integer (e.g., `x1`, `x2`).
* **Singular Matrices:** The current version does not explicitly catch "No Solution" or "Infinite Solutions." Division by zero may occur if the matrix is singular.
* **Hardcoded Limits:** The system size is currently capped at 100 equations for memory stability.

