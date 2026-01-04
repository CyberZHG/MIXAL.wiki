## Instruction Format

| 0 | 1 | 2 | 3 | 4 | 5 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ± | A | A | I | F | C |

* C: operation code
* F: modification, (L:R) = 8×L + R
* I: index specification
* ±AA: address

## Operators

* r: register
* M: address of instruction after indexing
* V = M(F): contents of F field of location M
* CI: comparison indicator, its value could be `LESS`, `EQUAL`, or `GREATER`

| Operator | Brief | C | F | Description |
|:-:|:-:|:-:|:-:|:-:|
| LDA | load A | 8 | field | rA ← V |
| LDX | load X | 15 | field | rX ← V |
| LD1 | load 1 | 9 | field | rI1 ← V |
| LD2 | load 2 | 10 | field | rI2 ← V |
| LD3 | load 3 | 11 | field | rI3 ← V |
| LD4 | load 4 | 12 | field | rI4 ← V |
| LD5 | load 5 | 13 | field | rI5 ← V |
| LD6 | load 6 | 14 | field | rI6 ← V |
| LDAN | load A negative | 16 | field | rA ← -V  |
| LDXN | load X negative | 23 | field | rX ← -V |
| LD1N | load 1 negative | 17 | field | rI1 ← -V |
| LD2N | load 2 negative | 18 | field | rI2 ← -V |
| LD3N | load 3 negative | 19 | field | rI3 ← -V |
| LD4N | load 4 negative | 20 | field | rI4 ← -V |
| LD5N | load 5 negative | 21 | field | rI5 ← -V |
| LD6N | load 6 negative | 22 | field | rI6 ← -V |
| STA | store A | 24 | field | M(F) ← rA |
| STX | store X | 31 | field | M(F) ← rX |
| ST1 | store 1 | 25 | field | M(F) ← rI1 |
| ST2 | store 2 | 26 | field | M(F) ← rI2 |
| ST3 | store 3 | 27 | field | M(F) ← rI3 |
| ST4 | store 4 | 28 | field | M(F) ← rI4 |
| ST5 | store 5 | 29 | field | M(F) ← rI5 |
| ST6 | store 6 | 30 | field | M(F) ← rI6 |
| STJ | store J | 32 | field | M(F) ← rJ |
| STZ | store zero | 33 | field | M(F) ← 0 |
| ADD | add | 1 | field | rA ← rA + V |
| SUB | subtract | 2 | field | rA ← rA - V |
| MUL | multiply | 3 | field | rA ← rA × V |
| DIV | divide | 4 | field | rA ← rA / V <br> rX ← rA % V |
| ENTA | enter A | 48 | 2 | rA ← M |
| ENTX | enter X | 55 | 2 | rX ← M |
| ENT1 | enter 1 | 49 | 2 | rI1 ← M |
| ENT2 | enter 2 | 50 | 2 | rI2 ← M |
| ENT3 | enter 3 | 51 | 2 | rI3 ← M |
| ENT4 | enter 4 | 52 | 2 | rI4 ← M |
| ENT5 | enter 5 | 53 | 2 | rI5 ← M |
| ENT6 | enter 6 | 54 | 2 | rI6 ← M |
| ENNA | enter negative A | 48 | 3 | rA ← -M |
| ENTNX | enter negative X | 55 | 3 | rX ← -M |
| ENTN1 | enter negative 1 | 49 | 3 | rI1 ← -M |
| ENTN2 | enter negative 2 | 50 | 3 | rI2 ← -M |
| ENTN3 | enter negative 3 | 51 | 3 | rI3 ← -M |
| ENTN4 | enter negative 4 | 52 | 3 | rI4 ← -M |
| ENTN5 | enter negative 5 | 53 | 3 | rI5 ← -M |
| ENTN6 | enter negative 6 | 54 | 3 | rI6 ← -M |
| INCA | increase A | 48 | 0 | rA ← rA + M |
| INCX | increase X | 55 | 0 | rX ← rX + M |
| INC1 | increase 1 | 49 | 0 | rI1 ← rI1 + M |
| INC2 | increase 2 | 50 | 0 | rI2 ← rI2 + M |
| INC3 | increase 3 | 51 | 0 | rI3 ← rI3 + M |
| INC4 | increase 4 | 52 | 0 | rI4 ← rI4 + M |
| INC5 | increase 5 | 53 | 0 | rI5 ← rI5 + M |
| INC6 | increase 6 | 54 | 0 | rI6 ← rI6 + M |
| DECA | decrease A | 48 | 1 | rA ← rA - M |
| DECX | decrease X | 55 | 1 | rX ← rX - M |
| DEC1 | decrease 1 | 49 | 1 | rI1 ← rI1 - M |
| DEC2 | decrease 2 | 50 | 1 | rI2 ← rI2 - M |
| DEC3 | decrease 3 | 51 | 1 | rI3 ← rI3 - M |
| DEC4 | decrease 4 | 52 | 1 | rI4 ← rI4 - M |
| DEC5 | decrease 5 | 53 | 1 | rI5 ← rI5 - M |
| DEC6 | decrease 6 | 54 | 1 | rI6 ← rI6 - M |
| CMPA | compare A | 56 | field | CI ← rA(F):V |
| CMPX | compare X | 63 | field | CI ← rX(F):V |
| CMP1 | compare 1 | 57 | field | CI ← rI1(F):V |
| CMP2 | compare 2 | 58 | field | CI ← rI2(F):V |
| CMP3 | compare 3 | 59 | field | CI ← rI3(F):V |
| CMP4 | compare 4 | 60 | field | CI ← rI4(F):V |
| CMP5 | compare 5 | 61 | field | CI ← rI5(F):V |
| CMP6 | compare 6 | 62 | field | CI ← rI6(F):V |
| JMP | jump | 39 | 0 | rJ ← PC + 1 <br/> PC ← M |
| JSJ | jump, save J | 39 | 1 | PC ← M |
| JOV | jump on overflow | 39 | 2 | rJ ← PC + 1 <br/> PC ← M |
| JNOV | jump on no overflow | 39 | 3 | rJ ← PC + 1 <br/> PC ← M |
| JL | jump on less | 39 | 4 | rJ ← PC + 1 <br/> PC ← M |
| JE | jump on equal | 39 | 5 | rJ ← PC + 1 <br/> PC ← M |
| JG | jump on greater | 39 | 6 | rJ ← PC + 1 <br/> PC ← M |
| JGE | jump on greater-or-equal | 39 | 7 | rJ ← PC + 1 <br/> PC ← M |
| JNE | jump on unequal | 39 | 8 | rJ ← PC + 1 <br/> PC ← M |
| JLE | jump on less-or-equal | 39 | 9 | rJ ← PC + 1 <br/> PC ← M |
| JAN | jump A negative | 40 | 0 | rJ ← PC + 1 <br/> PC ← M |
| JAZ | jump A zero | 40 | 1 | rJ ← PC + 1 <br/> PC ← M |
| JAP | jump A positive | 40 | 2 | rJ ← PC + 1 <br/> PC ← M |
| JANN | jump A nonnegative | 40 | 3 | rJ ← PC + 1 <br/> PC ← M |
| JANZ | jump A nonzero | 40 | 4 | rJ ← PC + 1 <br/> PC ← M |
| JANP | jump A nonpositive | 40 | 5 | rJ ← PC + 1 <br/> PC ← M |
| JXN | jump X negative | 47 | 0 | rJ ← PC + 1 <br/> PC ← M |
| JXZ | jump X zero | 47 | 1 | rJ ← PC + 1 <br/> PC ← M |
| JXP | jump X positive | 47 | 2 | rJ ← PC + 1 <br/> PC ← M |
| JXNN | jump X nonnegative | 47 | 3 | rJ ← PC + 1 <br/> PC ← M |
| JXNZ | jump X nonzero | 47 | 4 | rJ ← PC + 1 <br/> PC ← M |
| JXNP | jump X nonpositive | 47 | 5 | rJ ← PC + 1 <br/> PC ← M |
| J1N | jump 1 negative | 41 | 0 | rJ ← PC + 1 <br/> PC ← M |
| J1Z | jump 1 zero | 41 | 1 | rJ ← PC + 1 <br/> PC ← M |
| J1P | jump 1 positive | 41 | 2 | rJ ← PC + 1 <br/> PC ← M |
| J1NN | jump 1 nonnegative | 41 | 3 | rJ ← PC + 1 <br/> PC ← M |
| J1NZ | jump 1 nonzero | 41 | 4 | rJ ← PC + 1 <br/> PC ← M |
| J1NP | jump 1 nonpositive | 41 | 5 | rJ ← PC + 1 <br/> PC ← M |
| J2N | jump 2 negative | 42 | 0 | rJ ← PC + 1 <br/> PC ← M |
| J2Z | jump 2 zero | 42 | 1 | rJ ← PC + 1 <br/> PC ← M |
| J2P | jump 2 positive | 42 | 2 | rJ ← PC + 1 <br/> PC ← M |
| J2NN | jump 2 nonnegative | 42 | 3 | rJ ← PC + 1 <br/> PC ← M |
| J2NZ | jump 2 nonzero | 42 | 4 | rJ ← PC + 1 <br/> PC ← M |
| J2NP | jump 2 nonpositive | 42 | 5 | rJ ← PC + 1 <br/> PC ← M |
| J3N | jump 3 negative | 43 | 0 | rJ ← PC + 1 <br/> PC ← M |
| J3Z | jump 3 zero | 43 | 1 | rJ ← PC + 1 <br/> PC ← M |
| J3P | jump 3 positive | 43 | 2 | rJ ← PC + 1 <br/> PC ← M |
| J3NN | jump 3 nonnegative | 43 | 3 | rJ ← PC + 1 <br/> PC ← M |
| J3NZ | jump 3 nonzero | 43 | 4 | rJ ← PC + 1 <br/> PC ← M |
| J3NP | jump 3 nonpositive | 43 | 5 | rJ ← PC + 1 <br/> PC ← M |
| J4N | jump 4 negative | 44 | 0 | rJ ← PC + 1 <br/> PC ← M |
| J4Z | jump 4 zero | 44 | 1 | rJ ← PC + 1 <br/> PC ← M |
| J4P | jump 4 positive | 44 | 2 | rJ ← PC + 1 <br/> PC ← M |
| J4NN | jump 4 nonnegative | 44 | 3 | rJ ← PC + 1 <br/> PC ← M |
| J4NZ | jump 4 nonzero | 44 | 4 | rJ ← PC + 1 <br/> PC ← M |
| J4NP | jump 4 nonpositive | 44 | 5 | rJ ← PC + 1 <br/> PC ← M |
| J5N | jump 5 negative | 45 | 0 | rJ ← PC + 1 <br/> PC ← M |
| J5Z | jump 5 zero | 45 | 1 | rJ ← PC + 1 <br/> PC ← M |
| J5P | jump 5 positive | 45 | 2 | rJ ← PC + 1 <br/> PC ← M |
| J5NN | jump 5 nonnegative | 45 | 3 | rJ ← PC + 1 <br/> PC ← M |
| J5NZ | jump 5 nonzero | 45 | 4 | rJ ← PC + 1 <br/> PC ← M |
| J5NP | jump 5 nonpositive | 45 | 5 | rJ ← PC + 1 <br/> PC ← M |
| J6N | jump 6 negative | 46 | 0 | rJ ← PC + 1 <br/> PC ← M |
| J6Z | jump 6 zero | 46 | 1 | rJ ← PC + 1 <br/> PC ← M |
| J6P | jump 6 positive | 46 | 2 | rJ ← PC + 1 <br/> PC ← M |
| J6NN | jump 6 nonnegative | 46 | 3 | rJ ← PC + 1 <br/> PC ← M |
| J6NZ | jump 6 nonzero | 46 | 4 | rJ ← PC + 1 <br/> PC ← M |
| J6NP | jump 6 nonpositive | 46 | 5 | rJ ← PC + 1 <br/> PC ← M |
| SLA | shift left A | 6 | 0 | Shift M bytes |
| SRA | shift right A | 6 | 1 | Shift M bytes |
| SLAX | shift left AX | 6 | 2 | Shift M bytes |
| SRAX | shift right AX | 6 | 3 | Shift M bytes |
| SLC | shift left AX circularly | 6 | 4 | Shift M bytes |
| SRC | shift right AX circularly | 6 | 5 | Shift M bytes |
| MOVE | move | 7 | number | Move F words from M to rI1 <br/> rI1 ← rI1 + F |
| NOP | no operation | 0 | | |
| HLT | halt | 5 | 2 | |
| IN | input | 36 | unit | Input block size words to M |
| OUT | output | 37 | unit | Output block size words from M |
| IOC | input-output control | 35 | unit | |
| JRED | jump read | 38 | unit | rJ ← PC + 1 <br/> PC ← M |
| JBUS | jump busy | 34 | unit | rJ ← PC + 1 <br/> PC ← M |
| NUM | convert to numeric | 5 | 0 | rA numeric code ← rAX character code |
| CHAR | convert to characters | 5 | 1 | rAX character code ← rA numeric code |

## Pseudo Instructions

| Operator | Brief | Description |
|:-:|:-:|:-:|
| EQU | equivalent | define a symbol's value |
| ORIG | origin | the memory address to place code |
| CON | constant | directly copy values to memory |
| ALF | alphabeta | store 5 characters to memory |
| END | end | the end of the program |

## IO Devices

| Unit number | Peripheral device | Block size | IOC |
|:-:|:-:|:-:|:--|
| t | Tape unit number t | 100 words | M = 0: the tape is rewound <br/> M < 0: skipped backward −M blocks, or to the beginning of the tape <br/> M > 0: the tape is skipped forward|
| d | Disk or drum unit number d | 100 words | M should be 0 <br/> position the deviceaccording to rX
| 16 | Card reader | 16 words | |
| 17 | Card punch | 16 words | |
| 18 | Line printer | 24 words | M should be 0 <br/> skips the printer to the top of the following page |
| 19 | Typewritter terminal | 14 words | |
| 20 | Paper tape | 14 words | rewinds the tape |
