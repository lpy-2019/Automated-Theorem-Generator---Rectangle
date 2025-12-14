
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

- **Formula Parsing**: Parses logical closed formuals such as `![X]:p(X)`.
    
- **Enhanced Input Validation**: Comprehensive validation system with detailed error reporting:
  - Full-width character detection
  - Non-UTF encoding character detection
  - Parentheses matching verification
  - Predicate name format validation
  - Parameter format validation
  - Specific error messages for each type of validation failure
    
- **Input Validation**: Checks whether inputs follow syntax and logical rules.

- **Two Input Setting**: Supports file input and manual input.

- **Two Input Mode**: Supports literal input and formula input.
    
- **Theorem Generation**: Produces of the input literals and generates theorems.
    
- **Output**: 
  - For **Literal Mode**: Converts results into CNF (Conjunctive Normal Form) compliant with the TPTP format.
  - For **Formula Mode**: Converts results into FOF (First-Order Form) compliant with the TPTP format.
    
- **Export Theorem**: Allows exporting theorems to a specific text file.

2. Formula Mode

---

## Input Rules

### Input Format

1. **Literal Mode**

Literals must follow propositional logic and first-order logic syntax:

```
Predicate(term1,term2,...).
```

- A predicate symbol is not allowed to appear twice or more, and complementary predicates are not allowed.

- Predicate/function/constant symbols must start with a lowercase letter or be 'single quoted'. (e.g., brother, plus, 'book', p1).
    
- Variable symbols must start with an uppercase letter. (e.g., X1, Y, D).
    
- Compound terms are supported (e.g., f(a,g(X,Y))).
    
- Only half-width characters are allowed in the input.

**Literal Mode Examples**

```
p(a)
~q(b)
r(f(X))
s(g(a),h(b,c))
~t(f(g(X),Y),Z)
```

2. **Formula Mode**

Formula must follow TPTP fof (first-order form) format, supporting the following elements:

**Atomic Formulas**

```
p(a) # Predicate p with parameter a
q(a, b) # Predicate q with parameters a and b
r(f(a), g(b)) # Predicate r with function term parameters
```

**Logical Connectives**

```
~p(a) # Negation
(p(a)&q(b)) # Conjunction (AND)
(p(a)|q(b)) # Disjunction (OR)
(p(a)=>q(b)) # Implication
(p(a)<=>q(b)) # Biconditional
```

**Quantifiers**

```
![X]: p(X) # Universal quantifier: for all X, p(X) holds
?[Y]: q(Y) # Existential quantifier: there exists Y such that q(Y) holds
![X,Y]: (p(X) & q(Y)) # Multiple variable quantifiers
```

**Compound Formulas**

```
![X]: (p(X) => q(X)) # Quantifier combined with implication
~(![X]: (p(X) => q(X))) # Negation combined with quantifier
(p(a) & q(b)) => r(c) # Conjunction combined with implication
```

- Use semicolon ; to separate multiple formulas
- Variable names in formulas must start with uppercase letters (e.g., X, Y, Z)
- Constant names and function names must start with lowercase letters (e.g., a, b, f, g) or be 'single quoted'. (e.g., 'book').
- Predicate names must start with lowercase letters (e.g., p, q, r) or be 'single quoted'. (e.g., 'parent').
- Use parentheses () to indicate formula precedence.
- Use square brackets [] to indicate quantifier variable lists.
- Only half-width characters are allowed.
- The input first-order closed formulas should be satisfiable.
- Among all input first-order closed formulas, there should not be complementary or duplicate first-order closed formulas.
- In the any first-order closed formula, there should no complementary predicate symbols.

**Formula Mode Examples**

```
p(a)
![Y]: q(Y) => r(Y)
?[Z]: s(Z) | t(Z)
```

### Validation Rules

**Literal Mode Specific Validation Rules**

	1. **No Identical Predicate Symbols**
		
		- Invalid: `p(a)` and `p(b)`
			
		- Valid: `p(a)` and `q(b)`
        
	2. **No Complementary Predicate Symbols**
		
		- Invalid: `p(a)` and `~p(a)`
			
		- Valid: `p(a)` and `~q(b)`
			
	3. **Functions with Consistent Arity**
		
		- Invalid: `f(a)` and `f(a, b)`
			
		- Valid: `f(a)` and `g(a, b)`
		
**Formula Mode Specific Validation Rules**

	1. **Variables must be properly bound**
		- Invalid: p(X) & q(Y) (if X, Y are not bound by quantifiers)

		- Valid: ![X,Y]: (p(X) & q(Y))

	2. **Parentheses Matching**
		- Invalid: ![X]: p(X

		- Valid: ![X]: p(X)

	3. **Correct Quantifier Syntax**
		- Invalid: !X: p(X)

		- Valid: ![X]: p(X)
        
---

## How to Use

1. Select an **Input Modes**: Select **Literal Mode** or **Formula Mode**

2. Select an **Input Settings**:

	- Manual Input: Enter logical literals directly in the text box (one per line).
	
	For Literal Mode, the text box is called **Literal Input**:
	
	```
    p(a)
	~q(b)
	r(f(X))
	s(g(Y),Z)
    ```
	
	For Formula Mode, the text box is called **Formula Input**:
	
	```
	~(?[D,W1]: (~p1(D,W1) | q2(D,g)))
	~(?[D]: p6(e,D))
	(![D]: (p3(D,o) => q8(D,a)))
	```
	
	- File Input: Select a .txt file with pre-written logical literals from your files.
    
2. Click the **Generate Theorem** bullton to start generation.

	- For Literal Mode:
	
	```
	cnf(clause_1, axiom, (p(a) | ~(q(b)) | r(f(X)) | s(g(Y),Z))).
	cnf(clause_2, axiom, (~(p(a)) | ~(q(b)) | r(f(X)) | s(g(Y),Z))).
	cnf(clause_3, axiom, (p(a) | q(b) | r(f(X)) | s(g(Y),Z))).
	cnf(clause_4, axiom, (~(p(a)) | q(b) | r(f(X)) | s(g(Y),Z))).
	cnf(clause_5, axiom, (p(a) | ~(q(b)) | ~(r(f(X))) | s(g(Y),Z))).
	cnf(clause_6, axiom, (~(p(a)) | ~(q(b)) | ~(r(f(X))) | s(g(Y),Z))).
	cnf(clause_7, axiom, (p(a) | q(b) | ~(r(f(X))) | s(g(Y),Z))).
	cnf(clause_8, axiom, (~(p(a)) | q(b) | ~(r(f(X))) | s(g(Y),Z))).
	cnf(clause_9, axiom, (p(a) | ~(q(b)) | r(f(X)) | ~(s(g(Y),Z)))).
	cnf(clause_10, axiom, (~(p(a)) | ~(q(b)) | r(f(X)) | ~(s(g(Y),Z)))).
	cnf(clause_11, axiom, (p(a) | q(b) | r(f(X)) | ~(s(g(Y),Z)))).
	cnf(clause_12, axiom, (~(p(a)) | q(b) | r(f(X)) | ~(s(g(Y),Z)))).
	cnf(clause_13, axiom, (p(a) | ~(q(b)) | ~(r(f(X))) | ~(s(g(Y),Z)))).
	cnf(clause_14, axiom, (~(p(a)) | ~(q(b)) | ~(r(f(X))) | ~(s(g(Y),Z)))).
	cnf(clause_15, axiom, (p(a) | q(b) | ~(r(f(X))) | ~(s(g(Y),Z)))).
	cnf(clause_16, negated_conjecture, (~(p(a)) | q(b) | ~(r(f(X))) | ~(s(g(Y),Z)))).
	```
	
	- For Formula Mode:
	
	```
	fof(clause_1, axiom, (~((?[D,W1]: (~p1(D,W1) | q2(D,g)))) | ~((?[D]: p6(e,D))) | (![D]: (p3(D,o) => q8(D,a))))).
	fof(clause_2, axiom, ((?[D,W1]: (~p1(D,W1) | q2(D,g))) | ~((?[D]: p6(e,D))) | (![D]: (p3(D,o) => q8(D,a))))).
	fof(clause_3, axiom, (~((?[D,W1]: (~p1(D,W1) | q2(D,g)))) | (?[D]: p6(e,D)) | (![D]: (p3(D,o) => q8(D,a))))).
	fof(clause_4, axiom, ((?[D,W1]: (~p1(D,W1) | q2(D,g))) | (?[D]: p6(e,D)) | (![D]: (p3(D,o) => q8(D,a))))).
	fof(clause_5, axiom, (~((?[D,W1]: (~p1(D,W1) | q2(D,g)))) | ~((?[D]: p6(e,D))) | ~((![D]: (p3(D,o) => q8(D,a)))))).
	fof(clause_6, axiom, ((?[D,W1]: (~p1(D,W1) | q2(D,g))) | ~((?[D]: p6(e,D))) | ~((![D]: (p3(D,o) => q8(D,a)))))).
	fof(clause_7, axiom, (~((?[D,W1]: (~p1(D,W1) | q2(D,g)))) | (?[D]: p6(e,D)) | ~((![D]: (p3(D,o) => q8(D,a)))))).
	fof(clause_8, negated_conjecture, ((?[D,W1]: (~p1(D,W1) | q2(D,g))) | (?[D]: p6(e,D)) | ~((![D]: (p3(D,o) => q8(D,a)))))).
	```
    
3. The generated results will be displayed in the output area below, and you can click **Export Result to File** to export them.
    
**Automatic Generation**

- Literals
	- In "Literal Mode", click the "Automated Literal Generator" button.
	- Use the "Literals Count" selector to specify the number of literals to generate (1-500).
	- The program will automatically fill the input area, including:
		- Unique predicate names
		- Following correct syntax rules
		- Including random variables (X, Y, Z, etc.) and constants (a, b, c, etc.)
		- Random negation assignments
		- Passing all validation rules

- Formulas
	- In "Formula Mode", click the "Automated Formula Generator" button.
	- Use the "Formulas Count" selector to specify the number of formulas to generate (1-500).
	- The program will automatically fill the input area, including:
		- Random atomic formulas or quantified formulas
		- Including random variables, constants, and function terms
		- Passing all validation rules
	
---
