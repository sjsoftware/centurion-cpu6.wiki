# Illegal instructions

Illegal instructions will trigger an abort trap. The instruction `0B` has a different initial instruction decoding from the rest of the illegal instructions. On the EE200 this is an `RIM` instruction. It's possible that this instruction was never used by Centurion and was replaced by a user mode instruction on the CPU5. Possibly it was removed from the CPU6 as it was replaced by another instruction.

## Abort trap pseudocode

## Abort trap microcode