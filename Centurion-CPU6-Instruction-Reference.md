This is WIP, the instructions are the EE200 instructions, with stylized additions for the CPU6. At some stage I will disassemble the assembler (too late, it's already been done [here](https://github.com/leepivonka/0Centurion/blob/main/SOFTERM/P/XAssm.4.asm)) and update with the official CPU6 instruction set.

# Instruction Table

| |0|1|2|3|4|5|6|7|8|9|A|B|C|D|E|F|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|**0**|[[HLT]]|[[NOP]]|[[SF]]|[[RF]]|[[EI]]|[[DI]]|[[SL]]|[[RL]]|[[CL]]|[[RSR]]|[[RI]]|[[Illegal]]|[[SYN]]|[[PCX]]|[[DLY]]|[[RSV]]|
|**1**|[[BL]]|[[BNL]]|[[BF]]|[[BNF]]|[[BZ]]|[[BNZ]]|[[BM]]|[[BP]]|[[BGZ]]|[[BLE]]|[[BS1]]|[[BS2]]|[[BS3]]|[[BS4]]|[[BI]]|[[BCK]]|
|**2**|[[INRB]]|[[DCRB]]|[[CLRB]]|[[IVRB]]|[[SRRB]]|[[SLRB]]|[[RRRB]]|[[RLRB]]|INAB|DCAB|CLAB|IVAB|SRAB|SLAB|[[Page Table]]|[[DMA]]|
|**3**|[[INR]]/[[INC]]|[[DCR]]/[[DEC]]|[[CLR]]/[[CAD]]|[[IVR]]/[[IAD]]|[[SRR]]/[[SHR]]|[[SLR]]/[[SHL]]|[[RRR]]/[[RTR]]|[[RLR]]/[[RTL]]|INA|DCA|CLA|IVA|SRA|SLA|INX|DCX|
|**4**|ADDB|SUBB|ANDB|ORIB|OREB|XFRB|[[Big Number]]|[[Memory Block]]|AABB|SABB|NABB|XAXB|XAYB|XABB|XAZB|XASB|
|**5**|[[ADD]]|[[SUB]]|[[AND]]|[[ORI]]|[[ORE]]|[[XFR]]|[[EAO]]|[[DAO]]|AAB|SAB|NAB|XAX|XAY|XAB|XAZ|XAS|
|**6**|LDX|LDX|LDX|LDX|LDX|LDX|[[SVC]]|[[Memory Block]]|STX|STX|STX|STX|STX|STX|[[LST]]|[[SST]]|
|**7**|[[Illegal]]|JMP|JMP|JMP|JMP|JMP|[[EPE]]|MUL|DIV|JSR|JSR|JSR|JSR|JSR|[[STK]]|[[POP]]|
|**8**|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|[[DPE]]|[[Illegal]]|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|
|**9**|LDA|LDA|LDA|LDA|LDA|LDA|[[SOP]]|[[Illegal]]|LDA|LDA|LDA|LDA|LDA|LDA|LDA|LDA|
|**A**|STAB|STAB|STAB|STAB|STAB|STAB|[[SEP]]|[[Illegal]]|STAB|STAB|STAB|STAB|STAB|STAB|STAB|STAB|
|**B**|STA|STA|STA|STA|STA|STA|[[ECK]]|[[Illegal]]|STA|STA|STA|STA|STA|STA|STA|STA|
|**C**|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|[[DCK]]|[[Illegal]]|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|
|**D**|LDB|LDB|LDB|LDB|LDB|LDB|[[STR]]|[[SAR]]|LDB|LDB|LDB|LDB|LDB|LDB|LDB|LDB|
|**E**|STBB|STBB|STBB|STBB|STBB|STBB|[[LAR]]|[[Illegal]]|STBB|STBB|STBB|STBB|STBB|STBB|STBB|STBB|
|**F**|STB|STB|STB|STB|STB|STB|[[LIO]]/[[SIO]]|[[MVL]]|STB|STB|STB|STB|STB|STB|STB|STB|
