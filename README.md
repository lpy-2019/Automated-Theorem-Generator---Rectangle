
# Automated Theorem Generator - Rectangle

**User Manual**

---

## System Requirements

- **Operating System**: Windows 10 or later
    
- **Memory**: Minimum 4 GB RAM (8 GB or more recommended)
    
- **Storage**: At least 100 MB of available space
    

---

## Program Overview

The **Automated Theorem Generator - Rectangle** is a tool based on the _Rectangular Standard Contradiction_.  
It automatically generates theorems from logical literals provided by the user.  
The program features a graphical user interface, making it simple to operate and suitable for research, application and teaching.

---

## Features

- **Literal Parsing**: Parses logical literals such as `p(a)` or `~q(b)`.
    
- **Enhanced Input Validation**: Comprehensive validation system with detailed error reporting:
  - Full-width character detection
  - Non-UTF encoding character detection
  - Parentheses matching verification
  - Predicate name format validation
  - Parameter format validation
  - Specific error messages for each type of validation failure
    
- **Input Validation**: Checks whether inputs follow syntax and logical rules.

- **Two Input Mode**: Supports file input and manual input.
    
- **Theorem Generation**: Produces of the input literals and generates theorems.
    
- **CNF Output**: Converts results into CNF (Conjunctive Normal Form) compliant with the TPTP format.
    
- **Export Theorem**: Allows exporting theorems to a specific text file.

---

## Input Rules

### Input Format

Literals must follow propositional logic and first-order logic syntax:

```
Predicate(term1,term2,...).
```

- Each literal per line (ends with . ). (e.g., p(a).)

- A predicate symbol is not allowed to appear twice or more, and complementary predicates are not allowed.

- Predicate/function/constant symbols must start with a lowercase letter or be 'single quoted'. (e.g., brother, plus, 'book', p1).
    
- Variable symbols must start with an uppercase letter. (e.g., X1, Y, D).
    
- Compound terms are supported (e.g., f(a,g(X,Y))).
    
- Only half-width characters are allowed in the input.

### Examples

```
p(a).
~q(b).
r(f(X)).
s(g(a),h(b,c)).
~t(f(g(X),Y),Z).
```

### Validation Rules

1. **No Identical Predicate Symbols**
    
    - Invalid: `p(a)` and `p(b)`
        
    - Valid: `p(a)` and `q(b)`
        
2. **No Complementary Predicate Symbols**
    
    - Invalid: `p(a)` and `~p(a)`
        
    - Valid: `p(a)` and `~q(b)`
        
3. **Functions with Consistent Arity**
    
    - Invalid: `f(a)` and `f(a, b)`
        
    - Valid: `f(a)` and `g(a, b)`
        
---

## How to Use

1. Select an **Input Method**:

	- Manual Input: Enter logical literals directly in the text box (one per line).
	
	```
    p(a).
	~q(b).
	r(f(X)).
	s(g(Y),Z).
    ```
	
	- File Input: Select a .txt file with pre-written logical literals from your files.
    
2. Click the **Generate Theorem** bullton to start generation.
	
	```
	cnf(clause_1, axiom, (~p(a)|~q(b)|r(f(X))|s(g(Y),Z) )).
	cnf(clause_2, axiom, (p(a)|q(b)|r(f(X))|s(g(Y),Z) )).
	cnf(clause_3, axiom, (~p(a)|q(b)|r(f(X))|s(g(Y),Z) )).
	cnf(clause_4, axiom, (p(a)|~q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_5, axiom, (~p(a)|~q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_6, axiom, (p(a)|q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_7, axiom, (~p(a)|q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_8, axiom, (p(a)|~q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_9, axiom, (~p(a)|~q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_10, axiom, (p(a)|q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_11, axiom, (~p(a)|q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_12, axiom, (p(a)|~q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_13, axiom, (~p(a)|~q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_14, axiom, (p(a)|q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_15, axiom, (~p(a)|q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_16, negated_conjecture, p(a)|~q(b)|r(f(X))|s(g(Y),Z) ).
	```
    
3. The generated results will be displayed in the output area below, and you can click **Export Result to File** to export them.
    
    
---

# Automated Theorem Generator - Rectangle

**User Manual**

---

## System Requirements

- **Operating System**: Windows 10 or later
    
- **Memory**: Minimum 4 GB RAM (8 GB or more recommended)
    
- **Storage**: At least 100 MB of available space
    

---

## Program Overview

The **Automated Theorem Generator - Rectangle** is a tool based on the _Rectangular Standard Contradiction_.  
It automatically generates theorems from logical literals provided by the user.  
The program features a graphical user interface, making it simple to operate and suitable for research, application and teaching.

---

## Features

- **Literal Parsing**: Parses logical literals such as `p(a)` or `~q(b)`.
    
- **Enhanced Input Validation**: Comprehensive validation system with detailed error reporting:
  - Full-width character detection
  - Non-UTF encoding character detection
  - Parentheses matching verification
  - Predicate name format validation
  - Parameter format validation
  - Specific error messages for each type of validation failure
    
- **Input Validation**: Checks whether inputs follow syntax and logical rules.

- **Two Input Mode**: Supports file input and manual input.
    
- **Theorem Generation**: Produces of the input literals and generates theorems.
    
- **CNF Output**: Converts results into CNF (Conjunctive Normal Form) compliant with the TPTP format.
    
- **Export Theorem**: Allows exporting theorems to a specific text file.

---

## Input Rules

### Input Format

Literals must follow propositional logic and first-order logic syntax:

```
Predicate(term1,term2,...).
```

- Each literal per line (ends with . ). (e.g., p(a).)

- A predicate symbol is not allowed to appear twice or more, and complementary predicates are not allowed.

- Predicate/function/constant symbols must start with a lowercase letter or be 'single quoted'. (e.g., brother, plus, 'book', p1).
    
- Variable symbols must start with an uppercase letter. (e.g., X1, Y, D).
    
- Compound terms are supported (e.g., f(a,g(X,Y))).
    
- Only half-width characters are allowed in the input.

### Examples

```
p(a).
~q(b).
r(f(X)).
s(g(a),h(b,c)).
~t(f(g(X),Y),Z).
```

### Validation Rules

1. **No Identical Predicate Symbols**
    
    - Invalid: `p(a)` and `p(b)`
        
    - Valid: `p(a)` and `q(b)`
        
2. **No Complementary Predicate Symbols**
    
    - Invalid: `p(a)` and `~p(a)`
        
    - Valid: `p(a)` and `~q(b)`
        
3. **Functions with Consistent Arity**
    
    - Invalid: `f(a)` and `f(a, b)`
        
    - Valid: `f(a)` and `g(a, b)`
        
---

## How to Use

1. Select an **Input Method**:

	- Manual Input: Enter logical literals directly in the text box (one per line).
	
	```
    p(a).
	~q(b).
	r(f(X)).
	s(g(Y),Z).
    ```
	
	- File Input: Select a .txt file with pre-written logical literals from your files.
    
2. Click the **Generate Theorem** bullton to start generation.
	
	```
	cnf(clause_1, axiom, (~p(a)|~q(b)|r(f(X))|s(g(Y),Z) )).
	cnf(clause_2, axiom, (p(a)|q(b)|r(f(X))|s(g(Y),Z) )).
	cnf(clause_3, axiom, (~p(a)|q(b)|r(f(X))|s(g(Y),Z) )).
	cnf(clause_4, axiom, (p(a)|~q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_5, axiom, (~p(a)|~q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_6, axiom, (p(a)|q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_7, axiom, (~p(a)|q(b)|~r(f(X))|s(g(Y),Z) )).
	cnf(clause_8, axiom, (p(a)|~q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_9, axiom, (~p(a)|~q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_10, axiom, (p(a)|q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_11, axiom, (~p(a)|q(b)|r(f(X))|~s(g(Y),Z) )).
	cnf(clause_12, axiom, (p(a)|~q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_13, axiom, (~p(a)|~q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_14, axiom, (p(a)|q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_15, axiom, (~p(a)|q(b)|~r(f(X))|~s(g(Y),Z) )).
	cnf(clause_16, negated_conjecture, p(a)|~q(b)|r(f(X))|s(g(Y),Z) ).
	```
    
3. The generated results will be displayed in the output area below, and you can click **Export Result to File** to export them.
    
    
---
