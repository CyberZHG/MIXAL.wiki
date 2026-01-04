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

You can also write the text using an array of strings; the program will concatenate these strings.

Example: `["ABCDE", "EDCBA"]`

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

Registers `J` and `I1`–`I6` consist of a sign and two bytes, and can only be assigned using the `int` format. Note that if the absolute value exceeds 2¹², the behavior is undefined.

Examples:
* `{"J": 42}`
* `{"I1": -42}`

### Memory

Set the values of a region of memory by specifying an offset and a set of data. In the example below, the words in the range `[2000, 2003)` will be set to the corresponding values in the `values` array.

```json
{
  "memory": {
    "offset": 2000,
    "values": [1, -2, 3]
  }
}
```

If multiple regions need to be initialized, you can use an array containing the previously defined structures:

```json
{
  "memory": [
    {
      "offset": 2000,
      "values": "ABCDE FGHI",
    },
    {
      "offset": 3000,
      "values": [["+", 1, 2, 3, 4, 5], ["-", 2000, 3, 4, 5]]
    }
  ]
}
```

### IO Devices

The corresponding I/O devices can be accessed using the following keys, and their initial values are set in the same way as memory:

* `device-0`, `magnetic-tape-0`
* `device-1`, `magnetic-tape-1`
* `device-2`, `magnetic-tape-2`
* `device-3`, `magnetic-tape-3`
* `device-4`, `magnetic-tape-4`
* `device-5`, `magnetic-tape-5`
* `device-6`, `magnetic-tape-6`
* `device-7`, `magnetic-tape-7`
* `device-8`, `disk-8`, `drum-8`
* `device-9`, `disk-9`, `drum-9`
* `device-10`, `disk-10`, `drum-10`
* `device-11`, `disk-11`, `drum-11`
* `device-12`, `disk-12`, `drum-12`
* `device-13`, `disk-13`, `drum-13`
* `device-14`, `disk-14`, `drum-14`
* `device-15`, `disk-15`, `drum-15`
* `device-16`, `card-reader`
* `device-17`, `card-punch`
* `device-18`, `line-printer`
* `device-19`, `typewritter`
* `device-20`, `paper-tape`

Example:
```json
{
  "card-reader": {
    "offset": 0,
    "values": "ABCDEFGHIJ"
  }
}
```

## Outputs

The content to be output should be placed under the value of the "outputs" key.

### Registers

The program outputs the values of all registers by default; no explicit specification is required.

### Memory & IO Devices

You need to specify the `offset`, `length`, and output `type`. If these attributes are not provided, the default value for `offset` is 0, for `length` is 1, and for `type` is `int` (except for the line printer and typewriter, whose default type is `text`).

Example:
```json
{
  "memory": {
    "offset": 2000,
    "values": [1, -2, 3]
  },
  "outputs": {
    "memory": {
      "offset": 2000,
      "length": 3,
      "type": "int"
    }
  }
}
```

#### `length`

If `length` is specified, even when it is 1, the value under `"values"` in the output will be an array. If `length` is not specified, the key in the output will be `"value"` and will contain a single value.


#### Line Printer

The line printer automatically splits strings every 80 characters.




