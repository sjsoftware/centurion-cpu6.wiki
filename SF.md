# SF - Set Fault

Set the fault flag. Other flags are unaffected.

## Microcode

```
119: ST(F=1), BRT SSS ; set condition code Fault, keep others. Jump to instruction loop
```