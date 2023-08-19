The `INPUT` statement is used to read data from the user during the execution of a BASIC program. It prompts the user to enter a value, which is then assigned to a variable. The `INPUT` statement is essential for interactive programs that require user input.

## **Implementation**

In Commodore 64 BASIC, the `INPUT` statement is used to request input from the user. The statement can include a prompt string and specifies the variable to which the input will be assigned.

Here's a basic example of an `INPUT` statement:

```basic
10 INPUT "What is your name? ", N$
20 PRINT "Hello, "; N$; "!"
```

When this code is run, it will prompt the user with the question, "What is your name?" and wait for the user to enter a response. The response is then stored in the variable `N$` and printed in a greeting.

Here's a table that breaks down each token in an `INPUT` statement, along with a description of each token:

| Token                 | Description                                          |
| --------------------- | ---------------------------------------------------- |
| INPUT                 | The keyword that begins the input request.           |
| "What is your name? " | Optional prompt string displayed to the user.        |
| N$                    | Variable to which the user's input will be assigned. |

The `INPUT` statement can be used to request various types of data, including numbers and strings.

### **Usage**

The `INPUT` statement in C64 BASIC is versatile and can be used to gather different types of input from the user. Here are some examples that demonstrate various ways to use the `INPUT` statement:

#### **String Input Example**

You can use the `INPUT` statement to request a string from the user. Here's an example:

```basic
10 INPUT "Enter your name: ", NAME$
20 PRINT "Welcome, "; NAME$; "!"
```

**Output**

```
Enter your name: Jesse
Welcome, Jesse!
```

#### **Numeric Input Example**

The `INPUT` statement can also be used to request a numeric value. Here's an example that asks for a number and then prints its square:

```basic
10 INPUT "Enter a number: ", NUM
20 PRINT "The square of "; NUM; " is "; NUM * NUM
```

**Output**

```
Enter a number: 5
The square of 5 is 25
```

#### **Multiple Inputs Example**

You can use multiple `INPUT` statements to gather several pieces of information from the user. Here's an example that asks for both a name and age:

```basic
10 INPUT "What is your name? ", NAME$
20 INPUT "How old are you? ", AGE
30 PRINT "Hello, "; NAME$; "! You are "; AGE; " years old."
```

**Output**

```
What is your name? Jesse
How old are you? 30
Hello, Jesse! You are 30 years old.
```

These examples showcase the flexibility of the `INPUT` statement in handling different types of user input.

## **Special Use Cases**

The `INPUT` statement in C64 BASIC has special use cases allowing more advanced input handling. Here's a look at some of these special scenarios:

#### **Prompt without a Message**

You can use the `INPUT` statement without a prompt message. In this case, a question mark will be displayed to indicate that the program is waiting for input:

```basic
10 INPUT A
20 PRINT "You entered: "; A
```

**Output**

```
? 42
You entered: 42
```

#### **Using a Semicolon**

You can use a semicolon after the prompt string to prevent the automatic question mark from being displayed:

```basic
10 INPUT "Please enter a number: "; NUM
20 PRINT "Number entered: "; NUM
```

**Output**

```
Please enter a number: 5
Number entered: 5
```

#### **Input with Default Values**

While not a native feature of C64 BASIC, you can simulate input with default values by using a combination of `PRINT`, `INPUT`, and conditional statements:

```basic
10 PRINT "Enter your age or press ENTER for default (18): ";
20 INPUT AGE
30 IF AGE = 0 THEN AGE = 18
40 PRINT "Your age is "; AGE
```

**Output**

```
Enter your age or press ENTER for default (18):
Your age is 18
```

These special use cases demonstrate the adaptability of the `INPUT` statement in handling various input scenarios.

## **Input Error Handling**

When working with the `INPUT` statement in Commodore 64 BASIC, it's essential to understand potential errors that may occur during input handling. Here's a detailed table outlining the various `INPUT` errors, their descriptions, and corresponding error message templates:

| Error           | Description                                           | Error Message            |
| --------------- | ----------------------------------------------------- | ------------------------ |
| REDO FROM START | Input data type mismatch                              | `?REDO FROM START ERROR` |
| STRING TOO LONG | Input string exceeds the allowed length               | `?STRING TOO LONG ERROR` |
| EXTRA IGNORED   | Extra characters after the expected input are ignored | `?EXTRA IGNORED ERROR`   |

Now, let's delve into each error scenario with examples that include the actual error message template:

### **REDO FROM START**

This error occurs when the input data type does not match the expected variable type:

```basic
10 INPUT "Enter a number: "; A$
20 PRINT "You entered: "; A$
```

**Output:**

```
Enter a number: 42
?REDO FROM START ERROR IN 10
```

### **STRING TOO LONG**

The string too long error occurs when the input string exceeds the allowed length:

```basic
10 INPUT "Enter a short word: "; A$
20 PRINT "You entered: "; A$
```

**Output (before error):**

```
Enter a short word: ThisStringIsTooLongForC64
?STRING TOO LONG ERROR IN 10
```

### **EXTRA IGNORED**

This error occurs when extra characters are entered after the expected input:

```basic
10 INPUT "Enter a single character: "; A$
20 PRINT "You entered: "; A$
```

**Output:**

```
Enter a single character: AB
?EXTRA IGNORED ERROR IN 10
You entered: A
```

These examples highlight the importance of understanding the potential errors associated with the `INPUT` statement and how to handle them in your BASIC programs.

## **Lexer and Parser Rules for INPUT Statement**

The `INPUT` statement in Commodore 64 BASIC is used to read data from the user. It's defined in the ANTLR grammar with specific lexer and parser rules that allow the recognition and parsing of this statement.

Here are the relevant parts of the ANTLR grammar that pertain to the `INPUT` statement:

```antlr
inputstmt
   : INPUT (STRINGLITERAL (COMMA | SEMICOLON))? varlist
   ;

varlist
   : vardecl (COMMA vardecl)*
   ;

INPUT
   : 'INPUT'
   ;

STRINGLITERAL
   : '"' ~ ["\r\n]* '"'
   ;

COMMA
   : ','
   ;

SEMICOLON
   : ';'
   ;
```

Here's a brief explanation of the relevant parts:

1. `inputstmt`: This parser rule defines the syntax for the `INPUT` statement. It includes an optional prompt string (enclosed in double quotes) followed by a variable list. The prompt string can be followed by a comma or semicolon.

2. `varlist`: This parser rule defines a list of variables that will receive the input values. Multiple variables can be separated by commas.

3. `INPUT`, `STRINGLITERAL`, `COMMA`, `SEMICOLON`: These lexer rules define the respective keywords and symbols used in the `INPUT` statement. They are recognized as tokens by the lexer.

By focusing on these specific parts of the grammar, you can see how the `INPUT` statement is represented in the ANTLR grammar and how the parser processes this statement when analyzing BASIC code.
