A **cartridge** is a single text file used to define all the program and all the data that will be executed.

It is defined by sections:

* `Name: <name of the cartridge>`
Used to define a visible name when loading the cartridge

* `Start {` ... `}`
Some code that will be executed only once when the program starts.

* `Update {` ... `}`
This code will be execute every frame

* 'Data {' ... '}'
Defiunition of a few parameters (screen size and Ram size) and all the data in the Rom

Also `functions` are defined as sections. With a sintax like:
* `#functionName(parameter1, parameter2, ...) {` ... `}`

Check the (FIXME)Functions section for more details