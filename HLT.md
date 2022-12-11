# 00 HLT

[[Privileged Instruction|Privileged-Instructions]]

Halts the CPU6

The `HLT` instruction will check the current interrupt level. If the interrupt level is 15, then the CPU6 enters the Halt state which can be exited with a backplane interrupt or DMA interrupt, or by toggling the `R` or `I` dip switches. If the interrupt level is not 15, then HLT will trigger an [[abort trap]] with value 1.

The 'R' dip switch will continue execution from the instruction following the instruction that caused the Halt state. Resume.

The `I` dip switch will continue execution from the instruction indexed by S at the interrupt level indicated by S1 and S2 switches (0 to 3). Interrupt.

## Bugs

HLT when in Halt state does not appear to process timer interrupts. It is possibly a bug that the address of the next instruction when using the `I` switch is retrieved from S and not P.

## Microcode

```
500: TARGET=r00, NOT.D, READ.CLR                ; Read current interrupt level (inverted)
     NOT.D.AND.r00, FLAGS, READ.CONST, #0f0     ; mask out low bits, result is zero if level is 15
     TARGET=Q, ZERO, WAIT, BRT(ZERO) 7b3        ; finish redundant bus cycle, load Q with zero, branch if current level 15
     Q+1, LOAD.RR, BRT 105                      ; Load result with 1, branch to abort trap
7b3: TARGET=r09, NOT.D, LOAD.RIR, #71e          ; Load register index with e (P)

; this code is also used when an abort condition occurs at interrupt level 15
71e: RUN-, BSR 48e                              ; 48e saves the PC to the register in the RIR
71f: TARGET=r00, NOT.D, READ.CONST, #008        ; mask
     TARGET=r01, NOT.D, READ.CONST, #00a        ; dip switch setting mask
     BSR(DMA) 785                               ; Process pending DMA transfer
     D.AND.r00, FLAGS, READ.MSR                 ; Read MSR and mask for DMA interrupt
     BRT(!INT) 73c                              ; Interrupt?
     NOP
     TARGET=r15, NOT.D, FLAGS, IACK+, READ.CONST, BRT 715, #0f0
                                                ; Acknowledge the interrupt and branch to interrupt handler code
73c: TARGET=r02, D.AND.r01, FLAGS, READ.DIP, BRT(ZERO) 737
                                                ; Test DMA Interrupt, Mask for R+I dip switches
     BRT 791                                    ; DMA interrupt
737: TARGET=r03, r03.EQV.r03, BRT(!ZERO) 739    ; Dip switch state, r03 <- ff
     BRT 71f
739: TARGET=r04, r04.EQV.r04, BSR 1e1           ; Dip switches set, wait a while (1e1 is delay loop on r03/r04)
73a: D.AND.r01, READ.DIP, FLAGS                 ; Recheck dip switches
     TARGET=r03, r03.EQV.r03, BRT(ZERO) 6f7
     BRT 73a
6f7: TARGET=r04, r04.EQV.r04, READ.SENSE, LOAD.SWAP, BSR 1e1
                                                ; Load the sense switches in to swap register. Wait a bit
     r02.AND.r00, LOAD.FLR                      ; R or I is set?
     TARGET=r02, READ.CLR, BRT(!ZERO) 689       ; Run or Interrupt?
     F=r01, TARGET=r00, LOAD.RIR, READ.SWP      ; Interrupt. r00 Interrupt level from dip switches. Register index from r01 = a. Possible bug, should be P?
     TARGET=r00, NOT.D.AND.r00, LOAD.ILR, READ.CONST, #039
                                                ; can restart at 0, 1, 2, 3
689: RUN+, BSR 68e                              ; Run. PC <- P
     ABORT-, LOAD.MAR
     r02, LOAD.ILR, READ                        ; start instruction loop
     TARGET=r09, ZERO, LOAD.RIR, FLAGS, BSR(BADRD) 633
     F=r09, TARGET=r08, r09+1, LOAD.RR, WAIT, INC, BSR 103
                                                ; this is in instruction loop, we have set it up but we don't want the interrupt check at 102
     BRT 100                                    ; we can get here from the end of instruction execution jumping back to the stack.
                                                ; we will restart the loop in this case.

; This code is used by DLY as well
1e1 0     CRY0 r03 r03 RAM  A-1                   P P P      785 85 (7a) JSR DMA  LOAD.FLR                              READ.SWP    (1e1)
    0     CRY  r04 r04 RAM  A-1                   P P D      000 00 (ff)          LOAD.FLR                              READ.SWP    (1e2)
    0     CRY0 r00 r00 PASS A+Q         COND Z    P P D      0c1 c1 (3e)                                                READ.SWP    (1e0) BRT (!zero) 1e1
1e3 0     CRY0 r00 r00 PASS A+Q                   S S S POP  000 00 (ff)                                                READ.SWP    (1e3)

; This code is used elsewhere to restore PC from P
68e 1 RLO CRY0 r00 r00 PASS A+Q                   D D D      60f 0f (f0)                                                READ.SWP    (68e)
    1     CRY0 r00 r00 PASS D                     D D D      625 25 (da)                                       LOAD.RR  READ.RF     (60f)
    0     CRY0 r00 r00 PASS D                     D D D      68d 8d (72)                            LOAD.ALO   LOAD.RR  READ.RF     (625)
    0     CRY0 r00 r00 PASS A+Q                   S S S POP  000 00 (ff)                   LOAD.AHI                     READ.SWP    (68d) WAR <- P     
```
