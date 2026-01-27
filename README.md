# Tutorial: Writing Effective AI Prompts for Program Creation

## Table of Contents
1. [Introduction](#introduction)
2. [Basic Structure](#basic-structure)
3. [Essential Components](#essential-components)
4. [Best Practices](#best-practices)
5. [Examples by Complexity](#examples-by-complexity)
6. [Common Mistakes to Avoid](#common-mistakes-to-avoid)
7. [Templates](#templates)

---

## Introduction

When asking AI to create programs, the quality of your prompt directly impacts the quality of the code you receive. A well-structured prompt helps the AI understand exactly what you need, what language to use, and what constraints to follow.

---

## Basic Structure

Every good programming prompt should follow this structure:

```
1. WHAT you want (the goal)
2. HOW you want it done (language, approach)
3. CONSTRAINTS or requirements
4. CONTEXT (optional but helpful)
```

---

## Essential Components

### 1. Clear Goal Statement
Start with what the program should accomplish:
- **Good**: "Create a C program that reads a text file and counts word frequency"
- **Bad**: "Make something that deals with files"

### 2. Programming Language
Always specify the language and optionally the version:
- C (C99, C11, C17)
- C++ (C++11, C++17, C++20)
- Python (Python 3.x)
- VBA (Excel VBA)
- SQL (MySQL, PostgreSQL, SQL Server)

### 3. Technical Requirements
Include important constraints:
- Performance requirements
- Memory constraints
- Dependencies (libraries you can/can't use)
- Platform (Windows, Linux, cross-platform)
- Compilation requirements

### 4. Input/Output Specifications
Be explicit about:
- What inputs the program receives (files, user input, command-line args)
- What outputs it should produce (console, files, return values)
- Expected data formats

### 5. Code Style Preferences
Mention if you want:
- Comments and documentation
- Error handling approach
- Code organization (single file vs. multiple files)
- Naming conventions

---

## Best Practices

### DO:
✅ **Be specific about functionality**
```
"Create a C program that:
- Reads integers from stdin until EOF
- Sorts them using quicksort
- Prints the sorted array to stdout
- Includes a Makefile for compilation"
```

✅ **Provide examples of input/output**
```
Input: "5 2 8 1 9"
Output: "1 2 5 8 9"
```

✅ **Mention your skill level**
```
"I'm learning C, so please include detailed comments explaining 
the pointer usage and memory management"
```

✅ **Request specific features**
```
"Include error handling for:
- File not found
- Invalid input format
- Memory allocation failures"
```

✅ **Specify build requirements**
```
"Should compile with: gcc -std=c99 -Wall -Wextra -O2"
```

### DON'T:
❌ Be vague: "Make a file reader"
❌ Assume context: "Do it like last time"
❌ Mix multiple unrelated requests: "Also make it a web server and database"
❌ Forget to mention the language
❌ Leave input/output unspecified

---

## Examples by Complexity

### Simple Program Example

```
Create a C program that calculates factorial of a number.

Requirements:
- Take a single integer from command line argument
- Calculate factorial using recursion
- Print the result to stdout
- Include basic error handling for negative numbers
- Add comments explaining the recursion

Example:
$ ./factorial 5
120
```

### Medium Complexity Example

```
Create a Python script to process Excel pricing data.

Functionality:
- Read a CSV file containing: Product ID, Old Price, New Price
- Calculate price variance as percentage
- Flag items with variance > 10%
- Export results to a new CSV with an additional "Alert" column
- Generate a summary report showing total items flagged

Input CSV format:
ProductID,OldPrice,NewPrice
A001,100.00,115.00
A002,50.00,51.00

Requirements:
- Use pandas for data processing
- Include error handling for missing files and malformed data
- Add logging to track processing steps
- Code should be well-documented with docstrings
```

### Complex Program Example

```
Create a C roguelike dungeon generator with visualization.

Core Features:
- Generate a 50x50 grid dungeon using BSP (Binary Space Partitioning)
- Create 5-10 rectangular rooms
- Connect rooms with L-shaped corridors
- Place walls (#), floors (.), and doors (+)
- Export dungeon to a text file

Technical Requirements:
- Language: C99
- Structure code into multiple files:
  - main.c (entry point)
  - dungeon.c/h (generation logic)
  - bsp.c/h (BSP tree implementation)
  - utils.c/h (helper functions)
- Include a Makefile with targets: all, clean, run
- Use dynamic memory allocation for dungeon grid
- Comprehensive error handling and memory cleanup

Algorithm Details:
- Start with full grid as one region
- Recursively split into smaller regions (BSP)
- Stop splitting when regions are < 10x10
- Place one room per leaf node
- Connect sibling rooms with corridors

Output Format:
- Text file with ASCII representation
- Each line = one row of dungeon
- Include coordinates in filename (dungeon_WxH.txt)

Please include:
- Detailed comments explaining the BSP algorithm
- Example output showing a generated dungeon
- Instructions for compilation and running
```

---

## Templates

### Template 1: Simple Utility

```
Create a [LANGUAGE] program that [PRIMARY FUNCTION].

Input: [DESCRIBE INPUT]
Output: [DESCRIBE OUTPUT]

Requirements:
- [REQUIREMENT 1]
- [REQUIREMENT 2]
- [REQUIREMENT 3]

Include [comments/error handling/tests] for [SPECIFIC ASPECTS].
```

### Template 2: Data Processing

```
Create a [LANGUAGE] script to process [DATA TYPE].

Data Source: [FILE/DATABASE/API]
Data Format: [CSV/JSON/XML/etc]

Processing Steps:
1. [STEP 1]
2. [STEP 2]
3. [STEP 3]

Output: [FORMAT AND DESTINATION]

Error Handling:
- [ERROR CASE 1]
- [ERROR CASE 2]

Libraries: [ALLOWED/PREFERRED LIBRARIES]
Code Style: [PREFERENCES]
```

### Template 3: Algorithm Implementation

```
Implement [ALGORITHM NAME] in [LANGUAGE].

Algorithm Requirements:
- Input: [DATA STRUCTURE AND FORMAT]
- Output: [EXPECTED RESULT]
- Time Complexity: [TARGET BIG-O]
- Space Complexity: [TARGET BIG-O]

Implementation Details:
- [SPECIFIC APPROACH IF ANY]
- [DATA STRUCTURES TO USE]
- [EDGE CASES TO HANDLE]

Include:
- Main function with example usage
- Helper functions as needed
- Comments explaining the algorithm
- Test cases demonstrating correctness
```

### Template 4: Excel VBA Automation

```
Create an Excel VBA macro to [TASK DESCRIPTION].

Workbook Structure:
- Sheet 1: [PURPOSE AND COLUMNS]
- Sheet 2: [PURPOSE AND COLUMNS]

Macro Should:
1. [ACTION 1]
2. [ACTION 2]
3. [ACTION 3]

Data Validation:
- [VALIDATION RULE 1]
- [VALIDATION RULE 2]

Error Handling:
- Check for [CONDITION]
- Display user-friendly messages for [ERRORS]

Performance:
- Process up to [NUMBER] rows
- Disable screen updating during execution
```

---

## Common Mistakes to Avoid

### 1. **Too Vague**
❌ "Make a program that works with files"
✅ "Create a C program that reads a CSV file, parses each line into structs, and outputs JSON"

### 2. **Missing Language Specification**
❌ "Write a function to sort an array"
✅ "Write a C function to sort an integer array using quicksort"

### 3. **No Error Handling Guidance**
❌ "Process user input"
✅ "Process user input with validation for: empty strings, non-numeric values, and values outside range 1-100"

### 4. **Unclear Input/Output**
❌ "Read data and display it"
✅ "Read CSV from stdin (format: name,age,city) and print formatted table to stdout"

### 5. **Forgetting Build/Run Instructions**
❌ Just asks for code
✅ "Include compilation instructions and example usage"

### 6. **Mixing Too Many Concepts**
❌ "Create a program that handles files, networks, databases, and graphics"
✅ Focus on one primary task, mention if it's part of a larger system

### 7. **No Context for Complexity**
❌ "Sort some numbers"
✅ "Sort 1 million integers efficiently (must be faster than O(n²))"

---

## Tips for Iterative Development

When working on larger projects, break prompts into phases:

**Phase 1: Core Functionality**
```
"Create the basic dungeon generation algorithm in C. 
Just focus on creating rooms and storing them in structs. 
Don't worry about corridors or file output yet."
```

**Phase 2: Extension**
```
"Now add corridor generation between rooms using the 
existing room data structures. Use L-shaped corridors."
```

**Phase 3: Polish**
```
"Add file output functionality to save the dungeon as 
a text file. Also add error handling for memory allocation."
```

---

## Example: Evolving a Prompt

### Version 1 (Too Vague)
"Make a maze generator"

### Version 2 (Better, but incomplete)
"Create a C program that generates mazes"

### Version 3 (Good)
"Create a C program that generates rectangular mazes using depth-first search algorithm"

### Version 4 (Excellent)
```
Create a C program that generates rectangular mazes using depth-first search.

Specifications:
- Grid size: configurable via command-line args (width height)
- Algorithm: Recursive backtracking (DFS-based)
- Output: Text file with '#' for walls, ' ' for paths
- Memory: Dynamically allocated 2D array

Features:
- Ensure single solution (perfect maze)
- Start point: top-left
- Exit point: bottom-right
- Include visualization option (print to console)

Technical:
- Language: C99
- Compile: gcc -std=c99 -Wall -O2
- Include: Makefile
- Structure: main.c, maze.c, maze.h

Example run:
$ ./mazegen 20 20 output.txt
Generated 20x20 maze -> output.txt
```

---

## Advanced: Providing Context Files

For complex prompts, you can provide reference materials:

```
Create a VBA macro similar to the attached example, but modified to:
- Process the PRC_UPDATE_GLBL format instead
- Add variance calculation
- Export to a different sheet format

[Attach existing VBA code as reference]

Key differences from example:
- Source sheet has different column layout
- Need to add new calculated field
- Performance must handle 50,000 rows
```

---

## Checklist Before Submitting Your Prompt

- [ ] Language specified?
- [ ] Input format described?
- [ ] Output format described?
- [ ] Error handling requirements mentioned?
- [ ] Code style preferences stated?
- [ ] Example input/output provided?
- [ ] Build/compilation instructions requested?
- [ ] Any library constraints mentioned?
- [ ] Complexity/performance requirements stated?
- [ ] Comments/documentation level specified?

---

## Final Tips

1. **Start simple, iterate**: Get basic functionality first, then add features
2. **Be specific about what you know**: "I'm learning C" helps AI adjust explanation depth
3. **Mention your environment**: Windows vs Linux, Visual Studio vs GCC, Excel 365 vs 2016
4. **Ask for explanations**: "Include comments explaining why you chose this approach"
5. **Request alternatives**: "Show two approaches: one optimized for speed, one for readability"
6. **Specify testing needs**: "Include example test cases" or "Show how to verify it works"

---

## Summary

A good AI programming prompt is:
- **Clear** about what you want
- **Specific** about requirements
- **Complete** with input/output examples
- **Contextual** about your skill level and environment
- **Focused** on one main task at a time

The more thought you put into your prompt, the better code you'll receive, and the less back-and-forth you'll need to get what you want.
