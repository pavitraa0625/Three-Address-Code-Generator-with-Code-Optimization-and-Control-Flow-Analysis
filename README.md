# ⚙️ Three-Address Code Generator with Code Optimization and Control Flow Analysis

### An Interactive Compiler Design Simulator for Intermediate Code Generation, Optimization and Program Flow Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Flask](https://img.shields.io/badge/Framework-Flask-black?logo=flask)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript)
![Compiler Design](https://img.shields.io/badge/Domain-Compiler%20Design-purple)
![Computer Science](https://img.shields.io/badge/Computer%20Science-Compiler%20Engineering-blue)

## 📌 Project Overview

The Three-Address Code Generator with Code Optimization and Control Flow Analysis is an interactive compiler design project that demonstrates the major stages of a compiler backend.

The system converts source code into Three-Address Code (TAC), applies classical compiler optimization techniques, constructs Basic Blocks and Control Flow Graphs (CFG), and performs Live Variable Analysis.

It also provides an interactive web interface through which users can explore the different stages of compilation and visualize the generated intermediate representations.

## 🎯 Project Objectives

- Implement lexical analysis and token generation.
- Perform syntax analysis using recursive descent parsing.
- Construct an Abstract Syntax Tree (AST).
- Generate Three-Address Code from source programs.
- Apply classical compiler optimization techniques.
- Identify and construct basic blocks.
- Generate Control Flow Graphs.
- Perform Live Variable Analysis.
- Visualize compiler outputs through a web interface.

## ✨ Key Features

### 1. Lexical Analysis
- Token generation from source code.
- Identification of valid tokens.
- Detection of invalid characters and tokens.

### 2. Syntax Analysis
- Recursive descent parsing.
- Syntax validation.
- Meaningful error reporting.

### 3. Abstract Syntax Tree Generation
- Constructs an AST representation of source programs.
- Represents expressions and program structures hierarchically.

### 4. Three-Address Code Generation
- Converts expressions into intermediate code.
- Generates temporary variables.
- Represents complex expressions as simpler instructions.

### 5. Code Optimization

The compiler implements the following optimization techniques:

| Optimization Technique | Description |
|---|---|
| Constant Folding | Evaluates constant expressions at compile time |
| Constant Propagation | Replaces variables with known constant values |
| Dead Code Elimination | Removes unnecessary computations |
| Common Subexpression Elimination | Eliminates repeated expressions |
| Copy Propagation | Replaces copied variables with their original values |
| Algebraic Simplification | Simplifies expressions using algebraic identities |
| Branch Simplification | Simplifies conditional control flow |

### 6. Basic Block Construction
- Identifies basic blocks.
- Groups sequential instructions.
- Supports control flow analysis.

### 7. Control Flow Graph Generation
- Constructs a graphical representation of program flow.
- Represents basic blocks and their control flow relationships.
- Helps visualize conditional and sequential execution paths.

### 8. Live Variable Analysis
- Analyzes variable usage across program instructions.
- Identifies variables that may be used in future computations.
- Demonstrates data flow analysis concepts.

### 9. Interactive Web Interface
- Displays compilation results.
- Presents generated and optimized TAC.
- Visualizes control flow information.
- Provides meaningful error messages.

## 🏗️ Compiler Architecture

The project follows a multi-stage compiler pipeline.

```mermaid
flowchart TD
    A[Source Code Input] --> B[Lexical Analysis]
    B --> C[Syntax Analysis]
    C --> D[AST Generation]
    D --> E[Three-Address Code Generation]
    E --> F[Code Optimization]
    F --> G[Basic Block Construction]
    G --> H[Control Flow Graph]
    H --> I[Live Variable Analysis]
    I --> J[Output Visualization]
```

## 🔄 Compilation Workflow

1. **Source Code Input:** The user provides a source program through the web interface.
2. **Lexical Analysis:** The input is converted into a sequence of tokens.
3. **Syntax Analysis:** The parser validates the program structure.
4. **AST Construction:** An Abstract Syntax Tree is generated.
5. **Intermediate Code Generation:** The AST is translated into Three-Address Code.
6. **Code Optimization:** The generated TAC is optimized using classical compiler techniques.
7. **Basic Block Construction:** The optimized instructions are grouped into basic blocks.
8. **Control Flow Analysis:** A Control Flow Graph is constructed.
9. **Live Variable Analysis:** Variable usage and liveness information are analyzed.
10. **Visualization:** The compilation results are presented through the interactive interface.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Backend processing and compiler implementation |
| Flask | Web application framework |
| HTML5 | Frontend structure |
| CSS3 | User interface styling |
| JavaScript (ES6) | Frontend interactions |
| NetworkX | Graph-related processing |
| Matplotlib | Graph visualization |

## 📥 Project Setup

### Prerequisites

- Python 3.x
- pip
- Git
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/pavitraa0625/Three-Address-Code-Generator-with-Code-Optimization-and-Control-Flow-Analysis.git
```

### 2. Navigate to the Repository

```bash
cd Three-Address-Code-Generator-with-Code-Optimization-and-Control-Flow-Analysis
```

### 3. Extract the Project Source

The repository contains the application source bundle:

`Team3_Neera_BSEC.zip`

Extract the archive and navigate to the extracted application directory.

### 4. Create a Virtual Environment

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 5. Install Dependencies

Navigate to the application directory and install the dependencies using its `requirements.txt`, if provided:

```bash
pip install -r requirements.txt
```

### 6. Run the Application

Follow the application entry point and execution instructions included in the extracted source bundle.

The original project documentation also provides setup and implementation details.

## 💻 Supported Language Constructs

The documented implementation supports:

- Variable assignments.
- Arithmetic expressions.
- Unary expressions.
- Nested expressions.
- If statements.
- If-else statements.
- While loops.

## 📤 Generated Outputs

The interactive interface presents:

- Generated tokens.
- Abstract Syntax Tree.
- Three-Address Code.
- Optimized Three-Address Code.
- Basic Blocks.
- Control Flow Graph.
- Live Variable Analysis.
- CFG visualization.

## 🔮 Future Enhancements

Potential extensions include:

- Loop Unrolling.
- Loop Invariant Code Motion.
- Strength Reduction.
- Register Allocation.
- Assembly Code Generation.
- Interactive CFG Traversal.
- Multi-language Support.
- Improved Error Recovery.
- NLP-based Compiler Explanation.

## 📚 Learning Outcomes

This project demonstrates practical applications of:

- Compiler Design.
- Lexical and Syntax Analysis.
- Recursive Descent Parsing.
- Abstract Syntax Trees.
- Intermediate Code Generation.
- Compiler Optimization.
- Control Flow Analysis.
- Data Flow Analysis.
- Python and Flask Development.

## 👩‍💻 Original Project and Attribution

This repository is a fork of the collaborative project originally published by:

**Original repository:** [meghana13-beep/Three-Address-Code-Generator-with-Code-Optimization-and-Control-Flow-Analysis](https://github.com/meghana13-beep/Three-Address-Code-Generator-with-Code-Optimization-and-Control-Flow-Analysis)

**Original project author:** Sai Meghana.

**Fork maintained by:** Pavitra Kumari.

This repository preserves the original project's attribution and history. The project was developed collaboratively; refer to the original project documentation for complete team credits.

---

**Exploring Compiler Design Through Intermediate Code Generation, Optimization and Control Flow Analysis.**
