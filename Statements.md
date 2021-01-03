This page lists all the possible statements for the language.

## Assignment, composed assignments
## If Else
## While
## For
## Expression Operators
## Conditional Operators
## Clr

## Write
`Write` is used to write some text on the screen.\
`Write(txt, x, y, color)`\
Writes the parameter `txt` on the screen at position `(x, y)` with the specified color. The background is unchanged and the size of the letters is 8x8 pixels.\
`Write(txt, x, y, color, backgroundColor)`\
Writes the parameter `txt` on the screen at position `(x, y)` with the specified color for the foreground and the background. The size of the letters is 8x8 pixels.\
`Write(txt, x, y, color, backgroundColor, size)`\
Writes the parameter `txt` on the screen at position `(x, y)` with the specified color for the foreground and the background.\
`mode` specifies the size and the format of the letters:
* 0 ⇒ 8x8 pixels (8 pixels font)
* 1 ⇒ 6x8 pixels (6 pixels font)
* 2 ⇒ 4x8 pixels by interpolating the 8x8 font
* 3 ⇒ 3x8 pixels by interpolating the 6x8 font


## Sprite
## Spen
## SPos
## SRot
## return
## increment and decrement
## wait
## destroy (texture)
## Screen
## Line
## Box
## Circle
## Frame
## DeltaTime (expression)
## Len (expression)
## PLen (expression)
## Key, KeyX, KeyY (Input system)
