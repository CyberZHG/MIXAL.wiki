## Introduction

In the online simulator, the initialization of registers, memory, and I/O devices before program execution, as well as the corresponding output to be produced, are all configured using a single JSON config. For input initialization, different methods are used to initialize the corresponding addresses based on the provided data types. For output, users are encouraged to specify the desired display format.

## Data Types

### `int`

A signed integer represented by a whole word. Note that setting a value with an absolute value greater than 2³⁰ may result in undefined behavior.

Example: `-2400`.

### `text`

Strings grouped in fives represent a single word. Note that each character must be within the 64-character set defined by MIXAL.

Example: `"ABCDEEDCBA"`

MIXAL character set: ` ABCDEFGHI´JKLMNOPQR˚STUVWXYZ˝0123456789.,()+-*/=$<>@;:‚`

### `bytes`

Only two input methods for bytes are supported: setting the values of the five bytes in a word individually, or combining two bytes of an address when setting while setting the other three bytes separately.

Examples: `['+', 1, 2, 3, 4, 5]`, `['-', 2000, 3, 4, 5]`.

## Inputs

### Registers

#### Register `A` and `X`

The data in registers `A` and `X` is one word in size and can be set using values of type `int`, `text`, or `bytes`.

Examples:
* `{"A": -2400}`
* `{"X": "ABCDE"}`
* `{"A": ['+', 1, 2, 3, 4, 5]}`
* `{"X": ['-', 2000, 3, 4, 5]}`

#### Register `J` and `I1`–`I6`

**Translation:**

Registers `J` and `I1`–`I6` consist of a sign and two bytes, and can only be assigned using the `int` format. Note that if the absolute value exceeds 2¹², the behavior is undefined.

Examples:
* `{"J": 42}`
* `{"I1": -42}`

## Outputs
