# Page Table (Map) instructions

The Page Table is called the "Map" in the Centurion CPU6 ISA. The Front panel displays the Map index (Page Table index). There are 8 entries, 0-3 are supervisor space and privileged instructions can be executed. 4-7 are user space and privileged instructions will force an abort.

The [[SVC]] instruction will jump to address `0100` at map index 0, which is the trampoline for system calls.

The current map index is stored in the AM2901 register 6, along with the map index for DMA.

There are five Page Table instructions in the CPU6 assembler, but there are six instructions implemented in the CPU6 ISA.

| Selector | Opcode | Operand 1 | Operand 2 | Description |
|----------|--------|-----------|-----------|-------------|
| 0    | [[LDM]] | Low 3 bits: page table map. High 5 bits: count | Address | Load Map - write count page table entries with page table map from Operand 2 address |
| 1    | [[STM]] | Low 3 bits: page table map. High 5 bits: count | Address | Store Map - read count page table entries with page table map to Operand 2 address. Set top bit from MSR |
| 2    | [[LSM]] | Low 3 bits: page table map. High 5 bits: Page table index | Address | Load Single Map - Write Page File 1 entry from Operand 2 address|
| 3    | [[SSM]] | Low 3 bits: page table map. High 5 bits: Page table index | Address | Store Single Map - Read 1 entry to Operand 2 address. Set top bit from MSR |
| 4    | [[FLM]] | Low 3 bits: page table map. High 5 bits: Page table index | Address | Fill Map. Writes `32-index` entries from Operand 2 address|
| 5    | [[U2E5]] | Low 3 bits: page table map. High 5 bits: Page table index | Address | No assembler mnemonic.  Reads `32-index` entries to Operand 2 address. Set top bit from MSR |