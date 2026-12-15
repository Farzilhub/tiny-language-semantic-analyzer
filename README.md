# Semantic Analyzer for TINY Language

A Python-based **Semantic Analyzer for TINY Language**, developed as a Compiler Design Project Based Learning (PBL) project at **Brainware University**.

## 📌 About the Project

The Semantic Analyzer checks whether a grammatically correct TINY program is also semantically meaningful.

It detects semantic errors such as:
- Undeclared variables
- Duplicate variable declarations
- Type mismatches
- Variables used before assignment
- Unused variables
- Division by zero

The project implements a variant of the TINY programming language with explicit `int` and `bool` declarations.

## ✨ Features

- Regular Expression-based Lexical Analysis
- Recursive Descent Parsing
- Abstract Syntax Tree (AST) Generation
- Symbol Table Construction
- Type Checking (`int` and `bool`)
- Detection of Undeclared Variables
- Detection of Redeclared Variables
- Use-Before-Assignment Warnings
- Unused Variable Warnings
- Division-by-Zero Detection
- Line-Numbered Error and Warning Messages
- Error Recovery to Avoid Cascading Errors

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main Programming Language |
| re | Regular Expression-based Lexical Analysis |
| argparse | Command-Line Arguments |
| unittest | Unit Testing |
| Compiler Design | Core Concepts |

**External Packages:** None (Python Standard Library only).

## 📚 Project Scope

The analyzer supports the following language constructs:

- Variable declarations
- Assignment statements
- Read and Write statements
- If-Then-Else statements
- Repeat-Until statements
- Arithmetic expressions
- Boolean expressions

## ⚙️ How It Works

The analyzer follows these steps:

1. **Lexical Analysis:** Converts source code into tokens using regular expressions.
2. **Syntax Analysis:** Checks grammar and generates an Abstract Syntax Tree.
3. **Symbol Table Construction:** Stores variable names, types and declaration information.
4. **Type Checking:** Checks whether expressions and assignments use compatible types.
5. **Flow Analysis:** Detects variables that may be used before assignment.
6. **Error Reporting:** Displays semantic errors and warnings with line numbers.

## 📂 Project Structure

```text
Semantic-Analyzer-for-TINY-Language/
│
├── tiny_semantic.py
├── test_tiny.py
├── samples/
│   ├── t1_factorial.tiny
│   ├── t2_nested.tiny
│   ├── t3_undeclared.tiny
│   ├── t4_types.tiny
│   ├── t5_decls.tiny
│   └── t6_mixed.tiny
│
└── README.md
```

## ▶️ How to Run the Project

**Step 1: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the Project Folder**

```bash
cd Semantic-Analyzer-for-TINY-Language
```

**Step 3: Run the Semantic Analyzer**

```bash
python tiny_semantic.py
```

**Step 4: Display the Symbol Table**

```bash
python tiny_semantic.py --symbols
```

**Step 5: Run Unit Tests**

```bash
python -m unittest test_tiny.py
```

## 🧪 Testing and Results

The project was tested using six TINY programs containing 13 deliberately introduced faults.

| Test Result | Outcome |
|---|---|
| Seeded faults detected | 13 out of 13 |
| False alarms on correct programs | 0 |
| Missed faults | 0 |
| Unit tests passed | 19 out of 19 |

The analyzer successfully detected all 13 seeded faults without producing false alarms on the two correct programs.

## ⚠️ Limitations

- Supports only `int` and `bool` data types.
- Uses a single global scope.
- Stops at the first syntax error.
- Does not generate intermediate or machine code.
- Does not support procedures, arrays or nested scopes.

## 🚀 Future Improvements

- Add support for more data types.
- Implement procedures and nested scopes.
- Improve syntax error recovery.
- Generate Three-Address Code.
- Develop a web interface or editor plugin.

## 🎓 Project Information

| Detail | Information |
|---|---|
| Project Title | Semantic Analyzer for TINY Language |
| Subject | Compiler Design (BTS50114) |
| University | Brainware University |
| Department | Computer Science & Engineering |
| Group | Group 13 |

## 👥 Team Members

- Kumkum Roy
- Prem Kumar
- Farzil Hai
- Pritam Ghosh

---

**Academic Project – Brainware University**

*Developed as part of the Compiler Design Project Based Learning (PBL).* 
