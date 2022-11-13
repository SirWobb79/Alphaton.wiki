==Input==
Main input is separated into two. The '''MCL''' (Main Command Line) and the '''LCL''' (Loop Command Line). '''You can only write in the LCL if your code reaches an <code>O</code> command and the current cell value is NOT 0.'''


There is also input for more commands. 


The <code>r</code> function. A '''Min''' and '''Max''' for a random integer to be chose from. E.g.<code>MCL: r, Min: 1, Max: 10 | Output - Data Integer Tape: [9, 0, 0, ...], Current Data Integer: 1</code>.


<code>c</code> allows you to define the amount of memory you want. E.g.<code>MCL: c, Amount of cells: 3 | Output - Data integer Tape: [0, 0, 0, 0, 0] to [0, 0, 0]</code>

==Commands==
The commands are as follows:


<code>A</code>: Adds 1 to current integer.

<code>S</code>: Subtracts 1 from current integer.

<code>M</code>: Multiplies current integer by saved integer.

<code>D</code>: Floor divides current integer by saved integer.

<code>m</code>: Advanced math functions.

<code>r</code>: Asks for 2 integers. A random integer from the provided range will replace the current integer value.

<code>L</code>: Move to the next integer to the left.

<code>R</code>: Move to the next integer to the right.

<code>P</code>: Prints corrosponding letter of alphabet.

<code>p</code>: Prints current integer value.

<code>I</code>: Asks for a number. Number will replace current integer value.

<code>i</code>: Asks for a number. Number will be the selected value on tape.

<code>E</code>: Resets current integer to 0.

<code>s</code>: Saves current number to memory.

<code>l</code>: Loads saved number to current position, replacing the previous.

<code>e</code>: Clear saved string.

<code>Z</code>: Transfers current value to the left.

<code>X</code>: Transfers current value to the right.

<code>c</code>: Asks for a integer. Integer will be the no. of cells avaliable for memory.

<code>d</code> Asks for a float. Float will be time between instructions.

<code>O</code>: Opens loop if value of integer '''IS NOT''' 0.

<code>C</code>: Closes loop if value of integer '''IS''' 0.

(Loops are '''NOT''' stackable)

==Examples==
<code>MCL: AAARSS</code> will add 3 to cell 1, and subtract 2 from cell 2.


<code>MCL:ARARARALLLO | LCL: RC</code> will set cells 1-4 as non-zero, point at cell 1, then demonstrates the loop function by moving the cell pointer to the right until the cell it is on has a value of 0.


<code>MCL: AAAAAAAAAA AAAAAAAAAA AAAAAA|AAAAAAAAP|E|AAAAAP|AAAAAAAPP|AAAP|R|AAAAAAAAAA AAAAAAAAAA AAAAAA|AAAAAAAAAA AAAAAAAAAA AAAAAA|AP|E|AAAAAAAAAA AAAAAAAAAA AAAAAA|AAAAAAAAAA AAAAAAAAAA AAAP|E|AAAAAAAAAA AAAAAP|AAAP|SSSSSSP|SSSSSSSSP|R|AAAAAAAAAA AAAAAAAAAA AAAAAA|AAAAAAAAAA AAAAAAAAAA AAAAAA|AAAP</code> is the classic "Hello World!" program.

==Notes==
# A cell amount limit does not exist, but you only have '''15 cells as default'''.
# '''The LCL must have a <code>C</code> at the end''' or the loop will not work as intended.
# '''Spaces are ignored''' by the interpreter below. You can separate chunks of work with them.
# It is recommended to store a larger program externally as '''Alphaton is written in portions''', not all together. Especially if you need to use loops.
# '''Comments are virtually impossible''' due to the nature of the language.
# '''You don't need to waste memory'''. Since Alphaton 0.5, you can now tell the interpreter how many cells you want.

==Updates (v0.7+)==

===v0.7 - 12/Nov/2022===
# The interpreter does no longer fill the terminal with all of the cells, 5 cells is shown instead.
# New delay command: <code>d {float}</code>

===v0.8 - 13/Nov/2022===
# New string value (only one)
# <code>P</code> and <code>e</code> commands are different, with the latter being reworked entirely (clears string, not saved value). <code>P</code> Now also adds the character to the string (left to right) like adding to a stack.
# The pointer value has been removed with a more subtle way of showing the selected cell. I.e. <code>[0,0,>0<,0,0] and Cell No.: -1,0,>1<,2,3</code>.
# Up to 75 printable characters (previously 62).