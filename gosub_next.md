Here is an outline of how `GOSUB` and `RETURN` statements work in BASIC, particularly focusing on the C64 implementation, their usage, and any unique quirks compared to other BASIC implementations.

## **Implementation**

In BASIC, `GOSUB` and `RETURN` statements are used to create reusable subroutines within a program. A subroutine is a sequence of code that performs a specific task and can be called multiple times from different parts of the program.

The `GOSUB` statement is used to call a subroutine, and it includes the line number where the subroutine begins. Execution jumps to that line number, and the code within the subroutine is executed. Here's an example:

```basic
10 GOSUB 100
20 PRINT "Main Program"
30 END
100 REM Subroutine starts here
110 PRINT "Subroutine Execution"
120 RETURN
```

Here's a table that breaks down each token in a `GOSUB` and `RETURN` statement, along with a description of each token:

| Token  | Description                                                  |
| ------ | ------------------------------------------------------------ |
| GOSUB  | Calls a subroutine and specifies the line number where it begins. |
| 100    | The line number where the subroutine starts.                 |
| RETURN | Indicates the end of the subroutine and returns to the line following the `GOSUB` call. |

In this example, when the `GOSUB 100` statement is encountered, execution jumps to line 100, where the subroutine begins. The `RETURN` statement at line 120 then sends execution back to line 20, where it continues with the main program.

## **Usage**

`GOSUB` and `RETURN` statements are widely used in BASIC for creating reusable subroutines that can be called from various parts of the program. They are particularly useful for organizing code, reducing redundancy, and enhancing readability.

### **Basic Subroutine Example**

Here's an example of a simple subroutine that prints a greeting message:

```basic
10 GOSUB 100
20 PRINT "Back to Main Program"
30 END
100 REM Subroutine starts here
110 PRINT "Hello from Subroutine!"
120 RETURN
```

**Output**

```
Hello from Subroutine!
Back to Main Program
```

### **Nested Subroutine Example**

Subroutines can also be nested, meaning a subroutine can call another subroutine:

```basic
10 GOSUB 100
20 PRINT "Back to Main Program"
30 END
100 REM First Subroutine
110 PRINT "First Subroutine"
120 GOSUB 200
130 RETURN
200 REM Second Subroutine
210 PRINT "Second Subroutine"
220 RETURN
```

**Output**

```
First Subroutine
Second Subroutine
Back to Main Program
```

### **Multiple Calls to the Same Subroutine**

A subroutine can be called multiple times from different parts of the program:

```basic
10 GOSUB 100
20 PRINT "Main Program Part 1"
30 GOSUB 100
40 PRINT "Main Program Part 2"
50 END
100 REM Subroutine starts here
110 PRINT "Subroutine Execution"
120 RETURN
```

**Output**

```
Subroutine Execution
Main Program Part 1
Subroutine Execution
Main Program Part 2
```

These examples demonstrate the flexibility and power of `GOSUB` and `RETURN` in structuring code and creating modular, maintainable programs.

## **Special Use Cases and Variations**

### **Calling Subroutines with Parameters**

While C64 BASIC does not support formal parameters, you can simulate passing parameters to a subroutine by using shared variables:

```basic
10 A = 5
20 B = 10
30 GOSUB 100
40 PRINT "Sum: "; S
50 END
100 REM Subroutine to add A and B
110 S = A + B
120 RETURN
```

**Output**

```
Sum: 15
```

### **Subroutine without RETURN**

A subroutine without a `RETURN` statement will continue executing the following lines. It's generally considered good practice to include a `RETURN`, but it's not strictly required:

```basic
10 GOSUB 100
20 PRINT "This will not be printed"
30 END
100 REM Subroutine starts here
110 PRINT "Hello from Subroutine!"
```

**Output**

```
Hello from Subroutine!
```

### **RETURN without GOSUB**

Using a `RETURN` without a corresponding `GOSUB` will result in an error. This can happen if the program execution reaches a `RETURN` without having entered a subroutine via `GOSUB`:

```basic
10 RETURN
```

**Output**

```
?RETURN WITHOUT GOSUB ERROR IN 10
```

### **Recursive Subroutines**

Recursive subroutines (subroutines that call themselves) are possible but should be used with caution due to the limited stack space on the C64:

```basic
10 N = 5
20 GOSUB 100
30 PRINT "Factorial: "; F
40 END
100 REM Recursive subroutine to calculate factorial
110 IF N = 1 THEN F = 1: RETURN
120 T = N
130 N = N - 1
140 GOSUB 100
150 F = F * T
160 RETURN
```

**Output**

```
Factorial: 120
```

These special use cases and variations highlight the versatility of `GOSUB` and `RETURN` in C64 BASIC, allowing for complex programming patterns and structures.

> **Note:** In the Commodore 64's implementation of BASIC, the `GOSUB` and `RETURN` statements operate on a Last-In-First-Out (LIFO) basis, utilizing a stack to manage subroutine calls. This behavior is consistent with many other implementations of BASIC. However, it's worth noting that the stack space on the C64 is limited, and excessive nested or recursive `GOSUB` calls can lead to a stack overflow error. Care should be taken to manage the depth of subroutine calls, especially in complex programs. Additionally, the C64 does not support formal parameters for subroutines, so shared variables must be used to pass values between the main program and subroutines.

## Error Handling

When working with `GOSUB` and `RETURN` statements in Commodore 64 BASIC, it's essential to be aware of potential errors that may occur during their execution. Here's a detailed table outlining the various errors related to these statements, their descriptions, and corresponding error message templates:

| Error                | Description                                             | Error Message                 |
| -------------------- | ------------------------------------------------------- | ----------------------------- |
| RETURN WITHOUT GOSUB | `RETURN` statement without a corresponding `GOSUB` call | `?RETURN WITHOUT GOSUB ERROR` |
| UNDEFINED STATEMENT  | `GOSUB` to a line number that doesn't exist             | `?UNDEFINED STATEMENT ERROR`  |
| OUT OF MEMORY        | Stack overflow due to excessive `GOSUB` calls           | `?OUT OF MEMORY ERROR`        |

Now, let's delve into each error scenario with examples that include the actual error message template:

### **Return Without GOSUB**

This error occurs when the `RETURN` statement is executed without a preceding `GOSUB` call.

```basic
10 PRINT "Hello, World!"
20 RETURN
```

**Output:**

```
Hello, World!
?RETURN WITHOUT GOSUB ERROR IN 20
```

### **Undefined Statment**

This error occurs when a `GOSUB` call references a line number that doesn't exist in the program.

```basic
10 GOSUB 50
20 PRINT "This will not be printed."
```

**Output:**

```
?UNDEFINED STATEMENT ERROR IN 10
```

### Out of Memory

This error occurs when there are too many nested or recursive `GOSUB` calls, leading to a stack overflow.

```basic
10 GOSUB 10
```

**Output:**

```
?OUT OF MEMORY ERROR IN 10
```

Understanding these error scenarios helps in writing robust code and handling unexpected situations gracefully.

> **Note on "Out of Memory" Error with `GOSUB`**
>
> The "Out of Memory" error occurs in the context of `GOSUB` statements due to a stack overflow. In Commodore 64 BASIC, each `GOSUB` call pushes the return address onto a call stack. If there are too many nested or recursive `GOSUB` calls without corresponding `RETURN` statements, the call stack can become full, leading to an "Out of Memory" error.
>
> This limitation is particularly relevant in the Commodore 64, where memory resources are constrained. It's essential to ensure that each `GOSUB` call has a corresponding `RETURN` statement and to avoid excessive nesting or recursion that could lead to this error.

## Grammar Rules

The `GOSUB` and `RETURN` statements are defined in the ANTLR grammar as follows:

```antlr
gosubstmt
   : GOSUB expression
   ;

returnstmt
   : RETURN
   ;

GOSUB
   : 'GOSUB'
   ;

RETURN
   : 'RETURN'
   ;
```

Here's a brief explanation of the relevant parts:

1. `gosubstmt`: This parser rule defines the syntax for the `GOSUB` statement, which is used to call a subroutine. It is followed by an expression that specifies the line number where the subroutine begins.

2. `returnstmt`: This parser rule defines the syntax for the `RETURN` statement, which is used to exit a subroutine and return to the main program flow.

3. `GOSUB`, `RETURN`: These lexer rules define the respective keywords used in the `GOSUB` and `RETURN` constructs. They are recognized as tokens by the lexer.

By focusing on these specific parts of the grammar, you can see how the `GOSUB` and `RETURN` constructs are represented in the ANTLR grammar and how the parser processes these constructs when analyzing BASIC code.

These grammar rules provide a clear and concise representation of how the `GOSUB` and `RETURN` statements are structured in Commodore 64 BASIC, allowing for accurate parsing and interpretation of these constructs.
