## Microcode

```
004 1     CRY0 r00 r00 PASS A+Q                   P P P      482 82 (7d) JSR ODD                                        READ.SWP    (004) 
    1 RLO CRY0 r00 r12 RAM  D                     D D D      063 63 (9c)                   BUS.RD                       READ.RF     (005)
    0     CRY0 r00 r13 RAM  D                     D D D      101 01 (fe)                                                READ.RF     (063)
482 0     CRY0 r00 r00 PASS ZERO                  D D D      105 05 (fa)                                       LOAD.RR  READ.SWP    (482)
```