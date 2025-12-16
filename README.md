# SAGE-JOVIAL-Assembly
Documentation and sample code for the Semi-Automatic Ground Environment (SAGE) system, including JOVIAL and assembly language examples, historical context, and legacy impact on defense computing.

Here’s a starter set of code you can drop into your repository. I’ve included minimal but meaningful examples in JOVIAL and assembly, plus a tiny simulator in C to show execution flow. Use these filenames directly.

---

### examples/jovial_sample.jov
```jovial
BEGIN
  /* Simple arithmetic and conditional in JOVIAL */
  INTEGER A, B, SUM, THRESHOLD;

  A := 15;
  B := 27;
  SUM := A + B;
  THRESHOLD := 40;

  IF SUM >= THRESHOLD THEN
    PRINT "SUM >= THRESHOLD";
  ELSE
    PRINT "SUM < THRESHOLD";
  FI;

  /* Loop example */
  INTEGER I, ACC;
  ACC := 0;
  FOR I := 1 STEP 1 UNTIL 5 DO
    ACC := ACC + I;
  OD;

  PRINT "ACC=";
  PRINT ACC;

  /* Procedure example */
  PROCEDURE MAX(INTEGER X, INTEGER Y) RETURNS INTEGER;
  BEGIN
    IF X >= Y THEN
      RETURN X;
    ELSE
      RETURN Y;
    FI;
  END;

  PRINT "MAX(A,B)=";
  PRINT MAX(A, B);

END
```

---

### examples/jovial_data_structures.jov
```jovial
BEGIN
  /* Records and arrays in JOVIAL */
  DECLARE
    RECORD RADAR_CONTACT
      INTEGER ID;
      REAL    LAT, LON;
      REAL    ALTITUDE;
      INTEGER CONFIDENCE;
    END;

  INTEGER N;
  N := 3;

  ARRAY CONTACTS[1:3] OF RADAR_CONTACT;

  /* Initialize contacts */
  CONTACTS[1].ID := 101; CONTACTS[1].LAT := 6.45; CONTACTS[1].LON := 3.39; CONTACTS[1].ALTITUDE := 12000.0; CONTACTS[1].CONFIDENCE := 85;
  CONTACTS[2].ID := 102; CONTACTS[2].LAT := 5.33; CONTACTS[2].LON := -1.02; CONTACTS[2].ALTITUDE := 8000.0;  CONTACTS[2].CONFIDENCE := 60;
  CONTACTS[3].ID := 103; CONTACTS[3].LAT := 7.12; CONTACTS[3].LON := 0.12; CONTACTS[3].ALTITUDE := 15000.0; CONTACTS[3].CONFIDENCE := 92;

  /* Filter by confidence */
  INTEGER I;
  FOR I := 1 STEP 1 UNTIL N DO
    IF CONTACTS[I].CONFIDENCE >= 80 THEN
      PRINT "TRACK:";
      PRINT CONTACTS[I].ID;
    FI;
  OD;

END
```

---

### examples/assembly_sample.asm
```asm
; Minimal accumulator-style assembly demo (illustrative)
; Adds two numbers, compares to threshold, branches

        ORG     0x0000

START:  LOAD    A, #10        ; A = 10
        LOAD    B, #20        ; B = 20
        ADD     A, B          ; A = A + B  => 30
        LOAD    T, #25        ; T = threshold (25)

        CMP     A, T          ; compare A to T
        BLT     BELOW         ; if A < T jump to BELOW
        JMP     ABOVE

BELOW:  ; print "LT"
        MOV     R0, #'L'
        OUT     R0
        MOV     R0, #'T'
        OUT     R0
        JMP     DONE

ABOVE:  ; print "GE"
        MOV     R0, #'G'
        OUT     R0
        MOV     R0, #'E'
        OUT     R0
        JMP     DONE

DONE:   HLT

; Registers used:
; A, B: general registers
; T: threshold register
; R0: output register
```

---

### examples/assembly_loop.asm
```asm
; Simple loop: sum 1..5 into ACC and print result

        ORG     0x0010

        LOAD    ACC, #0
        LOAD    I,   #1

LOOP:   ADD     ACC, I
        ADD     I,   #1
        CMP     I,   #6
        BLT     LOOP

; Print ACC as two digits (very simplified demo)
        DIV10   ACC, HI, LO    ; HI = ACC / 10, LO = ACC % 10
        ADD     HI,  #'0'
        ADD     LO,  #'0'
        MOV     R0,  HI
        OUT     R0
        MOV     R0,  LO
        OUT     R0

        HLT
```

---

### examples/c_simulator.c
```c
/*
  Tiny illustrative simulator to run the assembly-like instructions above.
  This is NOT an emulator of SAGE hardware; it just demonstrates control flow.
*/
#include <stdio.h>
#include <stdint.h>

int main(void) {
    int A=0, B=0, T=0, R0=0;
    // START: Adds two numbers and compares to threshold
    A = 10;
    B = 20;
    A = A + B;     // 30
    T = 25;

    if (A < T) {
        R0 = 'L'; putchar(R0);
        R0 = 'T'; putchar(R0);
    } else {
        R0 = 'G'; putchar(R0);
        R0 = 'E'; putchar(R0);
    }
    putchar('\n');

    // LOOP: sum 1..5
    int ACC = 0, I = 1;
    while (I < 6) {
        ACC += I;
        I += 1;
    }
    // print ACC as number
    printf("%d\n", ACC);
    return 0;
}
```

---

### README.md (drop-in starter)
```markdown
# SAGE Programming

Code samples inspired by the Semi-Automatic Ground Environment (SAGE) system:
- JOVIAL language snippets (ALGOL-like, defense-focused)
- Assembly-style routines (illustrative, not hardware-accurate)
- A tiny C simulator to demonstrate control flow

## Files
- `examples/jovial_sample.jov`: Basic arithmetic, conditionals, loops, procedures
- `examples/jovial_data_structures.jov`: Records and arrays for radar contacts
- `examples/assembly_sample.asm`: Compare-and-branch demo
- `examples/assembly_loop.asm`: Summation loop and simple output
- `examples/c_simulator.c`: Runs equivalent logic for demonstration

## Note
These examples are educational and illustrative, not exact reproductions of SAGE’s AN/FSQ-7 code.
```

---

If you want, I can tailor the assembly syntax to match a specific target (e.g., x86, ARM, or a more realistic IBM-style assembly) and add a Makefile to build and run the C simulator with one command.
