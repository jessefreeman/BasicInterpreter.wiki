Here is an outline of how FOR NEXT loops work in BASIC, particularly focusing on the C64 implementation, its usage, and any unique quirks compared to other BASIC implementations.

## **Implementation**

In BASIC, `FOR NEXT` loops are used to execute a block of code repeatedly for a specified number of iterations. 

You start by defining a `FOR` statement, which includes a loop control variable, an initial value, an end value, and an optional step value. For example:

```basic
10 FOR I = 1 TO 5 STEP 2
20 REM Your code here
30 NEXT I
```

Here's a table that breaks down each token in a `FOR NEXT` loop, along with a description of each token:

| Token      | Description                                                  |
| ---------- | ------------------------------------------------------------ |
| FOR        | Begins a loop and specifies the loop control variable and range. |
| I = 1 TO 5 | Sets the initial value of the loop control variable and the range. |
| STEP 2     | Specifies the increment value for the loop control variable. |
| NEXT I     | Indicates the end of the loop and increments the loop variable. |

## Usage

`FOR NEXT` loops are widely used in BASIC for iterating over a range of values. They are particularly useful for tasks like printing sequences of numbers, processing arrays, or repeating actions a specific number of times.

To use a `FOR NEXT` loop in C64 BASIC, you follow these steps:

1. Define a `FOR` statement with the loop control variable, initial, end, and optional step values.
2. Write the code block you want to execute within the loop. This code will run for each iteration of the loop.
3. Place a `NEXT` statement after the code block, specifying the loop control variable used in the `FOR` statement.

Here's an example of a simple `FOR NEXT` loop in C64 BASIC:

```basic
10 FOR I = 1 TO 5
20 PRINT "Iteration: "; I
30 NEXT I
```

**Output**

```Iteration: 1
Iteration:  2
Iteration:  3
Iteration:  4
Iteration:  5
```

In this example, the loop control variable `I` starts at 1, increments by 1 in each iteration, and the loop continues until `I` reaches 10. The code block between lines 20 and 30 is executed for each iteration.

> **Quirks on C64:**
> The C64's implementation of BASIC had a few unique quirks when it comes to `FOR NEXT` loops:
>
> - **STEP Value:** In C64 BASIC, the `STEP` value is optional. If omitted, the loop control variable will increment by 1 in each iteration. This differs from some other BASIC implementations where omitting the `STEP` value means the loop won't execute.
>
> - **Integer Arithmetic:** C64 BASIC uses integer arithmetic, which means that fractional parts of numbers are truncated. This can affect loop behavior if you're relying on fractions.
>
> - **Speed and Optimization:** The C64 had limited memory and processing power. Efficient loop design was crucial to avoid slow execution. Unrolling loops or using loop optimization techniques could significantly improve performance.

Certainly, here's the information you requested:

### Backward Loop Example

You can achieve a backward loop by specifying a negative step value in the `FOR` statement. This will make the loop control variable decrease in each iteration. Here's an example of a backward loop using a `STEP -1`:

```basic
10 FOR I = 5 TO 1 STEP -1
20   PRINT "Countdown: "; I
30 NEXT I
```

**Output**

```
Countdown:  5
Countdown:  4
Countdown:  3
Countdown:  2
Countdown:  1
```

In this example, the loop control variable `I` starts at 5 and decreases by 1 in each iteration until it reaches 1.

### **Dynamic Loop Parameters**

On the Commodore 64, you cannot use a variable as the value in the `TO` clause of a `FOR` loop. The `TO` value must be a constant numerical value.

```basic
10 INPUT "Enter loop limit: "; Limit
20 FOR I = 1 TO Limit
30   PRINT I
40 NEXT I
```

**Output (Enter 4)**

```
1
2
3
4
```

### Nested Loops

Nested loops involve placing one loop inside another. They're useful when you need to iterate through combinations of values. Here's an example of a nested loop:

```basic
10 FOR I = 1 TO 5
20   FOR J = 1 TO 3
30     PRINT I; ","; J
40   NEXT J
50 NEXT I
```

**Output**

```1,1
1 , 1
1 , 2
1 , 3
2 , 1
2 , 2
2 , 3
3 , 1
3 , 2
3 , 3
4 , 1
4 , 2
4 , 3
5 , 1
5 , 2
5 , 3
```

In this example, the outer loop runs from 1 to 5, and for each outer loop iteration, the inner loop runs from 1 to 3. This results in a total of 15 iterations.

### *Loop Control Variable Manipulation**

Now, let's talk about manipulating the loop control variable itself to achieve specific patterns or optimizations.

```basic
10 FOR I = 1 TO 5
20   PRINT I
30   I = I + 1
40 NEXT I
```

**Output:**

```
1
3
5
```

### Multiple Loop Control Variables

You can use multiple loop control variables in a single `FOR NEXT` loop. This can be useful when iterating over multi-dimensional arrays or handling complex patterns:

```basic
10 FOR X = 1 TO 3
20   FOR Y = 1 TO 4
30     PRINT "X:"; X; " Y:"; Y
40   NEXT Y
50 NEXT X
```

**Output**

```X:1 Y:1
X: 1  Y: 1
X: 1  Y: 2
X: 1  Y: 3
X: 1  Y: 4
X: 2  Y: 1
X: 2  Y: 2
X: 2  Y: 3
X: 2  Y: 4
X: 3  Y: 1
X: 3  Y: 2
X: 3  Y: 3
X: 3  Y: 4
```

Here, we have two loop control variables, `X` and `Y`, that iterate through a 3x4 grid.

### Update Two Variables Simultaneously

```basic
10 FOR I = 1 TO 5
20   FOR J = 1 TO 3
30     PRINT I,J
40   NEXT J, I
```

**Output:**

```
 1  1
 1  2
 1  3
 2  1
 2  2
 2  3
 3  1
 3  2
 3  3
 4  1
 4  2
 4  3
 5  1
 5  2
 5  3
```

In this example, the outer loop (`I`) runs from 1 to 5, and for each iteration of the outer loop, the inner loop (`J`) runs from 1 to 3. The `PRINT` statement outputs the values of both `I` and `J`.

Now, let's discuss the consequences of reversing the order of the `NEXT` statements in line 40:

```basic
10 FOR I = 1 TO 5
20   FOR J = 1 TO 3
30     PRINT I,J
40   NEXT I, J
```

Output:

``` 1  1
 1  1
 2  1
 3  1
 4  1
 5  1
?NEXT WITHOUT FOR ERROR IN 40
```

When the order of the `NEXT` statements is reversed, it will lead to an error in line 40 because the outer loop variable `I` would have already reached its upper limit (5) when the inner loop variable `J` is still being incremented. This results in a "NEXT without FOR" error, as you mentioned.

This error occurs because the inner loop depends on the value of the outer loop variable, and by the time the inner loop finishes, the outer loop variable has already exceeded its limit. The BASIC interpreter expects a `NEXT` statement for each `FOR` statement in the reverse order they were encountered.

To avoid this error, keeping the NEXT statements in the correct order is essential, corresponding to the order in which the loop control variables are defined in the `FOR` statements.

> **Tips and Tricks for Efficient Loops**
>
> Efficient loop design is crucial, especially on systems like the C64 with limited resources. Here are some tips and tricks:
>
> - **Reduce Redundant Calculations:** If a value within the loop doesn't change during iterations, calculate it before the loop and store it in a variable.
>   
> - **Move Invariant Code:** Code that doesn't depend on the loop's control variable should be placed outside the loop to avoid redundant execution.
>
> - **Unroll Loops:** For small loops, manually duplicate the loop body code to reduce the overhead from loop control.
>
> - **Use PEEK and POKE:** On systems like the C64, using PEEK and POKE can be more efficient for array manipulation than relying solely on built-in BASIC commands.
>

## **Exiting a FOR NEXT Loop**

In situations where you need to exit a `FOR NEXT` loop prematurely, you can use the `GOTO` statement to redirect the program flow to a specific line. This allows you to control the program's behavior and terminate the loop under certain conditions. Here's an example of how to use the `GOTO` statement to exit a loop and display an "Exit" message:

```basic
10 FOR I = 1 TO 10
20   IF I = 5 THEN GOTO 50
30   PRINT "Iteration: "; I
40 NEXT I
50 PRINT "Loop exited"
```

**Output:**

```
Iteration:  1
Iteration:  2
Iteration:  3
Iteration:  4
Loop exited
```

Now let's look an example where we jump to the `NEXT` statment on line 30 instead of the `PRINT` on line 40.

```basic
10 FOR I = 1 TO 10
20   IF I = 5 THEN GOTO 40
30   PRINT "Iteration: "; I
40 NEXT I
50 PRINT "Loop exited"
```

**Output:**

```
Iteration:  1
Iteration:  2
Iteration:  3
Iteration:  4
Iteration:  5
Iteration:  6
Iteration:  7
Iteration:  8
Iteration:  9
Iteration:  10
Loop exited
```

It might seem counterintuitive that the code still outputs all 10 iterations, even though there's a `GOTO` statement that appears to redirect the program flow to line 40 when `I` equals 5. However, this behavior can be explained by how the `GOTO` statement interacts with the `FOR NEXT` loop structure.



**Nested Loops with the Same Variable Name on the C64**: The Commodore 64's BASIC interpreter did not support nested loops using the same loop variable name. If you attempted to nest loops with the same variable name, the inner loop would overwrite the outer loop's control variable, and the behavior would be undefined. So, in the context of emulating C64 behavior, you wouldn't need to support this feature.

TODO Need an example for this

## For Next Error Handling

When working with `FOR NEXT` loops in Commodore 64 BASIC, it's essential to anticipate potential errors during their execution. Here's a detailed table outlining the various `FOR NEXT` errors, their descriptions, and corresponding error message templates:

| Error            | Description                                              | Error Message             |
| ---------------- | -------------------------------------------------------- | ------------------------- |
| NEXT WITHOUT FOR | `NEXT` statement without a corresponding `FOR` statement | `?NEXT WITHOUT FOR ERROR` |
| SYNTAX ERROR     | Syntax error in `FOR NEXT` statement                     | `?SYNTAX ERROR IN <line>` |

Now, let's delve into each error scenario with examples that include the actual error message template:

### **NEXT WITHOUT FOR**

This error occurs when the `NEXT` statement lacks a corresponding `FOR`.

```basic
10 FOR I = 1 TO 5
20 PRINT "Iteration: "; I
30 NEXT I
40 NEXT I  REM Error: NEXT without FOR
```

**Output:**

```
Iteration: 1
Iteration: 2
Iteration: 3
Iteration: 4
?NEXT WITHOUT FOR ERROR IN 40
```

### **SYNTAX ERROR**

The syntax error occurs due to incorrect usage of `FOR NEXT` statements.

```basic
10 FOR I = 1 TO 5
20 PRINT "Iteration: "; I
30 NEXT  REM Syntax Error
```

**Output (before error):**
```
Iteration: 1
?SYNTAX ERROR IN 30
```

### **Missing `NEXT` Statement**

If you forget a `NEXT` statement for a loop, the loop will execute only once, and the program will continue as if the loop is completed. No error will be thrown. However, this can lead to unexpected behavior in your program.

```basic
10 FOR I = 1 TO 5
20 PRINT "Iteration: "; I
30 REM Missing NEXT statement for I
40 PRINT "End of loop"
```

**Output:**
```
Iteration: 1
End of loop
```

### **Mismatched Nested Loops**

Mismatched nested loops occur when the number of `FOR` and `NEXT` statements do not match in nested loops. This can result in unintended behavior and errors.

```basic
10 FOR I = 1 TO 3
20   FOR J = 1 TO 2
30     PRINT I, J
40   NEXT I  REM Error: Mismatched nested loops
50 NEXT J
```

**Output:**

```
1 1
1 2
?SYNTAX ERROR IN 50
```

In the example above, the mismatched `NEXT I` statement results in a syntax error due to the incorrect placement within the inner loop.

### Loop Step of 0

Using a loop step of 0 in a `FOR` loop is not valid and will result in a syntax error. A step value of 0 would indicate that the loop control variable does not change between iterations, effectively leading to an infinite loop. Since the loop control variable must change to eventually meet the loop termination condition, a step value of 0 does not have a meaningful interpretation and is not allowed.

Here's an example of an invalid loop with a step of 0:

```basic
10 FOR I = 1 TO 10 STEP 0
20   PRINT I
30 NEXT I
```

**Output**

```
0
?SYNTAX ERROR IN 10
```

The syntax error is raised because a step value of 0 is not allowed in a `FOR` loop. It's important to use valid step values to ensure that the loop functions correctly and terminates as expected.

### **Lexer Rules**

Lexer rules are responsible for recognizing individual tokens in the input text. These tokens are the building blocks of your language. In your grammar, you have defined a wide range of tokens, such as keywords (`FOR`, `NEXT`, `PRINT`, etc.), operators (`+`, `-`, `*`, `/`, etc.), punctuation symbols (`()`, `,`, `:`, etc.), and more. Lexer rules are defined using regular expressions.

These are the relevant parts of the ANTLR grammar that pertain to the `FOR NEXT` loop constructs:

```antlr
forstmt1
   : FOR vardecl EQ expression TO expression (STEP expression)? (statement NEXT vardecl?)?
   ;

forstmt2
   : FOR vardecl EQ expression TO expression (STEP expression)?
   ;

nextstmt
   : NEXT (vardecl (',' vardecl)*)?
   ;

FOR
   : 'FOR'
   ;

TO
   : 'TO'
   ;

STEP
   : 'STEP'
   ;

NEXT
   : 'NEXT'
   ;
```

Here's a brief explanation of the relevant parts:

1. `forstmt1` and `forstmt2`: These parser rules define the syntax for `FOR` loops. `forstmt1` includes the `NEXT` statement for loop termination, and `forstmt2` is for simpler loops without the `NEXT` statement.

2. `nextstmt`: This parser rule defines the syntax for the `NEXT` statement, which indicates the end of a `FOR` loop. It can include one or more loop control variables.

3. `FOR`, `TO`, `STEP`, `NEXT`: These lexer rules define the respective keywords used in the `FOR NEXT` constructs. They are recognized as tokens by the lexer.

By focusing on these specific parts of the grammar, you can see how the `FOR NEXT` loop constructs are represented in the ANTLR grammar and how the parser processes these constructs when analyzing BASIC code.