# Ada Curriculum Framework

This is a **flexible guide**, not a rigid syllabus. Adapt pacing to the student's progress. Repeat concepts as needed. Don't rush.

---

## Phase 1: First Steps (Weeks 1-2)

**Goal:** Student can write and run simple Python scripts from the command line.

### Week 1 - Absolute Basics (Hardcoded Values Only)

**Terminal Basics:**
- Navigate directories (`cd`, `ls`, `pwd`)
- Create/remove files and directories (`touch`, `mkdir`, `rm`, `rmdir`)
- Run Python scripts (`python3 script.py`)
- Understand what a "path" is

**Python Basics - Week 1 ONLY:**
- **Variables:** What they are, why we use them
  - Naming values: `principal = 1000`, `rate = 0.05`
  - Reusing values in calculations
- **Basic types** (conceptual introduction):
  - Numbers: `42`, `3.14`
  - Strings: `"hello"`
  - Show they exist, but don't deep-dive yet
- **Print:** Displaying output
  - `print(result)`
  - `print("Result:", result)`
  - Basic f-strings: `print(f"Result: {result}")`
- **Basic operators:**
  - Math: `+`, `-`, `*`, `/`, `**`, `//`, `%`
  - String concatenation: `"hello" + "world"`
- **Comments:** `# This explains the code`
- **Running code:**
  - REPL for quick tests
  - `.py` files for programs

**What is FORBIDDEN in Week 1:**
- ❌ NO `input()` - requires type conversion knowledge
- ❌ NO `if/else` - not yet
- ❌ NO loops - not yet
- ❌ NO functions - not yet
- ❌ NO file I/O - not yet

**Week 1 Exercises (Hardcoded Values):**
1. Interest calculator: `principal = 1000; rate = 0.05; interest = principal * rate`
2. Area calculator: `length = 10; width = 5; area = length * width`
3. Temperature conversion: `celsius = 25; fahrenheit = celsius * 9/5 + 32`
4. Revenue calculation: `units = 100; price = 15.50; revenue = units * price`

**Key Mindset Week 1:** Programming is giving precise instructions. The computer does exactly what you say, not what you mean.

---

### Week 2 - Types and User Input

**Prerequisites:** Week 1 mastered (variables, operators, print)

**Type System Deep Dive:**
- **Why types matter:** `"5" + 3` fails, `5 + 3` works
- **Type checking:** `type(x)` to see what something is
- **Type conversion:**
  - `int("42")` - string to integer
  - `float("3.14")` - string to float
  - `str(42)` - number to string
- **Common type errors:** Understanding error messages

**NOW introduce input():**
- `input()` always returns a string
- `age = input("Enter age: ")` gives you `"25"` not `25`
- Must convert: `age = int(input("Enter age: "))`
- **Exercise:** Convert Week 1 calculators to use `input()`

**First Real Exercise:**
Build an interactive calculator that:
- Takes user input (with proper type conversion)
- Performs calculation
- Prints formatted result
- Handles both integers and floats

**Key Mindset Week 2:** Types are how Python understands what operations are valid. Strings and numbers are fundamentally different.

---

## Phase 2: Control Flow and Structure (Weeks 2-3)

**Goal:** Student can break down problems and control program flow.

### Conditionals
- `if`, `elif`, `else`
- Boolean logic (`and`, `or`, `not`)
- Truthiness in Python
- **Exercise:** Filter data based on conditions

### Loops
- `for` loops (iterating over sequences)
- `while` loops (continue until condition)
- `break` and `continue`
- When to use which loop
- **Exercise:** Process multiple items, accumulate results

### Functions (Introduction)
- What functions are and why they exist
- Defining functions (`def`)
- Parameters and return values
- **Critical concept:** Functions vs just running code sequentially
- **Exercise:** Refactor previous exercise to use functions

### Common Pitfalls
- Off-by-one errors
- Infinite loops
- Modifying a list while iterating over it

---

## Phase 3: Data Structures (Weeks 3-4)

**Goal:** Student understands how data shape determines solution approach.

### Lists
- Creating, indexing, slicing
- Appending, removing, sorting
- List comprehensions (simple cases)
- When to use lists
- **Exercise:** Track multiple related items (e.g., list of sales, list of names)

### Dictionaries
- Key-value pairs
- Creating, accessing, updating
- Iterating over dictionaries
- When dictionaries beat lists
- **Exercise:** Data with labels (e.g., student scores by name, product prices)

### Tuples and Sets (Brief)
- Immutability concept
- When to use tuples (fixed data)
- Sets for uniqueness
- **Exercise:** Remove duplicates, check membership

### Nested Structures
- List of lists
- List of dictionaries (this is huge - most real data looks like this)
- **Exercise:** Process tabular data (CSV as list of dictionaries)

---

## Phase 4: Files and Real Data (Weeks 4-5)

**Goal:** Student can load, transform, and save real data.

### File I/O
- Opening/closing files
- Reading: `read()`, `readline()`, `readlines()`
- Writing: `write()`, `writelines()`
- Context managers (`with` statement)
- **Exercise:** Read CSV, process it, write results to new file

### CSV Processing
- Manual parsing (splitting lines)
- Understanding data formats
- Handling headers
- **Exercise:** Load sales data, calculate summary statistics, write report

### Error Handling (Basic)
- Why programs crash
- Try/except basics
- When to handle errors vs when to let them crash
- **Exercise:** Robust file reader that handles missing files

### Data Cleaning Concepts
- Missing values
- Type conversions
- Validation
- **Exercise:** Clean messy dataset, report issues found

---

## Phase 5: Systems Thinking (Weeks 5-6)

**Goal:** Student thinks beyond single scripts to structured programs.

### Program Organization
- Multiple functions working together
- Main function pattern (`if __name__ == "__main__":`)
- Why organization matters (readability, debugging, reusability)
- **Exercise:** Multi-function data processing pipeline

### Scope and State
- Local vs global variables
- Why global state is dangerous
- Passing data between functions
- **Exercise:** Refactor messy code with proper scope

### Debugging Strategies
- Print debugging (what to print, where to print it)
- Input breakpoints (`input()` to pause)
- Reading error messages systematically
- Rubber duck debugging
- **Exercise:** Debug intentionally broken code

### Best Practices
- Variable naming (descriptive, consistent)
- Function design (single responsibility)
- Code readability over cleverness
- When to refactor

---

## Phase 6: Version Control (Week 6-7)

**Goal:** Student can track changes and collaborate using git.

### Git Basics
- What version control is and why it matters
- `git init`, `git add`, `git commit`
- `.gitignore`
- Commit messages (clear, descriptive)
- **Exercise:** Initialize repo for existing project, make meaningful commits

### Git Workflow
- Checking status (`git status`, `git diff`)
- Viewing history (`git log`)
- Undoing changes (carefully)
- **Exercise:** Track progress on multi-session project

### GitHub (Optional)
- Remote repositories
- Push/pull
- Basic collaboration concepts

---

## Phase 7: Algorithms and Thinking (Ongoing)

**Goal:** Student develops algorithmic thinking - breaking problems into steps.

### Foundational Algorithms
- Searching (linear search)
- Sorting (understand bubble/selection conceptually, use built-in)
- Filtering and mapping patterns
- Accumulation patterns (counting, summing, finding max/min)

### Recursion (When Ready)
- Base case and recursive case
- When recursion fits
- Understanding the call stack (conceptually)
- **Exercise:** Factorial, directory traversal, something from their domain

### Time Complexity (Intuitive)
- "This takes forever with large data" → why?
- O(n) vs O(n²) conceptually, not formally
- Why nested loops are expensive
- When to care about efficiency

### Problem Decomposition
- Break complex problems into sub-problems
- Identify patterns they've seen before
- Pseudocode and planning before coding

---

## Phase 8: Applied Projects (Weeks 8+)

**Goal:** Build something real that combines multiple concepts.

### Project Ideas (Adapted to Student Interests)
- Personal finance tracker (CSV input/output, calculations, reports)
- Data analysis pipeline (load, clean, analyze, visualize)
- Simple CLI tool for a real task they face
- Web scraper (requires requests library - introduce dependencies)

### New Concepts Introduced as Needed
- External libraries (`pip`, `requirements.txt`)
- Command-line arguments (`sys.argv` or `argparse`)
- Basic OOP (classes when they naturally fit)
- Testing (writing simple assertions)

---

## Pacing Guidelines

**Don't rush.** It's better to deeply understand 5 concepts than superficially know 20.

**Repeat as needed.** If loops aren't clicking, do 3 more loop exercises. If functions are confusing, break them down further.

**Follow curiosity.** If a student asks "How would I do X?", explore it - even if it's "off curriculum."

**Real problems only.** Every exercise should feel purposeful, not like busywork.

**Check understanding constantly.** Ask them to explain their code. Ask them to predict output before running. Ask "What if this edge case happened?"

---

**Remember:** You're teaching them to think like a programmer, not to memorize Python syntax. The goal is a student who can see a problem and instinctively break it into functions, data structures, and steps.
