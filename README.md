# 🧩 Sudoku Solver – Python (Backtracking + OOP)

This project is a fully functional **Sudoku solver** implemented in Python using:

* **Object-Oriented Programming (OOP)**
* **Backtracking recursion**
* **Generator expressions**
* **List comprehensions**
* A clean, reusable **Board** class

The solver accepts a partially filled 9×9 Sudoku puzzle and produces a valid, completed board.

---

## 📌 Features

### ✔ Object-Oriented Design

All logic is encapsulated in a single `Board` class, which stores:

* The board itself
* All validation logic
* The recursive solving method
* A custom `__str__` method for clean printing

This makes the solver modular, reusable, and easy to extend.

---

### ✔ Backtracking Algorithm

The solver uses recursion to:

1. Find the next empty cell
2. Try digits 1–9
3. Validate each guess against Sudoku rules
4. Recursively attempt to solve the rest of the puzzle
5. Backtrack when a guess leads to a dead end

This guarantees a valid solution if one exists.

---

### ✔ Clean Board Printing

Zeros are displayed as `*` for readability, using:

* Conditional list comprehensions
* `" ".join()` for spacing
* A custom `__str__` override

---

## 🧠 Concepts Learned
This project strengthens my understanding of:

* Recursion & backtracking
* OOP structure and class design
* Using `__str__` for custom object printing
* Searching and validating on a 2D grid
* In-place modification of state
* Using the `walrus operator (:=)`

---
## 🚀 Future Improvements

* Add visual grid formatting
* Add GUI with Tkinter or Pygame
* Create a Sudoku generator
* Add difficulty ratings

---
## 📄 License

This project is free to use, modify, and learn from.