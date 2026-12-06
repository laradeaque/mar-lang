# Mar Language: Beginner-to-Developer Tutorial

> **Implementation target:** `laradeaque/mar-lang`, branch `main` at the time of review.
>
> Mar is an experimental interpreted language implemented in Python. This guide describes what the checked-in lexer, parser and interpreter actually accept and execute. It does not assume Python, JavaScript or C syntax where Mar differs.

## 1. Overview & Setup

### 1.1 What Mar does

A Mar source file uses the `.mar` extension. The implementation follows this pipeline:

1. `Lexer` converts source text into tokens.
2. `Parser` converts those tokens into nested statement/expression structures.
3. `Interpreter` evaluates those structures.

The lexer, parser, runtime and built-ins are in `Mar/mar.py`. The command-line entry point is `Mar/main.py`; diagnostic classes are in `Mar/errors.py`.

The implementation includes variables, scalar values, vectors, dictionaries, expressions, conditions, loops, functions, classes, inheritance and module imports. It is still an experimental codebase, so this tutorial distinguishes implemented behaviour from behaviour that is incomplete or insufficiently specified.

### 1.2 Download the repository

Clone the repository and enter its interpreter directory:

```bash
git clone https://github.com/laradeaque/mar-lang.git
cd mar-lang
cd Mar
# Expected: current directory is the cloned repository's Mar/ folder; the commands print no program output.
```

### 1.3 Install the observed Python dependency

The checked-in error module imports `colorama`. Install it with Python's package installer:

```bash
python -m pip install colorama
# Expected: pip reports that colorama is installed successfully, or that it was already installed.
```

The inspected tree has no `requirements.txt`, `setup.py` or `pyproject.toml`. There is therefore no verified package-install command for Mar itself. The README's older setup instructions mention a different repository URL and packaging files that are not present in the inspected tree.

The source uses f-strings, which require Python 3.6 or newer. The repository does not declare a tested Python-version range.

### 1.4 Run a source file

From inside `Mar/`, pass the path to a Mar file as the first argument:

```bash
python main.py Examples/sample.mar
# Expected: the sample program runs and prints its demonstration output; exact lines are determined by the checked-in sample.mar file.
```

The general command is:

```bash
python main.py path/to/program.mar
# Expected: Mar reads and interprets that file, printing the program's output if lexing, parsing and execution succeed.
```

Paths are resolved relative to the shell's current working directory. Running from `Mar/` is also the simplest way to use the bundled modules, because the module loader checks the current directory and the interpreter's `Mar/lib/` directory.

### 1.5 Start the interactive shell

Run the entry point without a filename:

```bash
python main.py
# Expected: the interactive prompt starts and displays the Mar version banner.
```

The shell uses Python's `cmd` module and parses one entered line at a time. Use a file for multi-line blocks, functions and classes; the shell is not a general multi-line editor.

### 1.6 First program

Create `hello.mar` in the `Mar/` directory:

```mar
print("Hello from Mar!")
# Expected output: Hello from Mar!
```

Run it:

```bash
python main.py hello.mar
# Expected output: Hello from Mar!
```

The first example is deliberately only one statement. Mar's built-in `print` converts each argument to text and joins the results directly. It does **not** insert a separator between arguments, so spacing belongs in the string:

```mar
let name = "Amina"
print("Hello, ", name)
# Expected output: Hello, Amina
```

### 1.7 Relevant repository layout

| Path | Role |
| --- | --- |
| `Mar/main.py` | File runner and interactive shell |
| `Mar/mar.py` | Lexer, parser, interpreter, built-ins and module loader |
| `Mar/errors.py` | Lexer/parser/runtime diagnostic classes |
| `Mar/Grammar.txt` | Grammar notes; parts are stale relative to the parser |
| `Mar/Examples/` | Runnable demonstration programs |
| `Mar/Examples/Exercise/` | Longer class and object exercises |
| `Mar/lib/` | Bundled Mar modules |

The repository tree inspected for this tutorial has no dedicated `tests/` directory or conventional automated test suite. `Mar/Examples/test_program.mar` is a test-like example program, but it is not a formal test harness.

## 2. Core Syntax & Data Types

This section builds one small learner-score example step by step. The purpose is to introduce each primitive before combining them.

### 2.1 Statements, blocks and comments

Mar uses braces to delimit blocks. A `#` starts a single-line comment:

```mar
# A block groups statements that belong to a condition.
if (True) {
    print("The condition is true")
}
# Expected output: The condition is true
```

The lexer also contains handling for C-style block comments (`/* ... */`). The single-line `#` form is clearer and is the safer convention for beginner programs.

### 2.2 Variables and assignment

Declare a variable with `let`:

```mar
let learner = "Amina"
let score = 78
print(learner, " scored ", score)
# Expected output: Amina scored 78
```

The parser treats `let` as a declaration/assignment statement. The language does not require a type annotation; the value determines the runtime value stored.

A variable can be declared without an initial value by ending the declaration with a semicolon:

```mar
let next_score;
print(next_score)
# Expected output: None
```

The interpreter represents this uninitialised value as its null-like value, which is printed as `None`.

The parser also accepts reassignment without repeating `let`:

```mar
let score = 78
score = 82
print(score)
# Expected output: 82
```

Why this syntax? The `let` keyword makes a declaration explicit, while the expression parser separately recognises assignment to an existing identifier. The implementation is dynamically typed, so there is no declaration-time type grammar.

Identifiers begin with a letter or underscore and may contain letters, digits and underscores. Keywords such as `let`, `func`, `if`, `True` and `None` cannot be used as ordinary identifiers. Names are case-sensitive.

### 2.3 Scalar data types

The lexer recognises integer and decimal numeric literals, quoted strings, capitalised booleans and `None`.

```mar
let whole_number = 12
let decimal_number = 12.5
let learner_name = 'Amina'
let passed = True
let absent = False
let not_recorded = None

print(whole_number, " | ", decimal_number, " | ", learner_name)
print(passed, " | ", absent, " | ", not_recorded)
# Expected output:
# 12 | 12.5 | Amina
# True | False | None
```

Both single and double quotes are accepted for strings. The lexer translates `\\n` to a newline and `\\t` to a tab. Other escaped characters are included as the character after the backslash.

Use `True` and `False`, not lowercase `true` and `false`. These exact capitalised words are keywords in the lexer. Mar's case-sensitive keyword table is why their spelling matters.

### 2.4 Arithmetic and comparison

The interpreter evaluates arithmetic operators using the corresponding Python operations:

| Operator | Meaning in the interpreter |
| --- | --- |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |
| `^` | Exponentiation |

Comparison operators are `>`, `<`, `>=`, `<=`, `==` and `!=`.

```mar
let score = 78
let bonus = 5
let final_score = score + bonus
let passed = final_score >= 50

print("Final score: ", final_score)
print("Passed: ", passed)
# Expected output:
# Final score: 83
# Passed: True
```

The lexer has a dedicated `^` token and the interpreter evaluates it with Python's exponentiation operation (`**`). It is therefore Mar's power operator in this implementation, not a bitwise XOR operator.

Logical operators are single-character `&`, `|` and `!`:

```mar
let has_mark = True
let is_valid = final_score >= 0
let can_report = has_mark & is_valid
let needs_review = !can_report

print(can_report)
print(needs_review)
# Expected output:
# True
# False
```

The README mentions `&&` and `||` in places, but the active lexer tokenises only `&` and `|`. The tutorial follows the lexer and runtime. The interpreter evaluates `&` with Python's `and` and `|` with Python's `or`, so these operators can return an operand value rather than always producing a boolean. Use boolean expressions on both sides when you want a boolean result.

The parser handles multiplication/division/remainder in `term()`, addition/subtraction in `arithmetic_expression()`, exponentiation in `power_expression()`, and comparisons/logical operations in `comparison_expression()`. Comparison and logical operators share a parsing layer, so do not assume all precedence and associativity rules from Python or another language. Use parentheses to make intended grouping explicit.

### 2.5 Vectors

A vector is a comma-separated sequence in square brackets. Mar supports empty vectors and mixed element types:

```mar
let scores = [78, 91, 64]
let empty_scores = []
let mixed_values = [1, "two", True]

print(scores[0])
print(length(scores))
# Expected output:
# 78
# 3
```

Vector indexes are zero-based. The first element is at index `0`.

The interpreter's `for` iterator traverses indexable values from the last index to the first. This reverse order is a runtime implementation detail, not the usual forward order beginners may expect.

To update an indexed vector item, use the built-in `set(vector, index, value)`:

```mar
let scores = [78, 91, 64]
set(scores, 1, 95)
print(scores[1])
# Expected output: 95
```

The built-in also supports dictionaries. It rejects a target that is neither a list nor a dictionary, and it prevents changing the internal `::type` marker.

The runtime delegates methods on vectors to Python list methods. Examples in the repository use methods such as `append`, `insert`, `remove` and `pop`:

```mar
let scores = [78, 91]
scores.append(64)
scores.insert(0, 80)
scores.remove(91)
let last_score = scores.pop()
print(scores[0])
print(last_score)
# Expected output:
# 80
# 64
```

These are Python-list-like operations: `remove` removes a matching value, while `pop` removes and returns the last item by default.

### 2.6 Dictionaries

A dictionary literal uses braces, with each key followed by a colon and its value. The parser only accepts string or numeric literal keys:

```mar
let learner = {
    "name": "Amina",
    "score": 83,
    1: "record"
}
print(learner["name"])
print(learner[1])
# Expected output:
# Amina
# record
```

Use `set` to update a dictionary entry:

```mar
let learner = {"name": "Amina", "score": 83}
set(learner, "score", 90)
print(learner["score"])
# Expected output: 90
```

The parser's key restriction is stricter than general expression syntax: a variable or function call is not accepted as a dictionary key in a literal. Use a string or number literal.

### 2.7 Built-in functions

The interpreter registers the following built-ins:

| Built-in | Observed behaviour |
| --- | --- |
| `print(...)` | Converts arguments to strings, joins them without a separator and prints |
| `int(value)` | Converts one value to an integer; conversion errors become an `ExecutionError` |
| `string(value)` | Converts a value to text |
| `readline(prompt)` | Reads one line from standard input |
| `length(value)` | Returns the length of the supplied value |
| `set(collection, key, value)` | Updates a list or dictionary |
| `sysprint(value)` | Prints a value; dictionaries are formatted as JSON |

For example:

```mar
let scores = [78, 91, 64]
print("Number of scores: ", length(scores))
print("Whole number: ", int("42"))
# Expected output:
# Number of scores: 3
# Whole number: 42
```

The `print` behaviour explains why examples deliberately include spaces inside strings. It does not behave like a print function that automatically separates arguments.

## 3. Control Flow & Functions

We now extend the learner-score example. Each construct solves the next small problem: decide whether a score passes, repeat a calculation, then move the calculation into a function.

### 3.1 Conditional statements

The parser accepts `if`, zero or more `elif` branches and an optional `else`. Each condition is enclosed in parentheses, and each branch is a brace-delimited block:

```mar
let score = 83

if (score >= 80) {
    print("Excellent")
} elif (score >= 50) {
    print("Pass")
} else {
    print("Review")
}
# Expected output: Excellent
```

The interpreter executes the first matching branch. The syntax uses explicit parentheses and braces because that is what the parser's `if_statement()` and `block()` routines consume; omitting them is not an alternative form implemented by this parser.

The runtime uses truthiness when evaluating a condition. The checked-in `selectionFlow.mar` example demonstrates that a non-zero number is truthy and an empty vector is falsey:

```mar
let score = 5
let no_scores = []

if (score) {
    print("A score exists")
}

if (no_scores) {
    print("Has scores")
} else {
    print("No scores")
}
# Expected output:
# A score exists
# No scores
```

For portable, readable conditions, prefer explicit comparisons such as `score > 0` instead of relying on implicit truthiness.

### 3.2 While loops

A `while` loop repeats while its parenthesised expression is truthy. Here it counts through the learner's marks:

```mar
let index = 0
let scores = [78, 91, 64]

while (index < length(scores)) {
    print("Score: ", scores[index])
    let index = index + 1
}
# Expected output:
# Score: 78
# Score: 91
# Score: 64
```

The example uses a numeric index because it gives predictable forward traversal. The body updates the index so the condition eventually becomes false.

The lexer and parser recognise `break` and `continue` as flow keywords. `break` is demonstrated in `Mar/Examples/loops.mar`. However, the current `continue` implementation sets a flag that is checked before the next statement in the loop body; it is not a conventional, fully tested jump mechanism. Avoid depending on complex `continue` patterns until this behaviour is corrected and covered by tests.

### 3.3 For loops

Mar's implemented loop form is:

```mar
for (iterable: item) {
    # statements
}
```

For example:

```mar
let scores = [78, 91, 64]

for (scores: score) {
    print("Score: ", score)
}
# Expected output:
# Score: 64
# Score: 91
# Score: 78
```

The order is reversed because `IterableIterator` starts at `len(iterable) - 1` and decrements its pointer on each call. If the order matters, use an indexed `while` loop as shown above.

The parser can collect comma-separated loop-variable names, but the interpreter currently reads only the first one. Use a single loop variable.

### 3.4 Functions

A function begins with `func`, followed by its name, parameter list and block. This is the spelling used by the active lexer and parser. The grammar notes contain an older `function` spelling, but that is not the keyword implemented by the lexer.

```mar
func add_bonus(score, bonus) {
    return score + bonus;
}

let final_score = add_bonus(78, 5)
print(final_score)
# Expected output: 83
```

A conventional `return` statement **must** end with a semicolon. The parser reads return expressions until it reaches the semicolon. Most other statements in the examples do not need a semicolon, so this is a notable syntax boundary.

### 3.5 Output expressions (smart returns)

The parameter list can include a colon followed by one or more output expressions. The interpreter evaluates those expressions after executing the function body:

```mar
func add_bonus(score, bonus: (score + bonus)) {
}

print(add_bonus(78, 5))
# Expected output: 83
```

The colon does not introduce a return type. It introduces expressions that the runtime evaluates as the function's result. A named output variable is also used in the repository's examples:

```mar
func add_bonus(score, bonus: result) {
    let result = score + bonus
}

print(add_bonus(78, 5))
# Expected output: 83
```

A function may declare multiple output expressions; the runtime returns them as a list. If a function uses an explicit `return`, that return path takes precedence over the output-expression list.

The parser also accepts default parameter expressions using `=`. Default arguments are less thoroughly demonstrated than ordinary arguments, so treat them as an implemented feature with limited example coverage.

### 3.6 Function argument and name errors

The runtime checks the number of arguments supplied to a function. It also reports an undefined function/identifier and undefined variables through `ExecutionError` objects:

```mar
func add(a, b) {
    return a + b;
}

print(add(1))
# Expected diagnostic: ExecutionError: FunctionError
# Hint: Function 'add()' expects 2 arguments, but 1 was provided
```

An undefined variable produces an `ExecutionError: UndefinedVariable` with a hint naming the missing variable. These runtime diagnostics are distinct from parse errors.

### 3.7 Classes and objects

Classes group methods. A constructor is a method with the same name as its class. Its first parameter is conventionally `me`; the runtime uses that name to pass the instance into a method:

```mar
class Learner {
    func Learner(me, name, score) {
        let me.name = name
        let me.score = score
    }

    func show(me) {
        print(me.name, " scored ", me.score)
    }
}

let learner = Learner("Amina", 83)
learner.show()
# Expected output: Amina scored 83
```

The `me` convention is not a general type annotation. It is the receiver parameter recognised by the method-call implementation. Properties are accessed with dot notation.

### 3.8 Inheritance

A class may list parent classes in parentheses. A child constructor can invoke a parent constructor with `parent ParentName(arguments)`:

```mar
class Person {
    func Person(me, name) {
        let me.name = name
    }
}

class Learner(Person) {
    func Learner(me, name, score) {
        parent Person(name)
        let me.score = score
    }
}

let learner = Learner("Amina", 83)
print(learner.name, " scored ", learner.score)
# Expected output: Amina scored 83
```

The parser accepts comma-separated parent names. The implementation includes parent-method lookup, but multiple-inheritance resolution is not documented or covered sufficiently by the examples to promise conventional method-resolution behaviour.

### 3.9 Importing modules

The import form used in the bundled examples is `from module use name`:

```mar
from math use pi, pow

let radius = 7
let area = pi * pow(radius, 2)
print(area)
# Expected output: 153.86
```

The bundled `Mar/lib/math.mar` defines `pi` and `pow`. The source defines `pi` as an approximation, so the displayed area follows that module's value and implementation.

The parser also accepts an alias after `as`:

```mar
from sys use sys as smap
print(smap.fs)
# Expected output: the value of the fs member exported by the bundled sys module; the exact value depends on that module's current implementation.
```

The module loader searches paths relative to the current working directory and the bundled `Mar/lib/` folder. The examples use `sys` helpers such as `memoryview`, `heapview` and `stackview`.

## 4. A Complete End-to-End Working Example

This final example grows from the earlier score list. It calculates a total and average, classifies the result, and prints each score. It uses only syntax already introduced above.

Create `score_report.mar` inside `Mar/`:

```mar
# Store the marks for one learner.
let scores = [78, 91, 64, 87]

# Add the values using an indexed while loop.
func total(values: result) {
    let result = 0
    let index = 0

    while (index < length(values)) {
        let result = result + values[index]
        let index = index + 1
    }
}

# Calculate the average from the total.
func average(values: (total(values) / length(values))) {
}

let learner_total = total(scores)
let learner_average = average(scores)

print("Total: ", learner_total)
print("Average: ", learner_average)

if (learner_average >= 50) {
    print("Outcome: Pass")
} else {
    print("Outcome: Review")
}

# The for iterator visits the vector in reverse order.
for (scores: score) {
    print("Score: ", score)
}

# Expected output:
# Total: 320
# Average: 80.0
# Outcome: Pass
# Score: 87
# Score: 64
# Score: 91
# Score: 78
```

Run it from the `Mar/` directory:

```bash
python main.py score_report.mar
# Expected output:
# Total: 320
# Average: 80.0
# Outcome: Pass
# Score: 87
# Score: 64
# Score: 91
# Score: 78
```

### 4.1 Follow the execution

1. `scores` is a vector containing four numeric marks.
2. `total` declares an output expression named `result`. The function initialises it to zero, then uses an index and a `while` loop to add every element.
3. `average` declares an expression output. After its empty body runs, the interpreter evaluates `total(values) / length(values)`.
4. The main statements call the two functions and print their values.
5. The conditional selects `Pass` because the average is at least 50.
6. The `for` loop prints the elements in reverse order because that is the direction of the current iterator.

For the given vector, the total is 320 and the average is 80.0. The decimal result follows from the interpreter's division operation.

## 5. Common Pitfalls

### 5.1 Writing `function` instead of `func`

Use `func`. The active lexer keyword table contains `func`; the `function` spelling in the grammar notes is stale.

### 5.2 Using lowercase booleans

Use `True` and `False`. The lexer recognises those exact keyword spellings.

### 5.3 Using double-character logical operators

Use `&`, `|` and `!`. The README's `&&` and `||` references do not match the active lexer.

### 5.4 Omitting the return semicolon

This is the supported explicit-return form:

```mar
func get_score() {
    return 83;
}

print(get_score())
# Expected output: 83
```

Without the semicolon, the parser does not know where the return expression ends.

### 5.5 Expecting every statement to require a semicolon

Most declarations and expressions in the examples omit it. The no-initial-value declaration is written with one:

```mar
let score;
print(score)
# Expected output: None
```

The explicit `return` statement is another special case that requires a semicolon.

### 5.6 Expecting forward iteration

A `for` loop over a vector visits its last element first. Use an indexed `while` loop if forward order is required.

### 5.7 Using index assignment instead of set

The parser does not implement ordinary `scores[0] = 90` as a supported indexed assignment. Use:

```mar
let scores = [78, 91]
set(scores, 0, 90)
print(scores[0])
# Expected output: 90
```

### 5.8 Expecting print to add spaces

`print` joins converted arguments with an empty separator. Write `print("Score: ", score)`, not `print("Score:", score)`, if you want a space after the colon.

### 5.9 Passing the wrong value type to an operation

Mar is dynamically typed, but that does not mean every operation converts values automatically. The runtime performs arithmetic using Python's underlying operators. For example, adding a number to a string can raise a Python type error rather than a Mar-specific conversion diagnostic. Convert deliberately with `int()` or `string()` where appropriate.

### 5.10 Understanding index errors

The index evaluator expects an integer index for non-dictionary values. Dictionary access uses a key. The current check is not a complete type/bounds validator, so an out-of-range list index or an invalid container operation may surface as a Python exception instead of a polished Mar diagnostic.

### 5.11 Understanding diagnostics and parser boundaries

The error-handling implementation has several distinct paths:

- **Unknown character:** the file lexer constructs a `Syntax_Error`. In file mode, `main.py` returns when lexing reports an error without explicitly calling the error display method, so the diagnostic may not be shown to the user.
- **Unclosed string:** the interactive `CmdLexer` has an explicit `Unclosed String` diagnostic. The file lexer does not perform the same explicit end-of-string check, so do not assume identical behaviour in both modes.
- **Parse error:** `ParseError` prints the source line, an error label and a hint. The parser's `eat()` helper does not itself report a mismatch; some malformed structures can therefore reach the parser's panic path instead.
- **Runtime error:** several failures are represented by `ExecutionError`, including undefined variables, missing properties, wrong function argument counts, invalid `set` targets and import failures. The file runner calls `show_error()` and `show_hint()` for returned runtime errors.
- **Uncaught Python exception:** not every runtime operation is wrapped. Invalid arithmetic, division by zero, some indexing mistakes and other Python-level failures may escape as raw exceptions.

The diagnostic classes are in `Mar/errors.py`; the control flow that decides whether to display them is in `Mar/main.py`. Error reporting should be considered incomplete rather than a fully consistent language contract.

### 5.12 Avoid relying on incompletely tested behaviour

The repository contains examples but no dedicated automated test suite. In particular, treat `continue`, multiple loop variables, multiple inheritance, default arguments and malformed expressions as areas that need additional tests before being relied on in larger programs.

### 5.13 Run from the correct directory

Run `python main.py ...` from `Mar/` for the commands in this guide. This makes the entry point and bundled module lookup predictable.

---

## Agent Work & Trajectory Log

### A. Files inspected in Run 2, in order

Repository scope remained limited to `laradeaque/mar-lang`. The recursive Git tree was inspected to identify tracked paths. No unrelated repositories, Git history metadata, or compiled `__pycache__` files were inspected.

The Run 2 file reads were performed in this order:

1. `README.md`
2. `Mar/README.md`
3. `Mar/main.py`
4. `Mar/mar.py` — revisited in focused line ranges for token definitions, lexer, parser, expression grammar, interpreter, built-ins, imports, loops, function calls, indexing and runtime errors
5. `Mar/Grammar.txt`
6. `Mar/errors.py`
7. `Mar/Examples/test_program.mar` — specifically re-inspected as the repository's test-like example
8. `Mar/Examples/complex.mar`
9. `Mar/Examples/dataTypes.mar`
10. `Mar/Examples/expressions.mar`
11. `Mar/Examples/loops.mar`
12. `Mar/Examples/functions.mar`
13. `Mar/Examples/selectionFlow.mar`
14. `Mar/Examples/sample.mar`
15. `Mar/Examples/varAssignment.mar`
16. `Mar/Examples/classes.mar`
17. `Mar/Examples/dict.mar`
18. `Mar/Examples/vectors.mar`
19. `Mar/Examples/Exercise/abstraction.mar`
20. `Mar/Examples/Exercise/bank_account.mar`
21. `Mar/Examples/Exercise/cuboid_area.mar`
22. `Mar/Examples/Exercise/fractions.mar`
23. `Mar/Examples/Exercise/pizza.mar`
24. `Mar/Examples/Exercise/savings.mar`
25. `Mar/Examples/Exercise/time.mar`
26. `Mar/Examples/import_modules.mar`
27. `Mar/Examples/inheritance.mar`
28. `Mar/Examples/totalmarks.mar`
29. `Mar/Examples/employees.mar`
30. `Mar/Examples/func_trace.mar`
31. `Mar/Examples/math_module.mar`
32. `Mar/Examples/modifiedtm.mar`
33. `Mar/Examples/solo.mar`
34. `Mar/Examples/use_import.mar`
35. `Mar/lib/math.mar`
36. `Mar/lib/sys.mar`

**Test-suite finding:** the current tracked tree contains no `tests/` directory or conventional test files. `Mar/Examples/test_program.mar` was inspected and used as a test-like syntax example, not represented as an automated test suite.

### B. Error and edge-case behaviours rechecked

- `Lexer.get_tokens()` returns a `Syntax_Error` for an unknown character.
- The file runner returns immediately when lexing reports an error; it does not explicitly call `show_error()` on that lexical error.
- `CmdLexer.get_string()` explicitly reports an unclosed string, while the file lexer uses a separate implementation without the same explicit closing-quote check.
- `Parser.eat()` advances only when the token type matches; on mismatch it silently returns. The parser's panic path handles some leftover-token cases by printing a parse failure and quitting.
- `ParseError` displays the source line, error name and hint through the error class in `Mar/errors.py`.
- `ExecutionError` carries a name and hint. The file runner displays returned runtime errors with both methods.
- The interpreter explicitly creates runtime errors for undefined variables/properties, function argument-count mismatches, unsupported `set` targets and module import failures.
- Arithmetic and indexing operations are not comprehensively guarded; raw Python exceptions remain possible.
- The `for` iterator runs backwards, and the interpreter uses only the first parsed loop variable.
- `continue` sets a flag consumed before the next statement in a loop body, so it is not documented as conventional, tested continue semantics.
- The parser restricts dictionary literal keys to string or numeric tokens.
- The runtime's vector/dictionary `set` helper blocks writes to the internal `::type` key.

### C. Documentation decisions

- Preserved the five requested top-level sections and added the work log at the end.
- Rebuilt the tutorial around a single learner-score example. Variables and scalar values lead into operators and vectors, then conditionals and loops, then functions and an end-to-end score report.
- Added a short rationale for syntax choices where the implementation makes them clear: `let` declarations, explicit braces/parentheses, `func`, `&`/ `|`, `^` exponentiation, colon-based output expressions and reverse iteration.
- Followed the active lexer/parser/runtime over stale README and grammar text.
- Added expected-output comments to every code block, including shell command blocks. Where output depends on an implementation detail or is not stable, the comment states that limitation rather than inventing a fixed value.
- Added a separate explanation of lexical, parse-time and runtime diagnostics, including cases where the current file runner does not display a lexer error.
- Avoided presenting Mar as statically typed or claiming Python-like coercion rules that are not implemented.

### D. Run 1 to Run 2 changes

- Run 1 was organised as a feature catalogue; Run 2 uses a progressive running example so each new concept builds on the last.
- Run 1 described error behaviour only briefly; Run 2 re-inspected `Mar/errors.py`, `Mar/main.py`, parser token consumption and runtime error branches, then documented their limitations.
- Run 1 referred generally to examples; Run 2 explicitly checked `Mar/Examples/test_program.mar` and confirmed that the repository has no dedicated automated test suite.
- Run 1 did not put expected output comments in every code block; Run 2 adds an expected-output comment to every code block.
- Run 2 clarifies that `print` concatenates arguments without separators, dictionary literal keys are restricted, and the file lexer and interactive lexer do not handle unclosed strings identically.

### E. Branch, commit and pull-request status

- Target branch: `docs/add-tutorial`, based on the inspected `main` branch.
- The documentation commit is intended to add only `TUTORIAL.md`.
- The actual branch-creation, file-write and pull-request outcomes are reported by the agent after the GitHub operations. No successful commit or pull request should be inferred from this document alone.
