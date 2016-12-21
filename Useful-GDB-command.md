If you are testing dreamos with gdb, here a list of useful gdb commands:

* _symbol-file dreamos.img_ - will load the list of all dreamos symbols (function names, variables, etc.)
* _break functionname_ - Will set a breakpoint on the function functionname
* _break filename.c:X if (condition)_ - Will set a breakpoint on file filename.c, line X that will be fired when condition is true 
* _print variable_ - Print variable value
* _next_ - Go to next function 
* _step_ - Step to next line