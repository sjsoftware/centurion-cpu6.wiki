# RF - Reset Fault

The Fault Condition Flag is set to zero.

## Flags affected

F - 0

## Microcode 

```
119 LOAD.CCR(F=0), BRT(SSS) ;set condition code Fault, keep others
```