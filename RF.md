# RF - Reset Fault

The Fault Condition Flag is set to zero.

## Flags affected

F - 0

## Microcode 

```
14f: LOAD.ST(F=0), BRT SSS ; reset condition code Fault, keep others. Jump to instruction loop.
```