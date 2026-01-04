## Instruction Format

| 0 | 1 | 2 | 3 | 4 | 5 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ± | A | A | I | F | C |

* C: operation code
* F: modification, (L:R) = 8×L + R
* I: index specification
* ±AA: address

## Operators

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
