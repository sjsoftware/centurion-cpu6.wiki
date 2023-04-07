This is WIP, the instructions are the EE200 instructions, with stylized additions for the CPU6. At some stage I will disassemble the assembler (too late, it's already been done [here](https://github.com/leepivonka/0Centurion/blob/main/SOFTERM/P/XAssm.4.asm)) and update with the official CPU6 instruction set.

# Instruction Table

| |0|1|2|3|4|5|6|7|8|9|A|B|C|D|E|F|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|**0**|[[HLT]]|[[NOP]]|[[SF]]|[[RF]]|[[EI]]|[[DI]]|[[SL]]|[[RL]]|[[CL]]|[[RSR]]|[[RI]]|[[Illegal]]|[[SYN]] (CPU6)|[[PCX]]|[[DLY]]|[[RSV]] (CPU6)|
|**1**|[[BL]]|[[BNL]]|[[BF]]|[[BNF]]|[[BZ]]|[[BNZ]]|[[BM]]|[[BP]]|[[BGZ]]|[[BLE]]|[[BS1]]|[[BS2]]|[[BS3]]|[[BS4]]|[[BI]] (CPU6)|[[BCK]] (CPU6)|
|**2**|[[INRB]]|[[DCRB]]|[[CLRB]]|[[IVRB]]|[[SRRB]]|[[SLRB]]|[[RRRB]]|[[RLRB]]|INAB|DCAB|CLAB|IVAB|SRAB|SLAB|[[Page Table]] (CPU6)|[[DMA]] (CPU5)|
|**3**|[[INR]]/[[INC]] (CPU6)|[[DCR]]/[[DEC]] (CPU6)|[[CLR]]/[[CAD]] (CPU6)|[[IVR]]/[[IAD]] (CPU6)|[[SRR]]/[[SHR]] (CPU6)|[[SLR]]/[[SHL]] (CPU6)|[[RRR]]/[[RTR]] (CPU6)|[[RLR]]/[[RTL]] (CPU6)|INA|DCA|CLA|IVA|SRA|SLA|INX|DCX|
|**4**|ADDB|SUBB|ANDB|ORIB|OREB|XFRB|[[Big Number]] (CPU6)|[[Memory Block]] (CPU6)|AABB|SABB|NABB|XAXB|XAYB|XABB|XAZB|XASB|
|**5**|[[ADD]]|[[SUB]]|[[AND]]|[[ORI]]|[[ORE]]|[[XFR]]|[[EAO]]|[[DAO]]|AAB|SAB|NAB|XAX|XAY|XAB|XAZ|XAS|
|**6**|LDX|LDX|LDX|LDX|LDX|LDX|[[SVC]]|[[Memory Block (Register)]] (CPU6)|STX|STX|STX|STX|STX|STX|[[LST]] (CPU6)|[[SST]] (CPU6)|
|**7**|[[Illegal]]|JMP|JMP|JMP|JMP|JMP|[[EPE]] (CPU6)|MUL (CPU6)|DIV (CPU6)|JSR|JSR|JSR|JSR|JSR|[[STK]] (CPU6)|[[POP]] (CPU6)|
|**8**|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|[[DPE]] (CPU6)|[[Illegal]]|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|LDAB|
|**9**|LDA|LDA|LDA|LDA|LDA|LDA|[[SOP]] (CPU6)|[[Illegal]]|LDA|LDA|LDA|LDA|LDA|LDA|LDA|LDA|
|**A**|STAB|STAB|STAB|STAB|STAB|STAB|[[SEP]] (CPU6)|[[Illegal]]|STAB|STAB|STAB|STAB|STAB|STAB|STAB|STAB|
|**B**|STA|STA|STA|STA|STA|STA|[[ECK]]|[[Illegal]]|STA|STA|STA|STA|STA|STA|STA|STA|
|**C**|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|[[DCK]]|[[Illegal]]|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|LDBB|
|**D**|LDB|LDB|LDB|LDB|LDB|LDB|[[STR]] (CPU6)|[[SAR]] (CPU6)|LDB|LDB|LDB|LDB|LDB|LDB|LDB|LDB|
|**E**|STBB|STBB|STBB|STBB|STBB|STBB|[[LAR]] (CPU6)|[[Illegal]]|STBB|STBB|STBB|STBB|STBB|STBB|STBB|STBB|
|**F**|STB|STB|STB|STB|STB|STB|[[LIO]] (CPU6)/[[SIO]] (CPU6)|[[MVL]] (CPU6)|STB|STB|STB|STB|STB|STB|STB|STB|
