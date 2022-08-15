# Cheese

## Overview

This was a fun project I created in a week (unfortunately, it wasn't for one of those 7-day code challenges, cuz I would have nailed it lol).  Cheese is a "virtual machine" running a made-up instruction set I created.  It's also an assembly language, assembler, disassembler, and interactive prompt.  At the moment it only runs on Linux, but it's written in standard C (no OS-dependent code), so it could be ported to other systems.

## Command-line usage

I won't repeat the work I already did; for full command-line usage, all you need to enter is:

```
cd /path/where/you/cloned/this
./cheese please
```

## Important concepts

### Blocks and stacks
Yes, I could happily eat a whole block of cheese... did I just say that out loud?  All joking aside, I mean "blocks" as in building blocks.  A "block" in Cheese is a 16-bit number.  That is, a whole number greater than zero and less than 65536.  Blocks can be instructions or data, and they're stored in "stacks".

Stacks are what they sound like.  If you've ever played with building blocks, you probably know how they work.  You can put (`PUSH`) a block on top of a stack or take off (`POP`) the top block.  To do anything else would risk toppling the whole stack (thankfully not an issue in Cheese, but you get the idea).

### The two stacks of Cheese
Cheese has a "program stack" (where your code is stored) and a "data stack" (a stack the program stack controls).  If you've ever programmed in Forth, the data stack is a lot like what you use in Forth.  It's not your code - it's the data your code makes changes to.

### Interactive mode
If you run Cheese without passing in any further instructions, you will be greeted with the version number and a piece of cheese (lol).  That piece of cheese means the program is ready for you to start typing.  You can type any of the 30 instructions the machine supports, plus a few others that wouldn't work in a packed program.  I've included a complete reference in this wiki (though this my first shot at a GitHub wiki and I'm not sure yet how to add links to pages in the same wiki correctly).

### Program mode
Instead of running Cheese the way I just described, you can write your code in a text file, and then pack (compile) it.  Then, you can run it by passing it to Cheese (kind of like how you can run `python my-script.py` or `node my-script.js`, you can run `cheese my-program.kso`).  My convention has been to use the file extension ".asm" for source files (cuz nano's syntax highlighting for Assembly works well for Cheese) and ".kso" (lol) for packed files.  But that is not a must.  But Cheese can only run packed files.


