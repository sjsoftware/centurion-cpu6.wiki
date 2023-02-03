# Big Number instructions

These instructions operate on variable byte length values.

```
| Byte 1       | Byte 2           | Byte 3            | Byte 4 - Byte 4 + len1 | Byte 4 + len1 + 1 - Byte 4 + len1 + len2 + 1 |
|--------------|------------------|-------------------|------------------------|----------------------------------------------|
|      |       | 7654 | 3 2 | 1 0 | 7 6 5 4 | 3 2 1 0 |                        |                                              |
|   4      6   |   S     M     N  | len1    | len2    | Operand 1              | Operand 2                                    |
```

* S = Instruction Selector (0-9 are legal)
* M = [[Extended Addressing]] mode for operand 1 (0-3), data size = 1
* N = [[Extended Addressing]] mode for operand 2 (0-2), data size unknown (depends on operand 1)
* len1 = length of operand 1 in bytes, 0 is operand length 1, 1 is operand length 2 etc
* len2 = length of operand 2 in bytes, as for operand 1. 

There are 9 instructions.

| Selector | Opcode  | Description |
|----------|---------|-------------|
| 0        | [[A]]   | Adds two big numbers. Dest = Src + Dest |
| 1        | [[S]]   | Subtracts two big numbers. Dest = Src - Dest |
| 2        | [[C]]   | Set flags based on subtraction |
| 3        | [[ZAD]] | Assigns a big number |
| 4        | [[ZSU]] | Negates a big number |
| 5        | [[M]]   | Multiplies two big numbers (signed). Zero results where one operand is negative are unreliable |
| 6        | [[D]]   | Divides two big numbers (signed). Remainder is not stored|
| 7        | [[DRM]] | Divides two big numbers (signed). Remainder is written to address pointed to by AW. Link flag is set for zero remainder |
| 8        | [[CTB]] | Base string to Big number. Base can be from 2 to 17. (TODO - describe how base is provided and operand order - similar to OBASECONV) |
| 9        | [[CVB]] | Big number to Base string. Base can be from 2 to 17. Operand 1 is destination, Operand 2 is source. Base is length field of Operand 1 (field holds Base - 2). Operand 1 length is provided in AL. BL provides padding byte. AW holds address of result following operation. Result is formatted, `@` in destination will be replaced by result. `#` in destination is padding marker, result will be zero filled until marker, from marker on result will be filled with padding byte. Other bytes in destination are left as is. |

### CTB and CVB Length Byte
```
TODO, but the nibble which would be the length of the string operand is the base from 2 to 17.
The length of the string operand is passed in AL and can be 0 to 255 for length 1 to 256.
```
