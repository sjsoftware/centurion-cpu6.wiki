# Programming Model

## ISA Registers

There are 16 ISA registers. These registers are duplicated for the 16 interrupt levels giving a total of 256 registers.

The registers can be accessed in pairs for a 16 bit value.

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

The register file in the AM2901 ALUs contains specific registers which are accessed through the ISA.

Register 6, 10, 11, 12 and 13 are dedicated to specific functions. Register 9 must be set to the value of the Register Index if that needs to persist across DMA operation within an instruction execution.

### Register 6

Internal Status register.

| 7 | 6 5 4 | 3 | 2 1 0 |
| - | ----- | - | ----- |
| Trap on overflow | Current Map | Sign for big number results | DMA Map |

### Register 12/13

DMA Address Register 

### Register 10/11

DMA Count Register

### Register 9

Register Index copy, used to restore the register index if an interrupt condition overwrites it.

### Register 5/7

Used as source address for big number and memory operations

### Register 1/2

Used as destination address for big number and memory operations

### Register 3

Used as source/destination (confirm) count for big number and memory operations

### Register 8

Used as source/destination (confirm) count for big number and memory operations
