## Microcode

I think at some point this goes into interrupt handling code

```
    0     CRY0 r00 r02 RAM  NOT.D                 P P P      0f0 f0 (0f)                                       LOAD.RIR READ.CONST  (105) r02 <- f0; RIR <- r02   ;* A level 15
    0     CRY0 r02 r00 Q    D.AND.A               D D D      2f0 f0 (0f)                                                READ.MSR    (106) Q <- r02 & MSR          ;* interrupt level I think
    0     CRY0 r02 r07 PASS A.XOR.Q               P P P      000 00 (ff)          LOAD.FLR          DIR+                READ.SWP    (2f0) r02 ^ Q                 ;* level 15...
    0 RLO CRY0 r00 r00 PASS A+Q         COND Z    P P D      0cd cd (32)                            WRITE.RF            READ.SWP    (2f1) RF (low) <- RR; BRT (zero) 2ff    ;* branch if level 15
    0     CRY0 r02 r15 RAM  A                     D D D      780 80 (7f)                                                READ.SWP    (2fd) r15 <- r02
    0     CRY0 r00 r15 PASS ZERO                  D D D      715 15 (ea)          LOAD.FLR          LOAD.ALO            READ.SWP    (780) ZERO                    ;* Maybe a bug and meant to be M13 enable, should be IACK+ from context maybe
715 0     CRY0 r15 r00 RAM  NOT.D.AND.A           D D D      6bc bc (43)                                                READ.CCR    (715) r00 <- CCR & r15
    0     CRY0 r06 r14 RSH  A                     D D D PUSH 059 59 (a6)                                                READ.SWP    (6bc) r014 <- r06 >> 1 ; BSR 059
    0     CRY0 r15 r01 RAM  NOT.A                 D D D      6ca ca (35)                                                READ.SWP    (6bd) r01 <- ~r15
    0     CRY0 r14 r01 RAM  A.AND.B               D D D      65a 5a (a5)                                                READ.SWP    (6ca) r01 &= r14
    0     CRY0 r00 r01 PASS A.OR.B                P P P      785 85 (7a) JSR DMA                               LOAD.RR  READ.SWP    (65a) RR <- r01 | r00
    0     CRY0 r00 r09 RSH  NOT.D                 P P P      01c 1c (e3)                                       LOAD.RIR READ.CONST  (65b) r09 <- 0e; RIR <- r09
    1 RLO CRY0 r09 r00 PASS A                     D D D PUSH 48e 8e (71)                            WRITE.RF   LOAD.RIR READ.SWP    (65c) RF <- RR; BSR 48e                 ;* Write CL, P <- PC
    0     CRY0 r00 r00 RAM  D           COND Z    P P D      0c5 c5 (3a)                                                READ.MSR    (65d) r00 <- MSR; BRT (zero) 657        ;* interrupt request?
    0     CRY0 r00 r00 PASS D                     D D D      6d5 d5 (2a)                                       LOAD.ILR READ.INR    (655) ILR <- INR ; BRT 6d5              ;* yes???
	
657 0     CRY0 r02 r00 PASS A                     D D D      6d5 d5 (2a)                                       LOAD.ILR READ.SWP    (657)
    0     CRY0 r00 r14 PASS A+Q                   D D D PUSH 68e 8e (71)                            IACK-               READ.SWP    (6d5) BSR 68e                           ;* Acknowledge
    0     CRY0 r09 r09 RAM  A+B                   D D D      6dc dc (23)                            RUN+       LOAD.RIR READ.SWP    (6d6) r09 += r09; RIR <- r09            ;* Run, what register is this?? 0c?
    0     CRY0 r00 r00 PASS A                     P P P      785 85 (7a) JSR DMA                               LOAD.RR  READ.SWP    (6dc) RR <- r00
    1     CRY0 r00 r00 PASS A+Q                   D D D      6ed ed (12)                            WRITE.RF   LOAD.MAR READ.SWP    (6dd) RF <- RR
    1 RLO CRY0 r00 r00 RAM  NOT.D                 P P P      0f0 f0 (0f)                                                READ.CONST  (6ed) r00 <- f0
    0     CRY0 r00 r01 RAM  D                     P P P      785 85 (7a) JSR DMA                               LOAD.RR  READ.RF     (6ee) r01 <- RF; RR<- r01
    0     CRY0 r00 r06 RAM  NOT.A.AND.B           P P P      102 02 (fd)                                       LOAD.CCR READ.SWP    (6ef) CCR <- RR; r06 &= ~r00
    0     CRY0 r01 r00 PASS A                     D D D      73f 3f (c0)                                       LOAD.MAP READ.SWP    (6f0) MAP <- r01
    0     CRY0 r01 r01 LSH  A+B                   D D D      654 54 (ab)                                                READ.SWP    (73f) r01 = (r01 + r01) << 1
    0     CRY0 r01 r01 LSH  A+B                   D D D      6e5 e5 (1a)                                                READ.SWP    (654) r01 = (r01 + r01) << 1
    0     CRY0 r00 r01 RAM  A.AND.B               D D D      6e9 e9 (16)                                                READ.SWP    (6e5) r01 &= r00
    0     CRY0 r01 r06 RAM  A.OR.B                D D D      100 00 (ff)                                                READ.SWP    (6e9) r06 |= r01

;* interrupt level 15
2ff 0     CRY0 r00 r13 PASS A+Q                   D D D      2fe fe (01)                            ABORT+              READ.SWP    (2ff)                        ;* abort
    0     CRY0 r00 r09 RAM  NOT.D                 D D D      71e 1e (e1)                                       LOAD.RIR READ.CONST  (2fe) RIR <- 1e
71e 0     CRY0 r00 r08 PASS A+Q                   D D D PUSH 48e 8e (71)                            RUN-                READ.SWP    (71e) P <- PC                ;* RUN-
    0     CRY0 r00 r00 RAM  NOT.D                 P P P      008 08 (f7)                                                READ.CONST  (71f) r00 <- 8               ;* possibly needed once
    0     CRY0 r00 r01 RAM  NOT.D                 P P D      00a 0a (f5)                                                READ.CONST  (720) r01 <- a               ;* possibly was a mask once
    0     CRY0 r00 r00 PASS A+Q                   P P P      785 85 (7a) JSR DMA                                        READ.SWP    (72a) 
    0     CRY0 r00 r00 PASS D.AND.A               D D D      73d 3d (c2)          LOAD.FLR                              READ.MSR    (72b)                        ;* not DMA int...doesn't seem to have any impact
    0     CRY0 r00 r00 PASS A+Q         COND !INT P P D      074 74 (8b)                                                READ.SWP    (73d) BRT (!int) 71e         ;* loop until interrupt
    0     CRY0 r00 r00 PASS A+Q                   D D D      714 14 (eb)                                                READ.SWP    (734)
    0     CRY0 r00 r15 RAM  NOT.D                 P P P      0f0 f0 (0f)          LOAD.FLR          IACK+               READ.CONST  (714) r15 <- f0; BRT 715                ;* 

68e 1 RLO CRY0 r00 r00 PASS A+Q                   D D D      60f 0f (f0)                                                READ.SWP    (68e)
    1     CRY0 r00 r00 PASS D                     D D D      625 25 (da)                                       LOAD.RR  READ.RF     (60f)
    0     CRY0 r00 r00 PASS D                     D D D      68d 8d (72)                            LOAD.ALO   LOAD.RR  READ.RF     (625)
    0     CRY0 r00 r00 PASS A+Q                   S S S POP  000 00 (ff)                   LOAD.AHI                     READ.SWP    (68d) WAR <- P```