Here is an outline of how `GOTO` statements work in BASIC, particularly focusing on the C64 implementation, its usage, and any unique quirks compared to other BASIC implementations.

## **Implementation**

In BASIC, `GOTO` statements are used to transfer control to a specific line number in the code. This allows for creating loops, skipping parts of the code, or organizing the code in a specific way.

The `GOTO` statement is followed by a line number, which specifies the target line to jump to. For example:

```basic
10 PRINT "Hello, World!"
20 GOTO 10
```

Here's a table that breaks down the token in a `GOTO` statement, along with a description:

| Token | Description                                              |
| ----- | -------------------------------------------------------- |
| GOTO  | Specifies the command to jump to a specific line number. |
| 10    | The target line number to jump to.                       |

In this example, the code will print "Hello, World!" indefinitely, as line 20 directs the program to jump back to line 10.

## **Usage**

`GOTO` statements are widely used in BASIC to control the flow of the program. They can be used to create loops, skip over sections of code, or jump to different parts of the program based on conditions.

Here's a simple example of using a `GOTO` statement to create a loop:

```basic
10 PRINT "This will loop forever."
20 GOTO 10
```

**Output**

```
This will loop forever.
This will loop forever.
This will loop forever.
...
```

### **Conditional Jump Example**

You can combine `GOTO` with `IF` statements to create conditional jumps. Here's an example:

```basic
10 INPUT "Enter a number: ", N
20 IF N = 0 THEN GOTO 40
30 PRINT "The number is not zero."; GOTO 10
40 PRINT "The number is zero."
```

**Output (if N = 5, then N = 0)**

```
Enter a number: 5
The number is not zero.
Enter a number: 0
The number is zero.
```

In this example, if the user enters 0, the program jumps to line 40 and prints "The number is zero." Otherwise, it prints "The number is not zero." and jumps back to line 10.

> **Note on Usage**
>
> While `GOTO` statements are powerful and provide flexibility in controlling the flow of the program, excessive use can lead to "spaghetti code," making the code difficult to read and maintain. Modern programming practices often discourage the use of `GOTO` in favor of structured programming constructs like loops and functions.
>

## **GOTO Error Handling**

When working with `GOTO` statements in Commodore 64 BASIC, it's essential to be aware of potential errors that can occur during their execution. Here's a detailed table outlining the various `GOTO` errors, their descriptions, and corresponding error message templates:

| Error               | Description                                                 | Error Message                |
| ------------------- | ----------------------------------------------------------- | ---------------------------- |
| UNDEFINED STATEMENT | `GOTO` statement refers to a line number that doesn't exist | `?UNDEFINED STATEMENT ERROR` |
| SYNTAX ERROR        | Syntax error in `GOTO` statement                            | `?SYNTAX ERROR IN <line>`    |

### **UNDEFINED STATEMENT**

This error occurs when the `GOTO` statement refers to a line number that doesn't exist in the program.

```basic
10 PRINT "This will cause an error."
20 GOTO 30
```

**Output:**

```
This will cause an error.
?UNDEFINED STATEMENT ERROR IN 20
```

### **SYNTAX ERROR**

The syntax error occurs due to incorrect usage of `GOTO` statements.

```basic
10 PRINT "This will also cause an error."
20 GOTO
```

**Output (before error):**
```
This will also cause an error.
?SYNTAX ERROR IN 20
```

These examples highlight the importance of carefully using `GOTO` statements and the need to ensure that the referred line numbers exist and the syntax is correct.

## **Lexer Rules**

Lexer rules are responsible for recognizing individual tokens in the input text. These tokens are the building blocks of your language. In your grammar, you have defined a wide range of tokens, such as keywords (`GOTO`, `PRINT`, etc.), operators (`+`, `-`, `*`, `/`, etc.), punctuation symbols (`()`, `,`, `:`, etc.), and more. Lexer rules are defined using regular expressions.

These are the relevant parts of the ANTLR grammar that pertain to the `GOTO` statement:

```antlr
gotostmt
   : GOTO linenumber
   ;

GOTO
   : 'GOTO'
   ;

linenumber
   : (WS | NEWLINE)? NUMBER
   ;
```

Here's a brief explanation of the relevant parts:

1. `gotostmt`: This parser rule defines the syntax for the `GOTO` statement. It includes the `GOTO` keyword followed by a line number.

2. `GOTO`: This lexer rule defines the `GOTO` keyword used in the `GOTO` statement. It is recognized as a token by the lexer.

3. `linenumber`: This parser rule defines the syntax for a line number, which is an essential part of the `GOTO` statement.

By focusing on these specific parts of the grammar, you can see how the `GOTO` statement is represented in the ANTLR grammar and how the parser processes this construct when analyzing BASIC code.
