# Programming Model

## ISA Registers

There are 16 ISA registers. These registers are duplicated for the 16 interrupt levels giving a total of 256 registers.

The registers can be accessed in pairs.

For the [[MUL]] and [[DIV]] instruction, the registers can be accessed as a 32 bit word. The groups are A/B, X/Y, Z/C and S/P. If B, Y, C or P is provided as an operand to these instructions then only part of the result is stored.

### Context Register

Context Register goes here

## CPU6 Hardware Registers

### Current Interrupt Level Register

### Map Register

### Register Index Register

### Data bus output register

### Machine Address Register

### Work Address Register

### Result Register

### ALU Flags Register

### Status Register

## AM2901 ISA Registers

### Register 6

Internal Status register.

| 8 | 7 6 5 | 4 | 3 2 1 |
| - | ----- | - | ----- |
| Trap on overflow | Current Map | Sign for big numbers | DMA Map |

### Register 9

Register Index copy, used to restore the register index if an interrupt condition overwrites it.

### Register 12/13

DMA Address Register

### Register 10/11

DMA Count Register

