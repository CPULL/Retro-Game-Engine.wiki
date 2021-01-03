# Programming Language
The _native_ language for the **RGE** is a custom language similar to **C** with some **BASIC** items inside.

It is a simplified language, and it is executed in the main cycles of the engine (`Start` and `Update`)

Language is **NOT** case-sensitive and can have only a single statement per line.

There is no _end of statement_ symbol like C, C++, C#, Java, etc.


## Statements

## Comments
C-style single line and multi-line comments are supported:\
`// single line comment`\
`/* multi`\
`line comment */`

### Native values
* int
* float
* string
* `null`

## Variables
Any sequence of letters and numbers up to 16 characters. It has to start with a letter.

A variable will hold a value and its type is automatic.

## Memory
[`expression`] to access to the byte in memory (RAM and ROM) at the address calculated by the expression

[`expression`@] to access to the int (4 bytes) in memory (RAM and ROM) at the address calculated by the expression

[`expression`@b] to access to the bytes in memory (RAM and ROM) at the address calculated by the expression (same as [`expression`])

[`expression`@i] to access to the int (4 bytes) in memory (RAM and ROM) at the address calculated by the expression (same as [`expression`@])

[`expression`@f] to access to the float (4 bytes) in memory (RAM and ROM) at the address calculated by the expression

[`expression`@s] to access to the string (variable number of bytes) in memory (RAM and ROM) at the address calculated by the expression


## Expressions
Any combination of literal values and variables and memory.
The final type is calculated by the operations. E.g. adding two `int` will produce an `int` adding an `int` and `float` will result as a `float`

Supported operators are:
* **+** add
* **-** subtract
* * multiply
* **/** divide
* **%** modulo
* **&** and
* **|** or
* **^** xor

## Casting
An expression can be casted to a different native format by adding the `_i`, `_b`, `_f`, `_s` statements just after the expression.

`12.75_i` will be transformed to the integer `12` and `12.75_s` will be transformed to the string `"12.75"`

Cast will always work, no errors or exceptions will be raised.

* `_i` cast expression to int
* `_b` cast expression to byte (cast first to int and then get only the least significant byte)
* `_f` cast expression to float 
* `_s` cast expression to string

## Assignments

## if (expression)  { code }

## if (expression)  { code } else { code }

## while (expression)  { code }

## write
`write(string, xpos, ypos, color)`
`write(string, xpos, ypos, color, backgroundColor)`
Write is used to write some text on the screen. Only a small subset of ASCII characters are supported.
If the background color is not specified, only foreground pixels will be rendered.
