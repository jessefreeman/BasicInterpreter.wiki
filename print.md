Here is an outline of how the PRINT command works in BASIC, particularly focusing on the C64 implementation, its usage, and any unique quirks compared to other BASIC implementations.

## **Implementation**

In BASIC, the `PRINT` command displays text, variables, or expressions on the screen. It's one of the most fundamental commands in BASIC and has been implemented across various platforms, including the C64.

You can use the `PRINT` statement to output simple text, evaluate expressions, or print the values of variables. For example:

```basic
10 PRINT "HELLO, WORLD!"
```

Here's a table that breaks down each token in a `PRINT` command, along with a description of each token:

| Token           | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| PRINT           | The command is used to display text, variables, or expressions. |
| "HELLO, WORLD!" | A string literal to be printed on the screen.                |

The `PRINT` command in the C64 implementation of BASIC is versatile and allows for various formatting options, including positioning the cursor and controlling the display attributes.

## Usage

The PRINT command is a fundamental tool in BASIC for displaying information on the screen. It's versatile and can be used to print strings, variables, expressions, or a mix of these elements.

### Printing a String

You can use the PRINT command to display a literal string on the screen. Here's an example:

```basic
10 PRINT "HELLO, WORLD!"
```

**Output**
```
HELLO, WORLD!
```

### Printing a Variable

The PRINT command can also display the value of a variable. Here's an example that prints the value of variable A:

```basic
10 LET A = 42
20 PRINT A
```

**Output**
```
42
```

### Printing an Expression

You can use PRINT to evaluate and display the result of an arithmetic expression. Here's an example that prints the sum of variables A and B:

```basic
10 LET A = 5
20 LET B = 10
30 PRINT A + B
```

**Output**
```
15
```

### Printing a Mix of String, Variable, and Expression

The PRINT command allows you to combine strings, variables, and expressions in a single line. Here's an example that prints a string along with the value of variable A and an expression:

```basic
10 LET A = 5
20 PRINT "VALUE OF A: "; A; " AND A + 10: "; A + 10
```

**Output**
```
VALUE OF A: 5 AND A + 10: 15
```

These examples demonstrate the flexibility and power of the PRINT command in BASIC, particularly in the C64 implementation.

## Special Formatting with PRINT

The PRINT command in BASIC offers several special formatting options that allow you to control the appearance of the output. Here's an overview of some key formatting features:

### Concatenating with Spaces

Spaces between elements in a PRINT statement are preserved and will appear in the output. Here's an example:

```basic
10 PRINT "HELLO" "WORLD"
```

**Output**
```
HELLO WORLD
```

### Using Semicolon

The semicolon (;) can be used to concatenate elements without adding a space or moving to a new line. It allows you to print multiple elements on the same line. Here's an example:

```basic
10 PRINT "HELLO"; "WORLD"
```

**Output**
```
HELLOWORLD
```

### Using Comma

The comma (,) in a PRINT statement creates a tabulated output, aligning the printed elements to specific tab positions. The C64 implementation moves the cursor to the next tab stop, which is every ten characters. Here's an example:

```basic
10 PRINT "HELLO,"; "WORLD"
```

**Output**
```
HELLO     WORLD
```

### Mixing Semicolons and Commas

You can combine semicolons and commas to create complex formatting. Here's an example:

```basic
10 PRINT "HELLO"; ","; "WORLD"
```

**Output**
```
HELLO,WORLD
```

### Printing without Parameters

Using PRINT without any parameters will print a blank line:

```basic
10 PRINT
```

**Output**
```
(blank line)
```

These special formatting options provide fine-grained control over the appearance of the printed output in BASIC programs. They enable developers to create neatly formatted displays, tables, and more, particularly in the C64 implementation.

> The Commodore 64 (C64) has some unique characteristics and quirks related to the PRINT command that might be worth mentioning:
>
> 1. **Tab Stops**: As mentioned earlier, the comma (,) in a PRINT statement moves the cursor to the next tab stop, which is every 10 characters on the C64. This behavior is specific to the C64's implementation of BASIC.
>
> 2. **Control Characters**: The C64 allows the use of control characters within the PRINT command to change text color, move the cursor, clear the screen, and more. For example, `PRINT CHR$(147)` clears the screen.
>
> 3. **PETSCII Characters**: The C64 uses the PETSCII character set, which includes some unique symbols and characters that can be used within the PRINT command.
>
> 4. **String Length Limit**: The C64 has a limit on the length of a string that can be printed in a single PRINT statement. If a string exceeds this limit, it may need to be broken into multiple PRINT statements.
>
> 5. **Cursor Positioning**: The C64 BASIC allows for specific cursor positioning using special control codes within the PRINT statement. This can be used to create more complex text layouts.
>
> 6. **Screen Width**: The standard screen width on the C64 is 40 characters, so using PRINT to output long lines of text may lead to wrapping or other display issues.
>

## Print Error Handling

When working with the PRINT command in Commodore 64 BASIC, it's essential to understand potential errors that may arise from incorrect usage. Here's a detailed table outlining various PRINT errors, their descriptions, and corresponding error message templates:

| Error            | Description                                             | Error Message             |
| ---------------- | ------------------------------------------------------- | ------------------------- |
| UNDEF'D VARIABLE | Attempt to print a variable that doesn't exist          | `?UNDEF'D VARIABLE ERROR` |
| TYPE MISMATCH    | Attempt to concatenate incompatible types               | `?TYPE MISMATCH ERROR`    |
| SYNTAX ERROR     | Syntax error in PRINT statement                         | `?SYNTAX ERROR IN <line>` |
| STRING TOO LONG  | Attempt to print a string that exceeds the length limit | `?STRING TOO LONG ERROR`  |

Now, let's delve into each error scenario with examples that include the actual error message template:

### **UNDEF'D VARIABLE**

This error occurs when attempting to print a variable that has not been defined.

```basic
10 PRINT X  REM Error: Undefined variable
```

**Output:**
```
?UNDEF'D VARIABLE ERROR IN 10
```

### **TYPE MISMATCH**

This error might occur if you attempt to concatenate incompatible types, such as adding a string and a number (if this is not allowed in your implementation).

```basic
10 LET A = "HELLO"
20 PRINT A + 5  REM Error: Type mismatch
```

**Output:**
```
?TYPE MISMATCH ERROR IN 20
```

### **SYNTAX ERROR**

The syntax error occurs due to incorrect usage of the PRINT command.

```basic
10 PRINT "HELLO" 5  REM Syntax Error
```

**Output:**
```
?SYNTAX ERROR IN 10
```

### **STRING TOO LONG**

This error occurs if you attempt to print a string that exceeds the allowed length.

```basic
10 PRINT "A VERY LONG STRING THAT EXCEEDS THE CHARACTER LIMIT OF 255 CHARACTERS IN THE COMMODORE 64 BASIC. THIS STRING IS INTENTIONALLY MADE LONGER TO TRIGGER THE STRING TOO LONG ERROR AND DEMONSTRATE HOW THE ERROR OCCURS WHEN THE LIMIT IS EXCEEDED."  REM Error: String too long
```

**Output:**
```
?STRING TOO LONG ERROR IN 10
```

These examples cover some common error scenarios related to the PRINT command in Commodore 64 BASIC. Understanding these errors can help in debugging and writing robust code.

### **Lexer Rules for PRINT Command**

Lexer rules are responsible for recognizing individual tokens in the input text, and they form the building blocks of your language. In your grammar, you have defined tokens for various elements, including the PRINT command, which is essential for outputting data in BASIC. Here are the relevant parts of the ANTLR grammar that pertain to the PRINT command:

```antlr
printstmt1
   : PRINT expression (separator expression)*
   ;

separator
   : SEMICOLON
   | COMMA
   ;

PRINT
   : 'PRINT'
   ;

SEMICOLON
   : ';'
   ;

COMMA
   : ','
   ;
```

Here's a brief explanation of the relevant parts:

1. `printstmt1`: This parser rule defines the syntax for the PRINT command. It includes the PRINT keyword followed by an expression and optional separators (semicolon or comma).

2. `separator`: This parser rule defines the syntax for separators used in the PRINT command, either a semicolon or a comma.

3. `PRINT`, `SEMICOLON`, `COMMA`: These lexer rules define the respective keywords and symbols used in the PRINT command. They are recognized as tokens by the lexer.

By focusing on these specific parts of the grammar, you can see how the PRINT command is represented in the ANTLR grammar and how the parser processes this command when analyzing BASIC code.

The full grammar provided earlier includes all the rules and constructs for the BASIC language, and the section above highlights the specific rules related to the PRINT command.

Please let me know if you need any further details or adjustments!