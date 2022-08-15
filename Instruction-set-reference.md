The assembly language for Cheese has 30 instructions.  Here they are, organized by "opcode" (the numbers that represent those instructions in the compiled binary).

## 0. DONE
This tells Cheese the program is done running.  Kind of like "return" in most programming/scripting languages.

## 1. PUSH
Put a new number on top of the data stack

## 2. POP
Remove the number at the top of the data stack

## 3. DUP
PUSHes a copy (a "DUPlicate") of what's at the top of the data stack

## 4. ADD #<number>
Adds number to the number at the top of the data stack.  For example:

```
PUSH 3
ADD #4
```
The number at the top of the stack is now 7.

## 5. SUB #<number>
Same idea, except that it subtracts

## 6. MUL #<number>
Same idea, except that it multiplies

## 7. DIV #<number>
Same idea, except that it divides

## 8. MOD #<number>
Same idea, except that it puts the remainder (or "Modulus" in Ancient Rome and probably other countries today) on the data stack

## 9. JUMP <addr>
Moves the program to position addr in the program stack

## 10. JNE <addr>
Does a JUMP if the number on top of the stack is not zero

## 11. JEQ <addr>
Does a JUMP if the number on top of the stack is zero

## 12. BNE <addr>
Does a JUMP relative to the current position (so + or - some blocks, not an absolute address) if the top of the stack is not zero.  Other assembly languages (at least 6502) call this "branching" which is where the B comes from.

## 13. BEQ <addr>
Opposite of BNE - Branch if Not Equal (if the top of the stack is zero)

## 14. PRINT
Prints the number at the top of the data stack

## 15. ASC
Prints the ASCII character (well, probably Unicode too) represented by the number at the top of the data stack

## 16. PEEK <addr>
PUSH the number at addr (in the program stack) to the top of the data stack

## 17. POKE <addr>
PUSH the number at the top of the data stack to addr in the program stack.  This also does a `POP`.

## 18. STACK
Print the contents of the data stack

## 19 AFS
Add From Stack (`POP` the top 2 numbers, add them, and `PUSH` the result).  So for example, if you do:

```
PUSH 10
PUSH 10
AFS
```
The top number of the data stack will be 20.

## 20. SFS
Subtract From Stack

## 21. MFS
Multiply From Stack

## 22. DFS
Divide From Stack

## 23. RFS
Remainder ("Modulus") From Stack


## 24. ADD <addr>
Adds the number at memory address addr (in the program stack) to the top number on the data stack.  For example, if the start of the program does this:

```
PUSH 4
ADD 1
```

Then it will look at memory address 1 (the "4" in "PUSH 4") and add that to the 4 at the top of the data stack.  So the data stack will contain one number: 8.  To see which instructions are at which address, see the `SHRED` instruction below.

## 25. SUB <addr>
Same idea, except that it subtracts the number from the top number (so if your program is `PUSH 4` and then `SUB 1` the stack is just a zero).

## 26. MUL <addr>
Same idea, except that it multiplies

## 27. DIV <addr>
Same idea, except that it divides (so if you do `PUSH 3` and then `SUB 1` you get 1).  Division by zero will print an error.

## 28. MOD <addr>
Same idea, except that it puts the remainder ("Modulus") on the stack.

## 29. SYS <addr>
Runs a system command.  To accomplish this, addr should be the start of a string ending in zero.  For example:

```
PUSH 108
POKE 1000   // Data stack is empty, and address 1000 on the program stack is 108 (an "l" in ASCII)
PUSH 115
POKE 1001   // Same idea: now address 1001 is 115 (an "s").
SYS 1000    // Runs the "ls" command (assuming memory address 1002 is zero)

// Oh yeah, and comments are a thing in Cheese assembly.  This is what they look like :)
```

# Others

Some instructions are only available in interactive mode, because they don't make sense in a compiled program.

## RUN
Runs the program

## LIST
Shows your current program

## SHRED
Like `LIST` except that it also shows the memory addresses on the program stack

## NEW
Clears the program and data stacks

## EXIT
Exits Cheese
