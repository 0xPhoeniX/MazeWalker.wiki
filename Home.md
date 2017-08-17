## Dealing with code and data mix

Mixing code and data could be frequently spotted during malware analysis. One of the ways to do it is to use `call` instruction:

<p align="center"><img src="images/code_data.png"/></p>

This mixture, drives IDA analysis crazy making static analysis harder. In this current version of MazeWalker (v. 0.2), I implemented one possible way to help IDA analyzer to produce a more readable results:

<p align="center"><img src="images/code_data_fix.png"/></p>

Each "problematic" `call` instruction is basicaly replaced with `push` and `jmp` instructions creating the link to the next execution block:

<p align="center"><img src="images/code_data_link.png"/></p>

I think it's a nice compromise between readability and original data preservation.

### Behind the scenes

Basic block is a piece of code that has one enter and one exit. There are no jumps in or out in the middle of each basic block. MazeTracer exploits exactly that idea. When data mixed with code in the above way, the next instruction after the problematic `call` will not be present in any monitored basic block. Every such `call` is marked and fixed afterwards in IDA.

### Manual help

Automatic fixes are done only to the executed portion of the IDB while leaving unfixed the complimentary (unexecuted) part of the code. Right now I do not have any automatic way to fix this, but only a manual one:

<p align="center"><img src="images/code_data_manual.png"/></p>

Creating the same result:

<p align="center"><img src="images/code_data_manual_fix.png"/></p>