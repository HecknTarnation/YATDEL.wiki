_`code`_ = case sensitive  
_`S`_ - Start  
_`E`_ - End  
_`Q`_ - Ends all pointers, regardless of any pointer's current state  
_`T`_ - new Thread/Pointer (runs the code in the next space, its direction will be set to *dir rule*)  
_`t`_ - new Thread/Pointer (runs the code in the next space, its direction will be set to *dir rule 2*)  
`=` - moves pointer horizontally  
`|` - moves pointer vertically  
 `<` - changes the pointer's current direction to left  
 `>` - changes the pointer's current direction to right  
_`*v`_ - changes the pointer's current direction to down  
 `^` - changes the pointer's current direction to up  
 `(` - stores the next code(which should be a value) into the thread's stack as a number representing a character, this will occur until a matching ) is found. The characters will be in reverse order on the stack (first character in = last character on the stack).  
 `#` - stores the next code(which should be a value) into the thread's stack as a number, this will occur until a matching # is found, note that both the ( and # should have the pointer going in the right (relative to the string or number) direction, so don't have the point flow down on top of the ending one for example. This will cause an error (ArrayIndexOutOfBounds). You may fix this in your own interpreter if you wish (the default one won't fix this).  
_`p`_ - pops the top value from the thread's stack (and gets rid of it)  
 `+` - adds the top value from the thread's stack to the next one in the stack (and pushes it onto the stack)  
 `-` - subtracts the top value from the thread's stack to the next one in the stack (and pushes it onto the stack)  
 `*` - multiply the top value from the thread's stack to the next one in the stack (and pushes it onto the stack)  
_`d`_ - divide the top value from the thread's stack to the next one in the stack (and pushes it onto the stack)  
 `%` - modulus the top value from the thread's stack to the next one in the stack (and pushes it onto the stack)  
_`I`_ - gets input from the console and pushes it to the pointer's stack  
_`O`_ - prints the top value from the thread's stack to the console (as a character)  
_`o`_ - prints the top value from the thread's stack to the console (as a number)  
 `'` - Goes one flow down in the flow stack  
 `"` - Goes a number of flows down in the flow stack, the number being the topmost value in the pointer's stack  
 `~` - Makes the pointer's top stack value negative  
_`C`_ - If the pointer's top stack value is positive the pointer will go to *dir rule*, else *dir rule 2* (doesn't pop stack)  
_`c`_ - If the pointer's top stack value is positive the pointer will go to *dir rule 2*, else *dir rule* (doesn't pop stack)  
 `\` - flow changer (Right <-> Down, Left <-> Up)  
 `/` - flow changer (Right <-> Up, Left <-> Down)  
 `@` - replaces a character on the flow (first value on stack = x, second = y, third = character)  
 `&` - pushes a random number between 0-100 to the stack  
 `?` - moves the pointer in a random direction  
 `$` - makes the pointer wait a specific amount of time (the first value on the stack, popped after) before moving again  
 `!` - duplicates the top value of the stack