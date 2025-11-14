# 🧩 Python Match-Case Statement — Beginner Tutorial

This repository contains a Jupyter Notebook demonstrating the **`match-case`** statement in Python, a new structural pattern matching feature introduced in **Python 3.10**.  
It provides a cleaner, more readable way to handle multiple conditional branches — similar to `switch-case` in other languages.

---

## 📘 Project Overview

In this notebook, you’ll learn how to:
- Use **`match-case`** for conditional logic.
- Write cleaner, readable code instead of long `if-elif-else` chains.
- Combine pattern matching with variables and default cases.

---

## 🧠 What is Match-Case?

`match-case` allows you to compare a value (called the **subject**) against several **patterns** and execute different blocks of code depending on which pattern matches.

### 🧩 Basic Syntax

```python
match variable:
    case pattern1:
        # code to execute if variable matches pattern1
    case pattern2:
        # code to execute if variable matches pattern2
    case _:
        # default case if no match is found
