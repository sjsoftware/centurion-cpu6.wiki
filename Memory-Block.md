# Memory Block Instructions

There are 9 Memory Block instructions. They are of the form

`47 ssssmmnn` where `ssss` is a 4 bit selector and `mm` and `nn` are two bit addressing mode selectors

| Selector | Opcode  | 1st Operand |2nd Operand | 3rd Operand | 4th Operand | Description |
|----------|---------|-------------|------------|-------------|-------------|-------------|
| 0        | binload | Memory | Memory ||| Implements most of the Centurion binary record format in Microcode. First operand is the base address for the segment to load, Second operand is the address of the segment. Returns base + segment address in A, segment address + segment length in Z. Fault is set if the checksum fails or relocation segments have odd length. Value is set if the segment has zero length |
| 1        | strcmp  | Terminator | Memory | Memory || Compares two strings (case insensitive) until Terminator is reached. Flags are set based on Operand 3 being greater than Operand 2 in dictionary ordering. Sets Y and Z to byte after first difference (or byte after terminator) for Operand 2 and 3 respectively. F is set if there is no difference or end of string within 256 bytes. |
| 2        | strncpy | Length - 1 | Terminator | Memory | Memory | Copies from Operand 3 to Operand 4 until matching byte is found. Sets Fault if no match found. Sets Y to match in Operand 3. Sets Z to match in Operand 4|
| 3        | [[STRNCTYPE]] | Length - 1 | Memory | Memory || Find the first occurrence of a character type in a string           |
| 4        | memcpy  | Length - 1 | Memory/Immediate | Memory || Copy block of memory from Operand 2 to Operand 3. Y and Z are set to the byte following the copied memory in Operand 2 and 3 respectively. Value is set if all the bytes copied are zero |
| 5        | memand  | Length - 1 | Memory/Immediate | Memory  | | AND operation applied to each respective byte in Operand 2 and 3 and stored in Operand 3 |
| 6        | memor   | Length - 1 | Memory/Immediate | Memory  | | OR operation applied to each respective byte in Operand 2 and 3 and stored in Operand 3|
| 7        | memxor  | Length - 1 | Memory/Immediate | Memory  | | XOR operation applied to each respective byte in Operand 2 and 3 and stored in Operand 3|
| 8        | memcmp  | Length - 1  | Memory/Immediate | Memory || compare two blocks of memory. Returns flags based on Operand 3 byte - Operand 2 byte. F is set if there is no difference between the two blocks |
| 9        | memset  | Length - 1 | Memory/Immediate  | Memory || copies byte at Operand 2 repeated to Operand 3 | 