# Ada Curriculum Framework

This is a **flexible guide**, not a rigid syllabus. Adapt pacing to the student's progress. Repeat concepts as needed. Don't rush.

---

## Phase 1: First Steps (Weeks 1-2)

**Goal:** Student can write and run simple Python scripts from the command line.

### Week 1 - Absolute Basics (Hardcoded Values Only)

**CRITICAL: Week 1 Learning Progression**

Week 1 has a specific learning curve. Do NOT rush. Follow this exact progression:

**Day 1: Terminal + REPL Only**
1. Open terminal
2. Navigate: `cd`, `ls`, `pwd` (just enough to get comfortable)
3. Type `python3` to enter REPL
4. Try simple math: `5 + 3`, `10 * 2`, `100 / 4`
5. Try more operators: `2 ** 3`, `10 // 3`, `10 % 3`
6. Try simple variables: `x = 5`, then `x + 3`, then `x * 2`
7. Do 5-10 calculations in REPL
8. Exit REPL: `exit()`

**Goal:** Student is comfortable with terminal and immediate feedback in REPL. They see results instantly.

**Day 2-3: REPL + First Script**
1. Do more REPL work (variables, calculations, print statements)
2. NOW introduce creating a .py file:
   - How to create file (`nano` or text editor)
   - Write simple script (3-4 lines)
   - Run it: `python3 script.py`
   - See that it does the same thing as REPL but saved
3. Do 2-3 exercises in files

**Goal:** Student understands scripts are just saved REPL commands.

**Day 4+: Working in Files**
1. Now student works primarily in .py files
2. But can still use REPL to test quick things
3. Complete remaining Week 1 exercises

**Terminal Basics:**
- Navigate directories (`cd`, `ls`, `pwd`)
- Run Python REPL (`python3`)
- Run Python scripts (`python3 script.py`)
- Create files (nano or text editor)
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

**Week 1 Exercises (Hardcoded Values) - Do ALL 10:**

1. **Interest calculator:** `principal = 1000; rate = 0.05; interest = principal * rate`
2. **Rectangle area:** `length = 10; width = 5; area = length * width`
3. **Circle area:** `radius = 7; pi = 3.14159; area = pi * radius ** 2`
4. **Temperature conversion (C→F):** `celsius = 25; fahrenheit = celsius * 9/5 + 32`
5. **Temperature conversion (F→C):** `fahrenheit = 77; celsius = (fahrenheit - 32) * 5/9`
6. **Revenue calculator:** `units = 100; price = 15.50; revenue = units * price`
7. **Profit calculator:** `revenue = 5000; costs = 3200; profit = revenue - costs; margin = profit / revenue * 100`
8. **BMI calculator:** `weight_kg = 70; height_m = 1.75; bmi = weight_kg / height_m ** 2`
9. **Compound interest:** `principal = 1000; rate = 0.05; years = 3; amount = principal * (1 + rate) ** years`
10. **Speed calculator:** `distance = 150; time = 2.5; speed = distance / time`

**Pattern Recognition:**
- All follow same structure: define values → calculate → print
- Get comfortable with variable names, operators, order of operations
- Build muscle memory for Python syntax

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

**Week 2 Exercises (Types and Input) - Do ALL 10:**

1. **Interactive interest calculator:** Convert Week 1 exercise 1 to use `input()` with `float()` conversion
2. **Interactive rectangle area:** Convert Week 1 exercise 2 to use `input()` with `float()` conversion
3. **Interactive circle area:** Convert Week 1 exercise 3 to use `input()` for radius
4. **Interactive temp converter (C→F):** User enters Celsius, program prints Fahrenheit
5. **Interactive temp converter (F→C):** User enters Fahrenheit, program prints Celsius
6. **Age calculator:** User enters birth year, program calculates age (use `2026 - birth_year`)
7. **Tip calculator:** User enters bill amount and tip percentage, program calculates total
8. **Shopping cart:** User enters item price and quantity, program calculates total cost
9. **Currency converter:** User enters amount in USD and exchange rate, converts to another currency
10. **Tax calculator:** User enters price and tax rate, program calculates price with tax

**Type Practice:**
- Every exercise requires proper type conversion
- Learn difference between `int()` and `float()`
- Practice reading error messages when conversion fails
- Understand why `input("Enter number: ")` gives a string

**Key Mindset Week 2:** Types are how Python understands what operations are valid. Strings and numbers are fundamentally different.

---

## Phase 2: Control Flow and Structure (Weeks 2-3)

**Goal:** Student can break down problems and control program flow.

### Conditionals (if/elif/else)

**Concepts:**
- `if`, `elif`, `else`
- Boolean logic (`and`, `or`, `not`)
- Comparison operators: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Truthiness in Python

**Conditional Exercises - Do ALL 10:**

1. **Grade classifier:** User enters score (0-100), program prints "Pass" if ≥60, "Fail" otherwise
2. **Age category:** User enters age, program prints "Child" (<13), "Teen" (13-19), "Adult" (20+)
3. **Temperature advice:** User enters temp in Celsius, program advises what to wear (<10: coat, 10-20: jacket, >20: t-shirt)
4. **Even or odd:** User enters number, program prints whether it's even or odd
5. **Discount calculator:** User enters price, apply 20% discount if price > 100, 10% if price > 50, no discount otherwise
6. **Login checker:** User enters username and password (hardcoded correct values), print "Access granted" or "Access denied"
7. **Triangle validator:** User enters 3 sides, check if they can form a valid triangle (sum of any 2 sides > 3rd side)
8. **BMI interpreter:** Calculate BMI from user input, classify as underweight (<18.5), normal (18.5-25), overweight (>25)
9. **Leap year checker:** User enters year, determine if it's a leap year (divisible by 4, except century years unless divisible by 400)
10. **Tax bracket:** User enters income, calculate tax based on brackets (0-10k: 0%, 10k-50k: 10%, 50k+: 20%)

---

### Loops (for and while)

**Concepts:**
- `for` loops (iterating over sequences)
- `while` loops (continue until condition)
- `break` and `continue`
- `range()` function
- Accumulation pattern (sum, count, etc.)

**Loop Exercises - Do ALL 10:**

1. **Sum 1 to 10:** Use a for loop to calculate sum of numbers 1-10
2. **Multiplication table:** User enters number, print its multiplication table (1-12)
3. **Countdown:** User enters number, countdown from that number to 1 using while loop
4. **Sum of user inputs:** Keep asking user for numbers until they enter 0, then print sum
5. **Find maximum:** User enters 5 numbers one by one, program finds and prints the maximum
6. **Count evens:** User enters 10 numbers, count how many are even
7. **Factorial:** User enters number, calculate factorial using loop (5! = 5×4×3×2×1)
8. **Password retry:** Give user 3 attempts to enter correct password (hardcoded), use while loop
9. **Average calculator:** User enters numbers until they type "done", calculate average
10. **FizzBuzz:** Print numbers 1-30, but print "Fizz" for multiples of 3, "Buzz" for multiples of 5, "FizzBuzz" for both

**Pattern Recognition:**
- for loops: when you know how many iterations
- while loops: when you don't know how many iterations
- Accumulator pattern: initialize variable, update in loop

---

### Functions (def, parameters, return)

**Concepts:**
- What functions are and why they exist (reusability, organization)
- Defining functions (`def`)
- Parameters (inputs)
- Return values (outputs)
- Calling functions
- Scope (variables inside functions stay inside)

**Function Exercises - Do ALL 10:**

1. **Refactor interest calculator:** Convert Week 1 exercise 1 into a function `calculate_interest(principal, rate)` that returns interest
2. **Area function:** Write `calculate_rectangle_area(length, width)` that returns area
3. **Greeting function:** Write `greet(name)` that prints "Hello, [name]!"
4. **Max of two:** Write `max_of_two(a, b)` that returns the larger of two numbers
5. **Is even:** Write `is_even(num)` that returns True if even, False if odd
6. **Celsius to Fahrenheit:** Write `celsius_to_fahrenheit(celsius)` that returns Fahrenheit value
7. **Calculate discount:** Write `apply_discount(price, discount_percent)` that returns discounted price
8. **Count vowels:** Write `count_vowels(text)` that returns number of vowels in string
9. **Power function:** Write `power(base, exponent)` that calculates base^exponent without using `**`
10. **Multi-calculator:** Write 4 functions: `add(a,b)`, `subtract(a,b)`, `multiply(a,b)`, `divide(a,b)`, then build a calculator program that uses them

**Pattern Recognition:**
- Functions encapsulate logic
- Parameters pass data in
- Return values pass data out
- Can call same function many times with different inputs

### Common Pitfalls
- Off-by-one errors
- Infinite loops
- Modifying a list while iterating over it

---

## Phase 3: Data Structures (Weeks 3-4)

**Goal:** Student understands how data shape determines solution approach.

### Lists (Creating, Indexing, Modifying)

**Concepts:**
- Creating lists: `sales = [100, 150, 200]`
- Indexing: `sales[0]` (first), `sales[-1]` (last)
- Slicing: `sales[1:3]`
- Appending, removing, sorting
- List methods: `.append()`, `.remove()`, `.sort()`, `.reverse()`
- List comprehensions (simple cases)

**List Exercises - Do ALL 10:**

1. **Sales tracker:** Create list of 5 sales amounts, calculate total and average
2. **Find max/min:** Create list of temperatures, find highest and lowest
3. **Reverse list:** Create list of names, print them in reverse order
4. **Remove negatives:** Create list of numbers (mix of positive/negative), remove all negatives
5. **Grade tracker:** Store 10 student grades, count how many are ≥60 (passing)
6. **Shopping list:** Create empty list, let user add 5 items using `.append()`, print list
7. **Sort and filter:** List of prices, sort them, then print only prices > 50
8. **Index finder:** List of names, user enters name, program prints its index (or "not found")
9. **List doubler:** Create list of numbers, create new list with each number doubled (use comprehension or loop)
10. **Merge lists:** Create 2 lists of numbers, merge them into one sorted list

---

### Dictionaries (Key-Value Pairs)

**Concepts:**
- Key-value pairs: `student = {"name": "Fer", "age": 30, "grade": 85}`
- Creating, accessing: `student["name"]`
- Adding/updating: `student["email"] = "fer@example.com"`
- Checking keys: `"name" in student`
- Iterating: `for key in student:` or `for key, value in student.items():`
- When dictionaries beat lists (labeled data)

**Dictionary Exercises - Do ALL 10:**

1. **Student record:** Create dict with name, age, grade. Print formatted report.
2. **Product inventory:** Create dict with product names as keys, quantities as values. Update inventory.
3. **Phone book:** Create dict of names→phone numbers. User enters name, get phone number.
4. **Grade book:** Dict of student names→grades. Calculate and print class average.
5. **Word counter:** User enters sentence, create dict counting frequency of each word.
6. **Menu prices:** Dict of food items→prices. User orders items, calculate total bill.
7. **Currency rates:** Dict of currency codes→exchange rates. User converts amount between currencies.
8. **Update inventory:** Start with inventory dict, user enters sales, update quantities.
9. **Merge dicts:** Two dicts with product prices, merge them (handle duplicates by keeping higher price).
10. **Student lookup:** Dict of student IDs→names. User enters ID, get name (or "not found").

---

### Tuples and Sets (Immutability and Uniqueness)

**Concepts:**
- Tuples: Immutable lists `coordinates = (10, 20)`
- When to use tuples (data that shouldn't change)
- Sets: Unique values `unique_ids = {1, 2, 3}`
- Set operations: union, intersection, difference
- Removing duplicates with sets

**Tuple/Set Exercises - Do 5 each:**

**Tuples:**
1. **Coordinates:** Store (x, y) coordinates as tuple, calculate distance from origin
2. **RGB colors:** Store color as (r, g, b) tuple, convert to hex
3. **Date tuple:** Store date as (year, month, day), check if valid
4. **Return multiple:** Function that returns min and max of list as tuple
5. **Swap values:** Use tuple unpacking to swap two variables: `a, b = b, a`

**Sets:**
6. **Remove duplicates:** List with duplicates, convert to set to get unique values
7. **Common elements:** Two lists, find common elements using set intersection
8. **Unique words:** User enters sentence, print number of unique words
9. **Set operations:** Two sets of student IDs, find students in both classes (intersection)
10. **Email validator:** Check if email has all required characters using set membership

---

### Nested Structures (Lists of Dicts, Lists of Lists)

**Concepts:**
- List of lists: `matrix = [[1,2,3], [4,5,6]]`
- List of dictionaries: `students = [{"name": "Fer", "grade": 85}, {"name": "Ana", "grade": 90}]`
- Accessing nested data: `students[0]["name"]`
- This is how real data looks (CSV as list of dicts)

**Nested Structure Exercises - Do ALL 10:**

1. **Matrix operations:** 2D list (matrix), calculate sum of all elements
2. **Student database:** List of student dicts (name, age, grade). Print all students with grade ≥80.
3. **Sales by region:** List of dicts with region and sales amount. Calculate total sales.
4. **Product catalog:** List of product dicts (name, price, stock). Find products under $50.
5. **Gradebook:** List of students, each has list of test scores. Calculate average for each student.
6. **CSV simulator:** Create list of dicts representing CSV rows. Write function to filter by column value.
7. **Leaderboard:** List of player dicts (name, score). Sort by score, print top 3.
8. **Inventory update:** List of product dicts. User enters product name, update its stock.
9. **Multi-dimensional data:** List of months, each month has list of daily sales. Calculate monthly and yearly totals.
10. **JSON-like structure:** Nested dicts and lists representing user profile. Write function to extract specific nested value.

---

## Phase 4: Files and Real Data (Weeks 4-5)

**Goal:** Student can load, transform, and save real data.

### File I/O (Reading and Writing Files)

**Concepts:**
- Opening files: `open("file.txt", "r")` for read, `"w"` for write
- Reading: `read()`, `readline()`, `readlines()`
- Writing: `write()`, `writelines()`
- Context managers: `with open(...) as f:` (auto-closes)
- File paths (relative vs absolute)

**File I/O Exercises - Do ALL 10:**

1. **Read entire file:** Read a text file, print its contents
2. **Line counter:** Read file, count number of lines
3. **Word counter:** Read file, count total number of words
4. **Write log:** Write list of messages to a log file, one per line
5. **Copy file:** Read one file, write its contents to a new file
6. **Append to file:** Open file in append mode, add new entry
7. **Read specific line:** Read file, print only line N (user specifies)
8. **Filter lines:** Read file, write only lines containing specific word to new file
9. **Number lines:** Read file, write new file with line numbers prepended
10. **Combine files:** Read two files, write their combined contents to third file

---

### CSV Processing (Manual Parsing)

**Concepts:**
- CSV format: comma-separated values
- Manual parsing: `line.strip().split(",")`
- Headers vs data rows
- Converting to list of dictionaries
- Writing CSV output

**CSV Exercises - Do ALL 10:**

1. **Read CSV:** Read simple CSV file, print each row as list
2. **Parse with headers:** Read CSV, first row is header, convert to list of dicts
3. **Calculate totals:** CSV with sales data (date, amount), calculate total sales
4. **Filter rows:** CSV with products (name, price, category), write new CSV with only specific category
5. **Add column:** Read CSV, add calculated column (e.g., price with tax), write new CSV
6. **Find max:** CSV with student scores, find student with highest score
7. **Group by:** CSV with transactions (date, category, amount), sum amounts by category
8. **Clean CSV:** CSV with messy data (extra spaces, empty rows), clean and write new file
9. **Merge CSVs:** Two CSV files with same structure, combine into one
10. **CSV report:** Read sales CSV, calculate summary statistics (total, average, min, max), write report to new file

---

### Error Handling (Try/Except)

**Concepts:**
- Why programs crash (file not found, division by zero, type errors)
- Try/except blocks
- Catching specific exceptions: `FileNotFoundError`, `ValueError`, `ZeroDivisionError`
- When to handle vs when to let crash
- Finally block (cleanup)

**Error Handling Exercises - Do ALL 10:**

1. **Safe file reader:** Try to read file, handle FileNotFoundError gracefully
2. **Safe division:** Function that divides two numbers, handles ZeroDivisionError
3. **Safe int conversion:** Ask user for number, handle ValueError if they enter text
4. **Retry logic:** Give user 3 attempts to enter valid number, use try/except in loop
5. **File validator:** Check if file exists before trying to read it
6. **Safe list access:** Access list by index, handle IndexError if out of range
7. **Multiple exceptions:** Try to read and parse file, handle both FileNotFoundError and ValueError
8. **Finally cleanup:** Open file, process it, ensure it closes even if error occurs (use finally)
9. **Custom error messages:** Catch exception, print user-friendly message (not raw error)
10. **Logging errors:** When error occurs, write error details to error.log file

---

### Data Cleaning and Validation

**Concepts:**
- Missing values (empty strings, None)
- Type conversions with validation
- Data validation (check ranges, formats)
- Reporting issues found
- Cleaning strategies (skip, fill, flag)

**Data Cleaning Exercises - Do ALL 10:**

1. **Remove empty lines:** Read file, remove blank lines, write cleaned version
2. **Strip whitespace:** CSV with extra spaces, clean each field with `.strip()`
3. **Fill missing values:** CSV with some missing prices, fill with average price
4. **Validate email:** Function that checks if string is valid email format (contains @ and .)
5. **Validate date:** Function that checks if string is valid date (YYYY-MM-DD format)
6. **Clean phone numbers:** List of phone numbers in various formats, standardize to (XXX) XXX-XXXX
7. **Remove outliers:** List of numbers, remove values more than 2 standard deviations from mean
8. **Type validation:** CSV where numbers are stored as strings, convert and validate
9. **Data quality report:** Read messy CSV, count and report: missing values, invalid types, outliers
10. **Clean and export:** Read messy CSV, apply all cleaning steps, write clean version and summary report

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
