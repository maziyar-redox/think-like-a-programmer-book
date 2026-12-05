# Go Problem-Solving Exercises

A collection of small, standalone Go programs for practicing problem solving: loops, patterns, digit manipulation, checksums, and message decoding.

---

## Project Structure

```text
.
├── code/
│   └── ch2/
│       ├── char_to_int/char_to_int.go
│       ├── decoding_message/decoding_message.go
│       ├── half_of_a_sqaure/half_square.go
│       ├── luhn_formula/luhn_formula.go
│       ├── negative_or_positive/negative_or_positive.go
│       └── sideways_triangle/sideways_triangle.go
├── .gitignore
├── LICENSE
└── README.md
```

---

## Requirements

- [Go](https://go.dev/dl/) (tested with Go 1.24.7)

No external dependencies are needed.

---

## Running a Program

Each folder is a separate program. From the project root, run a file directly:

```bash
go run code/ch2/half_of_a_sqaure/half_square.go
```

To build a binary instead:

```bash
go build -o half_square code/ch2/half_of_a_sqaure/half_square.go
./half_square
```

---

## Programs

| Program | Description | Input |
|---|---|---|
| [Half of a square](#half-of-a-square) | Prints a right triangle of `#` | None |
| [Sideways triangle](#sideways-triangle) | Prints a sideways triangle of `#` | None |
| [Character to integer](#character-to-integer) | Converts a digit string to a number by hand | None |
| [Positive or negative](#positive-or-negative) | Counts positive and negative numbers | 10 integers |
| [Luhn formula](#luhn-formula) | Computes a checksum for a number | 1 integer |
| [Message decoding](#message-decoding) | Decodes comma-separated numbers into text | 1 line |

### Half of a square

```bash
go run code/ch2/half_of_a_sqaure/half_square.go
```

```text
####
###
##
#
```

Change `dim` to set the size.

### Sideways triangle

```bash
go run code/ch2/sideways_triangle/sideways_triangle.go
```

```text
#
##
###
####
###
##
#
```

Change `width` to set the number of rows (use an odd number for a symmetric shape).

### Character to integer

```bash
go run code/ch2/char_to_int/char_to_int.go
```

Converts the string `"48"` into the integer `48` without using `strconv`. Edit `charArg` to try other values. Only digits are supported.

### Positive or negative

```bash
go run code/ch2/negative_or_positive/negative_or_positive.go
```

Enter 10 integers, one per line. The program reports how many were negative and how many were positive. Zero is counted as positive.

### Luhn formula

```bash
go run code/ch2/luhn_formula/luhn_formula.go
```

Enter a number to see its checksum. The checksum is reported as valid when it is divisible by 10.

```text
79927398713
Checksum is : 70
Checksum is valid
```

See [Known Issues](#known-issues): some inputs give wrong results.

### Message decoding

```bash
go run code/ch2/decoding_message/decoding_message.go
```

Enter numbers separated by commas, **without spaces**.

```text
Enter your input : 18,12312,171,763,98423,1208,216,11,500,18,241,0,32,20620,27,10
Right? Yes!
```

The decoder has three modes and starts in uppercase:

| Mode | Value used | Output | Switches to next mode when |
|---|---|---|---|
| Uppercase | number mod 27 | `A`–`Z` | result is 0 → Lowercase |
| Lowercase | number mod 27 | `a`–`z` | result is 0 → Punctuation |
| Punctuation | number mod 9 | symbol | result is 0 → Uppercase |

Punctuation values:

| Value | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Symbol | `!` | `?` | `,` | `.` | space | `;` | `"` | `,` |

---

## Known Issues

**Luhn formula**

- Numbers with an even number of digits are checked incorrectly. For example, `91` is valid under the standard Luhn algorithm, but the program reports a checksum of 11. Because digits are read from right to left, every second digit should be doubled regardless of length, so `oddLengthChecksum` is the correct sum in all cases.
- The loop stops at the first `0` digit (`userInput % 10 != 0`). For example, `100` produces a checksum of 0. The condition should be `userInput > 0`.
- `doubledDigit > 10` should be `doubledDigit >= 10`, so that a doubled 5 counts as 1.

**Message decoding**

- Punctuation value `8` outputs a comma, the same as `3`. An apostrophe (`'`) may have been intended.
- `go vet` warns about `string(...)` conversions from integers. Use `string(rune(...))` instead.
- Input is not validated.

---

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Maziyar Isanezhad.

LAST CHANGED: Sat Dec 5 02:26:23 PM +0330 2026
