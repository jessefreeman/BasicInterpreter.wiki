Here is an outline of how the `DIM` command works in BASIC, particularly focusing on the C64 implementation, its usage, and any unique quirks compared to other BASIC implementations.

## **Implementation**

In BASIC, the `DIM` command is used to declare the dimensions of an array. This command allows the programmer to specify the size of an array, which can then be used to store multiple values.

Here's a simple example of using the `DIM` command to declare a one-dimensional array with 10 elements:

```basic
10 DIM A(10)
20 FOR I = 1 TO 10
30   A(I) = I * 2
40 NEXT I
```

Here's a table that breaks down each token in a `DIM` statement, along with a description of each token:

| Token | Description                                            |
| ----- | ------------------------------------------------------ |
| DIM   | Keyword to begin an array declaration.                 |
| A(10) | Specifies the variable name and the size of the array. |

In this example, the array `A` is declared with 10 elements, and a `FOR` loop is used to assign values to each element in the array. The `DIM` keyword is essential for declaring the array and specifying its size.

## **Usage**

The `DIM` command is essential in BASIC programming for declaring arrays, allowing for the storage of multiple values in a single variable. It's used to define the size of an array, which can then be used to store and manipulate data throughout the program. In C64 BASIC, the `DIM` command is the primary way to declare arrays, both one-dimensional and multi-dimensional.

> **Note:** In C64 BASIC, the `DIM` command must be used to declare an array before it can be accessed. Attempting to access an undeclared array will result in an error. This requirement ensures that the array's size is explicitly defined, preventing unexpected behavior or errors in the program.

Here are some examples of using the `DIM` command in different scenarios:

### **Declaring a One-Dimensional Array**

You can use the `DIM` command to declare a one-dimensional array. Here's an example:

```basic
10 DIM A(5)
20 FOR I = 1 TO 5
30   A(I) = I
40 NEXT I
50 PRINT A(3)
```

**Output**

```
3
```

In this example, a one-dimensional array `A` with 5 elements is declared, and values are assigned to each element.

### **Declaring a Multi-Dimensional Array**

The `DIM` command can also be used to declare a multi-dimensional array:

```basic
10 DIM B(3, 3)
20 FOR I = 1 TO 3
30   FOR J = 1 TO 3
40     B(I, J) = I * J
50   NEXT J
60 NEXT I
70 PRINT B(2, 2)
```

**Output**

```
4
```

Here, a two-dimensional array `B` with 3 rows and 3 columns is declared, and values are assigned to each element.

### **Re-Dimensioning an Array**

In some implementations of BASIC, including C64, you can use the `DIM` command to re-dimension an existing array. However, this will erase the existing values:

```basic
10 DIM C(5)
20 C(3) = 9
30 DIM C(10)
40 PRINT C(3)
```

**Output**

```
0
```

In this example, the array `C` is initially declared with 5 elements, and then re-dimensioned to 10 elements. The value previously assigned to `C(3)` is erased.

These examples demonstrate the functionality and importance of the `DIM` command in C64 BASIC, allowing for the declaration and manipulation of arrays.

## **Special Use Cases**

The `DIM` command in C64 BASIC offers some unique and flexible ways to work with arrays. Here are some special use cases:

### **Declaring Arrays with Variable Dimensions**

You can declare arrays with dimensions determined by variables:

```basic
10 N = 5
20 DIM A(N)
30 FOR I = 1 TO N
40   A(I) = I * 2
50 NEXT I
60 PRINT A(4)
```

**Output**

```
8
```

In this example, the size of the array `A` is determined by the value of the variable `N`.

### **Using Arrays in Functions and Expressions**

Arrays can be used in conjunction with mathematical expressions and built-in functions:

```basic
10 DIM X(5)
20 FOR I = 1 TO 5
30   X(I) = SIN(I) * 10
40 NEXT I
50 PRINT X(3)
```

**Output**

```
8.71557427
```

In this example, the `DIM` command uses the `SIN` function to assign calculated values to the array `X`.

### **Multi-Dimensional Arrays with Variable Dimensions**

You can declare multi-dimensional arrays with variable dimensions:

```basic
10 M = 3
20 N = 3
30 DIM B(M, N)
40 FOR I = 1 TO M
50   FOR J = 1 TO N
60     B(I, J) = I * J
70   NEXT J
80 NEXT I
90 PRINT B(2, 2)
```

**Output**

```
4
```

Here, the dimensions of the two-dimensional array `B` are determined by the values of the variables `M` and `N`.

### **Re-Dimensioning Arrays with Different Sizes**

You can re-dimension an existing array to a different size, both increasing and decreasing:

```basic
10 DIM C(5)
20 C(3) = 9
30 DIM C(3)
40 DIM C(10)
50 PRINT C(3)
```

**Output**

```
0
```

In this example, the array `C` is initially declared with 5 elements, then re-dimensioned to 3 elements, and finally to 10 elements. The values are erased with each re-dimensioning.

These special use cases demonstrate the flexibility and power of the `DIM` command in C64 BASIC, allowing for various declarations and manipulations of arrays.

## **DIM Error Handling**

When working with the `DIM` command in Commodore 64 BASIC, it's essential to be aware of potential errors that may occur during execution. Here's a detailed table outlining various `DIM` errors, their descriptions, and corresponding error message templates:

| Error                  | Description                                        | Error Message                       |
| ---------------------- | -------------------------------------------------- | ----------------------------------- |
| ILLEGAL QUANTITY ERROR | Invalid dimension size or negative value           | `?ILLEGAL QUANTITY ERROR IN <line>` |
| OUT OF MEMORY ERROR    | Insufficient memory to allocate the array          | `?OUT OF MEMORY ERROR IN <line>`    |
| REDIM'D ARRAY ERROR    | Re-dimensioning an array that has not been cleared | `?REDIM'D ARRAY ERROR IN <line>`    |

### **ILLEGAL QUANTITY ERROR**

This error occurs when there is an invalid or negative value for the dimension size.

```basic
10 DIM A(-5)  REM Error: Illegal Quantity
```

**Output:**

```
?ILLEGAL QUANTITY ERROR IN 10
```

### **OUT OF MEMORY ERROR**

The out of memory error occurs when there is insufficient memory to allocate the requested array size.

```basic
10 DIM B(100000)  REM Error: Out of Memory
```

**Output:**

```
?OUT OF MEMORY ERROR IN 10
```

### **REDIM'D ARRAY ERROR**

This error occurs when attempting to re-dimension an array that has not been cleared.

```basic
10 DIM C(5)
20 C(3) = 9
30 DIM C(3)  REM Error: Redim'd Array
```

**Output:**

```
?REDIM'D ARRAY ERROR IN 10
```

Understanding these error scenarios helps write robust code and handle potential issues that may arise when using the `DIM` command. It ensures that the arrays are declared and manipulated correctly, adhering to the constraints and limitations of C64 BASIC.

### **Lexer and Parser Rules**

The `DIM` command in BASIC is used to declare the dimensions of an array. It allows developers to specify the size of an array, which can then be used to store multiple values. This command is essential for managing data structures within a BASIC program.

Here are the relevant parts of the ANTLR grammar that pertain to the `DIM` constructs:

```antlr
dimstmt
   : DIM varlist
   ;

varlist
   : vardecl (COMMA vardecl)*
   ;

vardecl
   : var_ (LPAREN exprlist RPAREN)*
   ;

DIM
   : 'DIM'
   ;
```

Here's a brief explanation of the relevant parts:

1. `dimstmt`: This parser rule defines the syntax for the `DIM` command. It includes a list of variable declarations (`varlist`), each specifying the dimensions of an array.

2. `varlist`: This rule defines the syntax for a list of variable declarations, separated by commas.

3. `vardecl`: This rule defines the syntax for declaring a variable, including its name and optional dimensions specified within parentheses.

4. `DIM`: This lexer rule defines the `DIM` keyword used in this construct. It is recognized as a token by the lexer.

By focusing on these specific parts of the grammar, you can see how the `DIM` constructs are represented in the ANTLR grammar and how the parser processes these constructs when analyzing BASIC code.

The `DIM` command provides a way to declare arrays in BASIC, allowing for more complex data handling and manipulation. The grammar rules capture the syntax of this command, reflecting its functionality and usage in the C64 implementation.
