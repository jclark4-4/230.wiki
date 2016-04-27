# TO DO
1. Increase ALU selector bit (pending review)
2. Match ALU operations to the control unit codes. **-Task Completed**
3. Complete report for phase II

### Assembler:
1. two new exception need to be added to the program. No such register exception, and can't write to r0 exception.
2. set up locations for handling flag instructions
3. finish conversions
4. determine how to pull from hash tables effectively.


### FOR PHASE IV:
1. CONNECT THE PROGRAM TO THE BOARD SO WE CAN SEE IT
2. MAKE A PS
3. TEST THE MOTHERFUCKING SHIT OUT OF IT
4. Make it run continuously
5. the load and store are flipped with source and destination always
-- xxxxxxxxxx SRC DST Imm X

4/20
Check MuxMA
Determine why upper four bits are never 1

4/25
LD : Source Dest
STW : Dest Source

4/27
-For the instructions on phase 5 do the follow:

1. Load in each of the IO devices on the drumset (timer, restart bits, and done bits)

2. Load a measure into a register and store it into the measure location (C000)

3. Check if the done bit is set to 1, and if it is, jump to the end of the program

4. Check if the restart bit. If it is 1 then jump to another loop in which 1 is added to the register that loads measures and jump back to stage 2

5. Otherwise jump back and keep executing the measure bits

# Questions & Ideas
1.More complex ALU and selector bit size. ALU with more functions for bonus points?(TA review) **Yes if we add more functions we need a larger multiplexor and larger selector bit**

2.Functionality of control unit the same, so what to do with PS register? (ask TA) **PS is longer term storage of the flags for multiple instructions, while ALU flags are from any time you call the ALU *Only need to worry about this for part 4.**.

3.VHDL of given file "Immediate" error for "immed(6)...," why is bit out of range, should this value be changed?(ask TA) **Changing it to 4 was the right solustion**.

4.MuxC

5.Link

6.Load/Store help

7.Write Back

8.How to connect the board via wires?

9.What is the reason for mux suggestion. data flow question. from control unit to memory or from memory to control unit?

# Edit History
[Click here to view edit table](https://docs.google.com/spreadsheets/d/1Jl8brk-ZsdVph3qcudLrXtLExZWMVhbK9t5Gm0T3mXM/edit?usp=sharing)

# Progress Report & Document
ALU is verified as fully functioning, Completion of phase II processor can handle basic instructions.

[Documentation for Project](https://docs.google.com/document/d/1bEwJneL1OjbeFG3gz2Ssp6he0zCCi780YGH6IcxBL_E/edit?usp=sharing)

# Potential Errors
1. ALU selection - _currently fine_
2. 4 bit registor for PS set up. _currently fine_
3. Immediate register input out of range. _verified as proper solution_
4. writing back?

## Reporting Notes and Info:

To get the speed, change the intervals in model Sims until the processor breaks.
