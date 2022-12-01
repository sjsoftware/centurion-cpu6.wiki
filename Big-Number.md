# Big Number instructions

These instructions operate on variable byte length values.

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
| 8        | [[CTB]] | Base string to Big number. Base can be from 2 to 17. (TODO - describe how base is provided - similar to OBASECONV) |
| 9        | [[CVB]] | Big number to Base string. Base can be from 2 to 17. Operand 1 is destination, Operand 2 is source. Base is length field of Operand 1 (field holds Base - 2). Operand 1 length is provided in AL. BL provides padding byte. AW holds address of result following operation. Result is formatted, `@` in destination will be replaced by result. `#` in destination is padding marker, result will be zero filled until marker, from marker on result will be filled with padding byte. Other bytes in destination are left as is. |