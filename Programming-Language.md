# Programming Language
The _native_ language for the **RGE** is a custom language similar to **C** with some **BASIC** items inside.

It is a simplified language, and it is executed in the main cycles of the engine (`Start` and `Update`)

Language is **NOT** case-sensitive.


## Statememnts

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
* ** + ** add
* ** - ** subtract
* ** \ *** multiply
* ** / ** divide
* ** % ** modulo
* ** & ** and
* ** | ** or
* ** ^ ** xor


## Assignments

## if (expression)  { code }

## if (expression)  { code } else { code }

## while (expression)  { code }

