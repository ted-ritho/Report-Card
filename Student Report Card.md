# Student Report Card System – Java Console Application

This Java program is a **Student Report Card Generator** that collects school details, student names, and subject scores. It calculates totals, assigns grades, computes class statistics, and prints a well-formatted report card to the console.

## 📌 Features

### ✔ 1. Input School Details
The program asks the user to enter:
* School Name
* Teacher’s Name
* Grade
* Year

These values are stored and later displayed in the report card header.

### ✔ 2. Input Records for 12 Students
The program uses arrays and a `for` loop to collect:
* Student Name
* Scores in **6 subjects** (English, Math, History, Geography, Science, Programming)

All scores are stored in **parallel arrays** for easy processing.

### ✔ 3. Calculate Student Totals
Immediately after entering the six subject marks, the program:
* Adds them together.
* Stores each student’s total score.
* Automatically prepares the value for ranking.

### ✔ 4. Grade Assignment (Rank Determination)
Grades are awarded according to the following scale based on Total Marks:

| Total Marks | Grade |
| :--- | :---: |
| **≥ 540** | A |
| **≥ 480** | B |
| **≥ 420** | C |
| **≥ 360** | D |
| **< 360** | F |

The program also counts how many students fall into each grade category.

### ✔ 5. Class Statistics Generated
The program calculates:
* Total scores for each subject (English, Math, History, Geography, Science, Programming).
* Class grand total.
* Averages for each subject.
* Overall class average.

### ✔ 6. Well-Formatted Report Card Output
The output is printed using `System.out.printf()` with aligned columns that match a professional table structure:
* School Header Section
* Student Performance Table
* Totals Row
* Averages Row
* Summary of Grades (A, B, C, D, F counts)

The result looks like a clean report card similar to a spreadsheet or printed marksheet.

---

## 📂 Technologies Used

* **Java**
* **Scanner Class** (for user input)
* **Arrays** (to store student data)
* **Loops & Conditions** (for processing)
* **printf Formatting** (for structured output)

---

## 🧠 How the Logic Works



### 🔹 1. Arrays
Each student has an entry in parallel arrays:
* `studentName[]`
* `english[]`
* `math[]`
* ...and so on.

### 🔹 2. Looping
A single `for` loop runs **12 times** to collect and store data.

### 🔹 3. Totals & Averages
Another loop computes:
* Grade letters
* Subject totals
* Class totals
* Final averages

### 🔹 4. Final Output
Everything is formatted into a clean tabular report using `printf`.

---

## ▶ How To Run

1.  **Copy the code** into a file named: `Main.java`
2.  **Compile it** with the following command:
    ```bash
    javac Main.java
    ```
3.  **Run it** with:
    ```bash
    java Main
    ```

---

## 📘 Purpose of This Program

This project is perfect for:
* **Java beginners** learning arrays and loops.
* Students practicing **formatted console output**.
* Schools generating **automated report cards**.
* Anyone wanting a practical example of **Java data processing**.