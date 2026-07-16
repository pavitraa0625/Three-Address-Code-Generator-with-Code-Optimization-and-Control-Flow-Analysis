# Three-Address Code Generator with Code Optimization and Control Flow Analysis

A web-based compiler design project that demonstrates the complete intermediate-code generation pipeline. The system converts source programs into Three-Address Code (TAC), applies classical compiler optimizations, constructs a Control Flow Graph (CFG), performs Live Variable Analysis, and visualizes every stage through an interactive web interface.

---

## Features

- Lexical Analysis (Token Generation)
- Recursive Descent Parser
- Abstract Syntax Tree (AST) Generation
- Three-Address Code (TAC) Generation
- Multiple Compiler Optimizations
- Basic Block Construction
- Control Flow Graph (CFG) Generation
- Live Variable Analysis
- Interactive Web Interface
- Error Detection with Meaningful Messages

---

## Compiler Pipeline

```
Source Code
      │
      ▼
Lexical Analysis
      │
      ▼
Syntax Analysis
      │
      ▼
AST Generation
      │
      ▼
TAC Generation
      │
      ▼
Code Optimization
      │
      ▼
Basic Block Construction
      │
      ▼
Control Flow Graph
      │
      ▼
Live Variable Analysis
      │
      ▼
Output Visualization
```

---

## Optimization Techniques

The compiler performs several classical optimization techniques:

- Constant Folding
- Constant Propagation
- Dead Code Elimination
- Common Subexpression Elimination
- Copy Propagation
- Algebraic Simplification
- Branch Simplification

---

## Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript (ES6)

### Backend

- Python
- Flask

### Libraries

- NetworkX
- Matplotlib

---

## Project Structure

```
Three-Address-Code-Generator/

├── lexer/
├── parser/
├── ast/
├── tac/
├── optimizer/
├── cfg/
├── dataflow/
├── templates/
├── static/
├── app.py
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Three-Address-Code-Generator.git

cd Three-Address-Code-Generator
```

Create a virtual environment

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Project

```bash
python app.py
```

Open your browser:

```
http://127.0.0.1:5000
```

---

## Supported Language Constructs

- Variable Assignments
- Arithmetic Expressions
- Unary Expressions
- if Statements
- if-else Statements
- while Loops
- Nested Expressions

---

## Output Generated

The web interface displays:

- Tokens
- Abstract Syntax Tree (AST)
- Three-Address Code (TAC)
- Optimized TAC
- Basic Blocks
- Control Flow Graph (CFG)
- Live Variable Analysis
- CFG Visualization

---

## Example

### Input

```c
a = b + c * 2;
```

### Generated TAC

```
t1 = c * 2
t2 = b + t1
a = t2
```

---

## Error Handling

The compiler detects and reports:

- Invalid tokens
- Unexpected characters
- Syntax errors
- Missing operands
- Unexpected end of input
- Invalid grammar structures

---

## Future Enhancements

- Loop Unrolling
- Loop Invariant Code Motion
- Strength Reduction
- Register Allocation
- Assembly Code Generation
- Interactive CFG Traversal
- Multi-language Support
- Improved Error Recovery
- NLP-based Compiler Explanation

---

## Learning Outcomes

This project demonstrates practical implementation of:

- Lexical Analysis
- Recursive Descent Parsing
- AST Construction
- Intermediate Code Generation
- Compiler Optimization
- Control Flow Analysis
- Data Flow Analysis
- Compiler Backend Design
- Flask Web Development

---

## Authors

- Sai Meghana
- K. Lakshmi Anvitha
- P. Pavitra

---

⭐ If you found this project helpful, consider giving it a star!
