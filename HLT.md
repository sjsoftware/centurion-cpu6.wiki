# 00 HLT

[[Privileged Instruction|Privileged-Instructions]]

Halts the CPU6

The `HLT` instruction will check the current interrupt level. If the interrupt level is zero, then the CPU6 enters the Halt state which can be exited with a backplane interrupt or DMA interrupt, or by toggling the `R` or `I` dip switches. If the interrupt level is not zero, then HLT is an illegal instruction and will trigger an illegal instruction trap (at interrupt level 15, this will also halt the CPU6).

## Bugs

HLT when in Halt state does not appear to process timer interrupts

## Microcode

```
500 r00<-NOT.D, D=CL                  ; Read current interrupt level
    F<-NOT.D.AND.r00, FLAGS, D=#, #f0 ; current level not zero?
    WAIT, Q<-0, BRT(ZERO), #7b3       ; zero?
    RR<-Q+1, BRT, #105                ; no - trap 1
7b3 r09<-NOT.D, D=#, BRT, #71e        ; yes - Halt
```
