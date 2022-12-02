## Bugs

This operation does not correctly mask out the DMA MAP from the internal register. Providing a register A as the destination will yield consistently correct results.

To be confirmed if the assembler provides an implicit A register for the result.