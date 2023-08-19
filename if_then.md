Here is an outline of how `IF THEN` statements work in BASIC, particularly focusing on the C64 implementation, its usage, and any unique quirks compared to other BASIC implementations.

### **Implementation**

In BASIC, `IF THEN` statements are used to create conditional branches in the code, allowing different code paths to be executed based on a logical condition.

You define an `IF` statement by specifying a condition followed by the `THEN` keyword, and then the statement or line number to execute if the condition is true. For example:

```basic
10 IF A = 5 THEN PRINT "A is 5"
```

Here's a table that breaks down each token in an `IF THEN` statement, along with a description of each token:

| Token          | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| IF             | Begins the conditional statement.                            |
| A = 5          | The condition to evaluate. It can be any logical expression. |
| THEN           | Specifies the code to execute if the condition is true.      |
| PRINT "A is 5" | The statement to execute if the condition is true.           |

The `THEN` part can either contain a statement to execute or a line number to jump to if the condition is true. If the condition is false, the program continues with the next line.

### **Usage**

`IF THEN` statements are fundamental in BASIC for creating conditional logic. They allow the program to make decisions and execute different code paths based on specific conditions.

Here's how to use an `IF THEN` statement in C64 BASIC:

1. Define an `IF` statement with a logical condition.
2. Use the `THEN` keyword followed by the statement to execute if the condition is true, or a line number to jump to.

Here are some examples demonstrating different uses of `IF THEN` statements:

### **Simple Condition Example**

This example checks if the variable `A` is equal to 5 and prints a message if the condition is true.

```basic
10 A = 5
20 IF A = 5 THEN PRINT "A is 5"
```

**Output**

```
A is 5
```

### **Jump to Line Number Example**

If the condition is true, you can use a line number after THEN to jump to a specific part of the code.

```basic
10 A = 10
20 IF A > 5 THEN 40
30 PRINT "A is not greater than 5"
40 PRINT "A is greater than 5"
```

**Output**

```
A is greater than 5
```

### **Using Logical Operators Example**

`IF THEN` statements can include complex logical expressions using operators like `AND`, `OR`, and `NOT`.

```basic
10 A = 5
20 B = 10
30 IF A = 5 AND B > 5 THEN PRINT "Both conditions are true"
```

**Output**

```
Both conditions are true
```

### **Nested IF THEN Example**

You can nest `IF THEN` statements to create more complex conditional logic.

```basic
10 A = 10
20 IF A > 5 THEN IF A < 15 THEN PRINT "A is between 5 and 15"
```

**Output**

```
A is between 5 and 15
```

These examples showcase the flexibility and power of `IF THEN` statements in C64 BASIC. They can be used to create intricate logical structures, guiding the flow of the program based on specific conditions.

> In C64 BASIC and early implementations of BASIC, the `IF THEN` statement has some specific limitations that developers should be aware of:
>
> 1. **Single-Line Constraint:** Unlike some modern programming languages, the `IF THEN` statement in C64 BASIC must be contained within a single line. It doesn't support multi-line blocks of code after the `THEN` keyword.
>
> 2. **Limited Logic Inside Condition:** While you can use logical operators like `AND`, `OR`, and `NOT`, the complexity of the condition inside the `IF` statement is limited. Complex expressions may require careful nesting or breaking down into simpler parts.
>
> 3. **No ELSE Support:** C64 BASIC does not natively support an `ELSE` clause in conjunction with `IF THEN`. Alternative paths must be handled using additional `IF THEN` statements or other control structures.
>
> These limitations necessitate careful planning and sometimes creative solutions when implementing conditional logic in C64 BASIC programs.

## **Special Use Cases and Variations**

The `IF THEN` statement in BASIC is quite versatile, despite its limitations. Here are some special use cases and variations that can be employed within the constraints of the language:

### **Chained Conditions**

You can chain multiple conditions together using logical operators like `AND` and `OR`. Here's an example:

```basic
10 IF A > 5 AND B < 10 THEN PRINT "Both conditions are true"
```

### **Nested IF THEN Statements**

While multi-line `IF THEN` blocks are not supported, you can nest `IF THEN` statements within a single line:

```basic
10 IF A > 5 THEN IF B < 10 THEN PRINT "Both conditions are true"
```

### **Using GOTO with IF THEN**

You can use the `GOTO` statement with `IF THEN` to jump to different parts of the code based on conditions:

```basic
10 IF A = 5 THEN GOTO 50
20 PRINT "A is not 5"
30 END
50 PRINT "A is 5"
```

### **Combining with Other Statements**

`IF THEN` can be combined with other statements in the same line, allowing for more complex logic:

```basic
10 IF A > 5 THEN PRINT "A is greater than 5": GOTO 30
```

## **Error Handling**

Incorrect usage of the `IF THEN` statement can lead to errors. Here are some common error scenarios:

| Error        | Description                         | Error Message             |
| ------------ | ----------------------------------- | ------------------------- |
| SYNTAX ERROR | Syntax error in `IF THEN` statement | `?SYNTAX ERROR IN <line>` |

### **SYNTAX ERROR**

The syntax error occurs due to incorrect usage of `IF THEN` statements.

```basic
10 IF A > THEN PRINT "Missing value after >"
```

**Output (before error):**
```
?SYNTAX ERROR IN 10
```

### **Missing Comparison Operator**

This error occurs when a comparison operator is missing in the condition.

```basic
10 IF A THEN PRINT "A is true"
```

**Output:**

```
?SYNTAX ERROR IN 10
```

### **Incorrect Logical Operator**

Using an incorrect logical operator, such as placing `AND` without a proper condition, leads to a syntax error.

```basic
10 IF A > 5 AND THEN PRINT "Error"
```

**Output:**

```
?SYNTAX ERROR IN 10
```

### **Unmatched Parentheses**

Unmatched parentheses in the condition will also result in a syntax error.

```basic
10 IF (A > 5 AND B < 10 THEN PRINT "Error"
```

**Output:**

```
?SYNTAX ERROR IN 10
```

In these early versions of BASIC, error handling was quite rudimentary, and most issues with the `IF THEN` statement would likely be categorized as a syntax error without more specific details. Being mindful of these common pitfalls can help in writing correct and efficient `IF THEN` statements in your BASIC programs.

## **Lexer and Parser Rules**

The `IF THEN` statement in BASIC allows for conditional execution of code based on a given expression. The grammar rules for this construct are defined as follows:

```antlr
ifstmt
   : IF expression THEN? (statement | linenumber)
   ;

IF
   : 'IF'
   ;

THEN
   : 'THEN'
   ;

expression
   : func_
   | relationalExpression ((AND | OR) relationalExpression)*
   ;

relop
   : GTE
   | GT EQ
   | EQ GT
   | LTE
   | LT EQ
   | EQ LT
   | neq
   | EQ
   | GT
   | LT
   ;
```

Here's a brief explanation of the relevant parts:

1. `ifstmt`: This parser rule defines the syntax for the `IF THEN` statement. It includes a conditional expression followed by the `THEN` keyword and either a statement or a line number.

2. `IF`, `THEN`: These lexer rules define the respective keywords used in the `IF THEN` constructs. They are recognized as tokens by the lexer.

3. `expression`: This rule defines the expression that will be evaluated to determine whether the statement or line number following the `THEN` keyword will be executed.

4. `relop`: This rule defines the relational operators that can be used within the expression to compare values.

By focusing on these specific parts of the grammar, you can see how the `IF THEN` constructs are represented in the ANTLR grammar and how the parser processes these constructs when analyzing BASIC code.