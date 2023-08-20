Here is an outline of how the `DATA`, `READ`, and `RESTORE` statements work in BASIC, particularly focusing on the C64 implementation. These commands collectively allow the definition, reading, and management of a series of values within a program, each serving a unique role in this process.

## **DATA, READ, and RESTORE Statements in BASIC**

### **Implementation**

In BASIC, particularly in the C64 implementation, the `DATA`, `READ`, and `RESTORE` statements work together to define, read, and manage a series of values within the program. These commands provide a way to store constant values, read them into variables, and control the reading process.

Here's an example that demonstrates the use of all three statements:

```basic
10 DATA 5, 10, 15
20 READ A, B, C
30 PRINT A, B, C
40 RESTORE
50 READ A, B, C
60 PRINT A, B, C
```

**Output**

```
5 10 15
5 10 15
```

#### **DATA Statement**

The `DATA` statement is used to define a series of values.

Here's a table that breaks down each token in a `DATA` statement:

| Token     | Description                                             |
| --------- | ------------------------------------------------------- |
| DATA      | Keyword to begin the data definition.                   |
| 5, 10, 15 | Specifies the values to be stored, separated by commas. |

#### **READ Statement**

The `READ` statement is used to read values from a `DATA` statement and assign them to variables.

Here's a table that breaks down each token in a `READ` statement:

| Token   | Description                                               |
| ------- | --------------------------------------------------------- |
| READ    | Keyword to begin reading data.                            |
| A, B, C | Specifies the variables to which the values are assigned. |

#### **RESTORE Statement**

The `RESTORE` statement is used to reset the data pointer, allowing the program to read the data items from the beginning or from a specific line number.

Here's a table that breaks down each token in a `RESTORE` statement:

| Token   | Description                        |
| ------- | ---------------------------------- |
| RESTORE | Keyword to reset the data pointer. |

This section provides a detailed overview of the `DATA`, `READ`, and `RESTORE` statements in BASIC, focusing on their implementation in the C64. It includes a combined example and individual breakdowns for each statement.

## **Usage**

The `DATA`, `READ`, and `RESTORE` statements in C64 BASIC collectively provide a mechanism for defining, reading, and managing constant values within a program. The `DATA` statement is used to define a series of values, the `READ` statement reads these values into variables, and the `RESTORE` statement controls the reading process by resetting the data pointer.

> **Note:** A unique aspect of the C64 implementation is that the `RESTORE` statement can be used with or without a line number, providing additional control over the reading process and distinguishing the C64 from other versions of BASIC at the time.

### **Assigning Numeric and String Values**

You can use the `DATA` and `READ` statements to define and read both numeric and string values:

```basic
10 DATA 5, "John", 15
20 READ A, NAME$, C
30 PRINT A; " "; NAME$; " "; C
```

**Output**

```
5 John 15
```

### **Resetting the Data Pointer**

The `RESTORE` statement allows you to reset the data pointer and reread values:

```basic
10 DATA 5, 10, 15
20 READ A, B, C
30 PRINT A, B, C
40 RESTORE
50 READ A, B, C
60 PRINT A, B, C
```

**Output**

```
5 10 15
5 10 15
```

### **Reading Specific Data Lines**

You can use the `RESTORE` statement with a line number to read specific data lines:

```basic
10 DATA 5, 10, 15
20 DATA 20, 25, 30
30 RESTORE 20
40 READ A, B, C
50 PRINT A, B, C
```

**Output**

```
20 25 30
```

These examples demonstrate the versatility and functionality of the `DATA`, `READ`, and `RESTORE` statements in C64 BASIC. Together, they offer a powerful way to manage constant values within a program, with features that set the C64 implementation apart.

Certainly, Jesse! Here's the **Special Use Cases** section, focusing on the unique and flexible ways to work with the `DATA`, `READ`, and `RESTORE` statements in C64 BASIC.

## **Special Use Cases**

The `DATA`, `READ`, and `RESTORE` statements in C64 BASIC not only provide fundamental functionalities but also allow for some special use cases. These unique applications enhance the flexibility and power of handling constant values within a program.

### **Using DATA with Mixed Types**

The `DATA` statement in C64 BASIC allows for defining a series of values with mixed types, such as numbers and strings, in the same line:

```basic
10 DATA 5, "Apple", 10, "Banana"
20 READ A, FRUIT1$, B, FRUIT2$
30 PRINT A; " "; FRUIT1$; " "; B; " "; FRUIT2$
```

**Output**

```
5 Apple 10 Banana
```

### **RESTORE with Specific Line Numbers**

The `RESTORE` statement can be used with a specific line number to reset the data pointer to a particular `DATA` statement. This allows for selective reading of data:

```basic
10 DATA 1, 2, 3
20 DATA 4, 5, 6
30 RESTORE 20
40 READ A, B, C
50 PRINT A, B, C
```

**Output**

```
4 5 6
```

### **Reading Data in Different Parts of the Program**

The `DATA` statement's values can be read in different parts of the program, allowing for modular and flexible data handling:

```basic
10 DATA 5, 10
20 READ A
30 PRINT A
40 READ B
50 PRINT B
```

**Output**

```
5
10
```

### **Using RESTORE to Reuse Data**

The `RESTORE` statement can be used to reset the data pointer, allowing for the reuse of the same data in different parts of the program:

```basic
10 DATA 5, 10
20 READ A, B
30 PRINT A, B
40 RESTORE
50 READ C, D
60 PRINT C, D
```

**Output**

```
5 10
5 10
```

These special use cases demonstrate the adaptability and power of the `DATA`, `READ`, and `RESTORE` statements in C64 BASIC. They allow for various assignments and operations that can be tailored to specific programming needs, showcasing the depth and flexibility of these commands in the C64 implementation.

## **Error Handling**

The `DATA`, `READ`, and `RESTORE` statements in C64 BASIC are subject to various errors that may occur during execution. The following table outlines the possible errors, their descriptions, and corresponding error message templates:

| Error             | Description                                                  | Error Message                  |
| ----------------- | ------------------------------------------------------------ | ------------------------------ |
| SYNTAX ERROR      | Mismatch between variable type, invalid data, illegal quantity, or incorrect syntax in statements | `?SYNTAX ERROR IN <line>`      |
| OUT OF DATA ERROR | Attempt to read more values than available                   | `?OUT OF DATA ERROR IN <line>` |

### **Type Mismatch**

This error occurs when there is a mismatch between the variable type and the assigned value during a `READ` operation.

```basic
10 DATA "Apple", 10
20 READ A, B$  REM Error: Syntax Error
```

**Output**

```
?SYNTAX ERROR IN 10
```

### **Out of Data**

This error occurs when a `READ` statement attempts to read more values than are available in the `DATA` statements.

```basic
10 DATA 5, 10
20 READ A, B, C  REM Error: Out of Data
```

**Output**

```
?OUT OF DATA ERROR IN 20
```

### **Missing Commas in DATA and READ**

Syntax errors can occur in various ways, such as incorrect usage of the `DATA` or `READ` statements. In this case, the missing commas cause the variable to be uninitialized, resulting in a value of 0.

```basic
10 DATA 5,10,15
20 READ A B C
30 PRINT A  REM Output: 0
```

**Output**

```
0
```

### **Invalid Data in DATA Statement**

This error occurs when the `DATA` statement contains invalid data that cannot be read.

```basic
10 DATA "5, 10, 15"  REM Error: Syntax Error
20 READ A, B, C
```

**Output**

```
?SYNTAX ERROR IN 10
```

### **Illegal Quantity in RESTORE Statement**

This error occurs when the `RESTORE` statement is used with a line number that does not correspond to a `DATA` statement.

```basic
10 DATA 5, 10, 15
20 RESTORE 30  REM Error: Syntax Error
```

**Output**

```
?SYNTAX ERROR IN 20
```

These error scenarios cover a wide range of potential issues that may arise when working with the `DATA`, `READ`, and `RESTORE` statements in C64 BASIC. By recognizing and understanding these errors, developers can write more resilient code and handle unexpected situations effectively.

Certainly! Here's a section that focuses on the `DATA`, `READ`, and `RESTORE` commands in BASIC, particularly for the C64 implementation, following the format you provided:

### **Lexer and Parser Rules**

The `DATA`, `READ`, and `RESTORE` commands in BASIC are used to manage data within a program. The `DATA` command is used to embed data within the program, the `READ` command is used to read data from the `DATA` statements, and the `RESTORE` command is used to reset the data pointer to a specific line or the beginning of the program.

Here are the relevant parts of the ANTLR grammar that pertain to these constructs:

```antlr
datastmt
   : DATA datum (COMMA datum?)*
   ;

datum
   : number
   | STRINGLITERAL
   ;

readstmt
   : READ varlist
   ;

restorestmt
   : RESTORE
   ;

DATA
   : 'DATA'
   ;

READ
   : 'READ'
   ;

RESTORE
   : 'RESTORE'
   ;
```

Here's a brief explanation of the relevant parts:

1. `datastmt`: This parser rule defines the syntax for the `DATA` command. It includes a list of data items (`datum`), which can be numbers or string literals, separated by commas.

2. `datum`: This rule defines the syntax for a single data item, which can be a number or a string literal.

3. `readstmt`: This rule defines the syntax for the `READ` command, which reads data into a list of variables (`varlist`).

4. `restorestmt`: This rule defines the syntax for the `RESTORE` command, which resets the data pointer.

5. `DATA`, `READ`, `RESTORE`: These lexer rules define the respective keywords used in these constructs. They are recognized as tokens by the lexer.

By focusing on these specific parts of the grammar, you can see how the `DATA`, `READ`, and `RESTORE` constructs are represented in the ANTLR grammar and how the parser processes these constructs when analyzing BASIC code.

These commands play a crucial role in handling data within BASIC programs, allowing developers to embed data, read it into variables, and control the data pointer. The grammar rules provide a clear and concise way to define the syntax for these commands, reflecting the unique characteristics of the C64 implementation.
