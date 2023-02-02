# Extended Addressing Modes

These modes are used by the [[Page Table]], [[Big Number]] and [[Memory Block]] instructions. They are provided for variable length operands. The operand length is provided either as an additional operand to the instruction or in an implicit register operand. If the length is not able to be determined, then literal (immediate) operands are not permitted.

There are four extended addressing modes:

## Direct

590/190

## Indexed Displacement

594/194

## Indexed

598/198

## Literal

59c/19c

Note 59c -> trap, can't do an literal/immediate if we don't know how long it is!