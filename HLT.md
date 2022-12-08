# 00 HLT

[[Privileged Instruction|Privileged-Instructions]]

Halts the CPU6

The `HLT` instruction will check the current interrupt level. If the interrupt level is zero, then the CPU6 enters the Halt state which can be exited with an interrupt (TODO - also DMA interrupt and check for Timer interrupt). If the interrupt level is not zero, then HLT is an illegal instruction and will trigger an illegal instruction trap.

## Microcode

```
500 0     CRY0 r00 r00 RAM  NOT.D                 D D D      7b2 b2 (4d)                                                READ.MSR    (500)  ;* CL
    0     CRY0 r00 r00 PASS NOT.D.AND.A           P P D      0f0 f0 (0f)          LOAD.FLR                              READ.CONST  (7b2)  ;*
    0     CRY0 r00 r00 Q    ZERO        COND Z    P P D      0c1 c1 (3e)          BUS.WAIT                              READ.SWP    (7b0)  ;* zero?
    0     CRY1 r00 r00 PASS Q+0                   D D D      105 05 (fa)                                       LOAD.RR  READ.SWP    (7b1)  ;* no - trap 1
7b3 0     CRY0 r00 r09 RAM  NOT.D                 D D D      71e 1e (e1)                                       LOAD.RIR READ.CONST  (7b3)  ;* yes
```
