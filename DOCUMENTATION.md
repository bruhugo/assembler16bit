# 16-Bit Computer Assembly Language Reference

This document provides the complete specification for the assembly language implemented by this repository's assembler, which compiles plain-text assembly source files into Logisim `v2.0 raw` memory images for a custom 16-bit CPU.

> **Source References:**
> - Instruction definitions & reserved keywords: [`internal/keywords.go`](internal/keywords.go)
> - Lexer / Tokenizer: [`internal/tokenizer.go`](internal/tokenizer.go)
> - Grammar & Parser: [`internal/parser.go`](internal/parser.go)
> - Binary encoding & Logisim output: [`internal/assembler.go`](internal/assembler.go), [`internal/token.go`](internal/token.go)
> - Example & test programs: [`programs/`](programs/)

---

## Table of Contents

1. [Overview & CLI Usage](#1-overview--cli-usage)
2. [Lexical Structure](#2-lexical-structure)
3. [Program Structure & Labels](#3-program-structure--labels)
4. [CPU Resources & Operands](#4-cpu-resources--operands)
5. [Binary Instruction Encoding & Output Format](#5-binary-instruction-encoding--output-format)
6. [Instruction Set Summary](#6-instruction-set-summary)
7. [Instruction Reference](#7-instruction-reference)
   - [Data Transfer & I/O (`MOV`, `LOAD`, `STR`)](#71-data-transfer--io)
   - [Arithmetic (`ADD`, `SUB`, `INC`, `DEC`, `MUL`, `DIV`)](#72-arithmetic)
   - [Bitwise Logic (`AND`, `OR`, `NOT`)](#73-bitwise-logic)
   - [Bit Shifts & Rotation (`SHL`, `SHR`, `ROT`)](#74-bit-shifts--rotation)
   - [Stack Operations (`PUSH`, `POP`)](#75-stack-operations)
   - [Control Flow & Subroutines (`CMP`, `JMP`, `JMPZ`, `JMPN`, `CALL`, `RET`, `HLT`)](#76-control-flow--subroutines)
8. [Annotated Program Walkthroughs](#8-annotated-program-walkthroughs)
9. [Implementation Notes & Edge Cases](#9-implementation-notes--edge-cases)

---

## 1. Overview & CLI Usage

The assembler translates human-readable 16-bit assembly programs into hexadecimal machine code formatted for Logisim's ROM/RAM loader (`v2.0 raw`). It operates in three stages:

1. **Tokenizer** ([`internal/tokenizer.go`](internal/tokenizer.go)): Converts source text into a stream of tokens (instructions, parameters, literals, labels, punctuation, and newlines), stripping comments and spaces.
2. **Parser** ([`internal/parser.go`](internal/parser.go)): Validates line structure and instruction operand counts/types against [`internal/keywords.go`](internal/keywords.go), producing an intermediate linked list of `Fragment` nodes ([`internal/fragments.go`](internal/fragments.go)).
3. **Two-Pass Assembler** ([`internal/assembler.go`](internal/assembler.go)):
   - **Pass 1** computes 16-bit word addresses for all labels.
   - **Pass 2** encodes each instruction into one or two 16-bit words and writes the Logisim output.

### Running the Assembler

```bash
./assembler -i <inputFile> -o <outputFile> [-v]
```

| Flag | Description |
|---|---|
| `-i` | Path to the input assembly source file (required) |
| `-o` | Path to the output Logisim raw file (required) |
| `-v` | Verbose mode: prints `BASE SR0 SR1 DST OP` binary fields to stdout |

You can also run via the [`Makefile`](Makefile):

```bash
make compile p=test_all
```

---

## 2. Lexical Structure

### Case Sensitivity

Keyword matching is **strictly case-sensitive**:
- **Instruction mnemonics** must be **uppercase** (`MOV`, `ADD`, `HLT`, etc.).
- **Registers and I/O ports** must be **lowercase** (`r0`–`r7`, `in0`–`in7`, `out0`–`out7`).

Any alphanumeric identifier not matching a reserved keyword is treated as a label identifier (e.g., `mov` or `R0` would be parsed as a label, not an instruction or register).

### Comments

Comments begin with a semicolon (`;`) and extend to the end of the line (`\n`) or end of file:

```asm
; Full-line comment
MOV r0, 100         ; Inline comment
```

### Whitespace & Line Endings

- Only ASCII space (`' '`) is treated as horizontal whitespace. Tabs (`\t`) or carriage returns (`\r`) are not skipped and will cause a tokenizer panic (`unexpected token`).
- Instructions and label definitions are terminated by newline (`\n`) or EOF.
- Empty lines and comment-only lines are ignored.

### Numeric Literals

All numeric literals represent **unsigned 16-bit integers** (`0` to `65535`). Negative signs (`-`) are not supported by the tokenizer.

| Format | Prefix | Allowed Digits | Examples |
|---|---|---|---|
| Decimal | *(none)* | `0`–`9` | `0`, `10`, `123`, `65535` |
| Hexadecimal | `0x` | `0`–`9`, `a`–`f`, `A`–`F` | `0x0`, `0x0F`, `0x100`, `0xFFFF`, `0xffff` |
| Binary | `0b` | `0`, `1` | `0b0010`, `0b10101010`, `0b00000001` |

> **Note:** The hex and binary prefixes `0x` and `0b` are case-sensitive (lowercase `x` and `b` only).

### Identifiers & Labels

Label names consist solely of ASCII alphanumeric characters (`a`–`z`, `A`–`Z`, `0`–`9`), must begin with a letter (words starting with digits are parsed as numbers), and must not collide with any reserved keyword. Underscores (`_`) and hyphens (`-`) are not permitted.

### Punctuation

| Token | Meaning |
|---|---|
| `,` | Separates instruction operands |
| `:` | Terminates a label definition (`labelName:`) |
| `[` `]` | Indirect memory addressing around a register (`[r0]`) |
| `;` | Begins a single-line comment |

---

## 3. Program Structure & Labels

A program consists of a sequence of lines, where each non-empty line contains either a **label definition** or an **instruction**.

### Label Definitions

A label definition binds a symbolic name to the 16-bit word address of the instruction that follows it:

```asm
loop:
    MOV r1, 0xFFFF
    STR [r0], r1
    INC r0
    JMP loop
```

- A label definition has the syntax `<label>:` and **must appear on its own line** (it cannot share a line with an instruction).
- Labels occupy **0 words** in the generated machine code.
- Forward references (jumping to or calling a label defined later in the file) are supported because the assembler uses two passes.

### Word Addressing & Instruction Sizing

Memory is addressed in **16-bit words**, starting at address `0`:
- An instruction with **no literal or label operand** occupies **1 word** (16 bits).
- An instruction with a **literal or label operand** (stored in `Src1`) occupies **2 words** (32 bits): the 16-bit base instruction word followed immediately by the 16-bit literal or resolved label address.

---

## 4. CPU Resources & Operands

Based on [`internal/keywords.go`](internal/keywords.go), [`internal/token.go`](internal/token.go), and the test programs in [`programs/`](programs/), the target CPU exposes the following resources:

### General-Purpose Registers (`ParameterTypeRegister`)

Eight 16-bit registers: `r0`, `r1`, `r2`, `r3`, `r4`, `r5`, `r6`, `r7` (encoded as `0`–`7`).

### Input Ports (`ParameterTypeInput`)

Eight 16-bit input ports: `in0`, `in1`, `in2`, `in3`, `in4`, `in5`, `in6`, `in7` (encoded as `0`–`7`). Used as a source operand in `MOV`.

### Output Ports (`ParameterTypeOutput`)

Eight 16-bit output ports: `out0`, `out1`, `out2`, `out3`, `out4`, `out5`, `out6`, `out7` (encoded as `0`–`7`). Used as a destination operand in `MOV`.

### Indirect Register Address (`ParameterTypeAddress`)

Syntax: `[r0]` through `[r7]`.
The register inside the brackets holds the 16-bit memory address to read from (`LOAD`) or write to (`STR`). Only registers `r0`–`r7` are valid inside brackets.

### Immediate Literals & Labels (`ParameterTypeLiteral`, `ParameterTypeLabel`)

16-bit constant values or label names (resolved to their 16-bit word address). Always encoded in the extension word (`Src1` position) with `OP = 11`.

---

## 5. Binary Instruction Encoding & Output Format

### 16-Bit Base Word Layout

Every instruction encodes into a 16-bit base word partitioned into five fields:

```text
 15  14  13  12  11 | 10   9   8 |  7   6   5 |  4   3   2 |  1   0
+-------------------+------------+------------+------------+--------+
|   BASE (Opcode)   |    SR0     |    SR1     |    DST     |   OP   |
|      5 bits       |   3 bits   |   3 bits   |   3 bits   | 2 bits |
+-------------------+------------+------------+------------+--------+
```

| Bit Range | Width | Constant in `token.go` | Field | Description |
|---|---|---|---|---|
| `15..11` | 5 bits | `OutputOffsetInst = 11` | `BASE` | Opcode (`0`–`23`) |
| `10..8` | 3 bits | `OutputOffsetSrc0 = 8` | `SR0` | Source 0 register (`0`–`7`, or `0` if unused) |
| `7..5` | 3 bits | `OutputOffsetSrc1 = 5` | `SR1` | Source 1 register / input port / indirect address register (`0`–`7`, or `0` when `Src1` is a literal/label) |
| `4..2` | 3 bits | `OutputOffsetDest = 2` | `DST` | Destination register / output port (`0`–`7`, or `0` if unused) |
| `1..0` | 2 bits | `OutputOffsetOps = 0` | `OP` | Mode / extension flags |

### `OP` Bits (`1..0`) Encoding

The assembler determines `OP` in [`getOpsValue`](internal/assembler.go#L140-L154) using the following priority order:

| Condition (checked top to bottom) | `OP` (binary) | Meaning |
|---|---|---|
| `Src1` is a literal or label (`ParameterTypeLiteral` / `ParameterTypeLabel`) | `11` | Extended (2-word) instruction: 16-bit value follows in the next word |
| `Src1` is an input port (`ParameterTypeInput`) | `01` | `Src1` selects input port `in0`–`in7` |
| `Dest` is an output port (`ParameterTypeOutput`) | `10` | `Dest` selects output port `out0`–`out7` |
| Otherwise | `00` | Standard register, indirect memory, or parameterless instruction |

> **Precedence Note:** Because `IsLiteralType()` is checked before `ParameterTypeOutput`, writing a literal directly to an output port (e.g., `MOV out1, 42`) sets `OP = 11` (and `DST = 1`), with `42` placed in the extension word. Similarly, `MOV out2, in1` matches `ParameterTypeInput` before `ParameterTypeOutput`, setting `OP = 01`, `DST = 2`, and `SR1 = 1`.

### 32-Bit (2-Word) Extended Instruction Layout

When `OP = 11`, a second 16-bit word immediately follows the base instruction word:

```text
Word N:   [ BASE (5) | SR0 (3) | 000 (3) | DST (3) | 11 (2) ]
Word N+1: [          16-bit Literal or Label Address          ]
```

### Logisim Output Format

The output file begins with the Logisim raw image header:

```text
v2.0 raw
```

Followed by space-separated lowercase hexadecimal words (without `0x` prefix or zero-padding), wrapped with a newline after every 10 words.

For example, `programs/test_control` produces:

```text
v2.0 raw
1 b803 a 2003 6 b000 3 ffff 7 ffff 
b ffff f ffff 13 ffff b000 
```

---

## 6. Instruction Set Summary

All 24 instructions (`BASE` `0`–`23`) defined in [`internal/keywords.go`](internal/keywords.go):

| Opcode | Mnemonic | Valid Syntax Forms | Category | Words |
|---:|---|---|---|---|
| `0` | `MOV` | `MOV dest, src1` | Data Transfer / I/O | 1 or 2 |
| `1` | `LOAD` | `LOAD dest, src1` | Memory | 1 or 2 |
| `2` | `STR` | `STR addr, src0` | Memory | 1 or 2 |
| `3` | `JMP` | `JMP target` | Control Flow | 2 |
| `4` | `JMPZ` | `JMPZ target` | Control Flow | 2 |
| `5` | `JMPN` | `JMPN target` | Control Flow | 2 |
| `6` | `ADD` | `ADD dest, src1` / `ADD dest, src0, src1` | Arithmetic | 1 or 2 |
| `7` | `SUB` | `SUB dest, src1` / `SUB dest, src0, src1` | Arithmetic | 1 or 2 |
| `8` | `INC` | `INC dest` / `INC dest, src1` | Arithmetic | 1 or 2 |
| `9` | `DEC` | `DEC dest` / `DEC dest, src1` | Arithmetic | 1 or 2 |
| `10` | `AND` | `AND dest, src1` / `AND dest, src0, src1` | Logic | 1 or 2 |
| `11` | `OR` | `OR dest, src1` / `OR dest, src0, src1` | Logic | 1 or 2 |
| `12` | `NOT` | `NOT dest` / `NOT dest, src1` | Logic | 1 or 2 |
| `13` | `PUSH` | `PUSH src1` | Stack | 1 or 2 |
| `14` | `POP` | `POP dest` | Stack | 1 |
| `15` | `SHL` | `SHL dest, src1` / `SHL dest, src0, src1` | Shift / Rotate | 1 or 2 |
| `16` | `SHR` | `SHR dest, src1` / `SHR dest, src0, src1` | Shift / Rotate | 1 or 2 |
| `17` | `ROT` | `ROT dest, src1` / `ROT dest, src0, src1` | Shift / Rotate | 1 or 2 |
| `18` | `MUL` | `MUL dest, src1` / `MUL dest, src0, src1` | Arithmetic | 1 or 2 |
| `19` | `DIV` | `DIV dest, src1` / `DIV dest, src0, src1` | Arithmetic | 1 or 2 |
| `20` | `CALL` | `CALL target` | Subroutine | 2 |
| `21` | `RET` | `RET` | Subroutine | 1 |
| `22` | `HLT` | `HLT` | System | 1 |
| `23` | `CMP` | `CMP src0, src1` | Control Flow | 1 or 2 |

### Two-Operand Shorthand for Three-Operand Instructions

For `ADD`, `SUB`, `AND`, `OR`, `SHL`, `SHR`, `ROT`, `MUL`, and `DIV`, the two-operand form automatically encodes the first operand into **both** `DST` and `SR0` (via `.WithOffset(OutputOffsetSrc0)` in [`internal/keywords.go`](internal/keywords.go)):

```asm
ADD r0, r1       ; Equivalent to: ADD r0, r0, r1 (DST=r0, SR0=r0, SR1=r1)
ADD r0, 15       ; Equivalent to: ADD r0, r0, 15 (DST=r0, SR0=r0, ext=15)
```

---

## 7. Instruction Reference

Notation used below:
- `reg`: Register `r0`–`r7`
- `in`: Input port `in0`–`in7`
- `out`: Output port `out0`–`out7`
- `[reg]`: Memory address stored in `r0`–`r7`
- `lit`: 16-bit unsigned literal (`decimal`, `0x...`, `0b...`)
- `label`: Label identifier resolved to a 16-bit word address

---

### 7.1 Data Transfer & I/O

#### `MOV` (Opcode `0`)

Copies a value from a register, input port, or immediate literal into a register or output port.

- **Syntax:** `MOV <dest>, <src1>`
- **Operands:**
  - `<dest>` → `DST`: `reg` or `out`
  - `<src1>` → `SR1` / ext: `reg`, `in`, or `lit`
- **Unused fields:** `SR0 = 0`
- **Examples** (from [`programs/test_io`](programs/test_io)):
  ```asm
  MOV r0, 100         ; Load literal into register (OP=11, 2 words)
  MOV r1, r0          ; Copy register to register (OP=00, 1 word)
  MOV r2, in0         ; Read input port in0 into r2 (OP=01, 1 word)
  MOV out0, r1        ; Write r1 to output port out0 (OP=10, 1 word)
  MOV out1, 42        ; Write literal 42 to out1 (OP=11, 2 words)
  MOV out2, in1       ; Transfer input port in1 to out2 (OP=01, 1 word)
  ```

---

#### `LOAD` (Opcode `1`)

Loads a 16-bit word from memory into a register.

- **Syntax:** `LOAD <dest>, <addr>`
- **Operands:**
  - `<dest>` → `DST`: `reg`
  - `<addr>` → `SR1` / ext: `[reg]`, `lit`, or `label`
- **Unused fields:** `SR0 = 0`
- **Examples** (from [`programs/test_all`](programs/test_all) and [`programs/test_memory`](programs/test_memory)):
  ```asm
  LOAD r3, 0x100      ; Direct load from address 0x100 (OP=11, 2 words)
  LOAD r4, [r0]       ; Indirect load from address held in r0 (OP=00, 1 word)
  LOAD r5, dataLabel  ; Load from label address (OP=11, 2 words)
  ```

---

#### `STR` (Opcode `2`)

Stores a register's 16-bit value into memory.

- **Syntax:** `STR <addr>, <src0>`
- **Operands:**
  - `<addr>` → `SR1` / ext: `[reg]`, `lit`, or `label`
  - `<src0>` → `SR0`: `reg`
- **Unused fields:** `DST = 0`
- **Note:** Unlike `LOAD`, the destination memory address comes first and maps to `SR1` (or the extension word), while the value register comes second and maps to `SR0`. Literals are not allowed as the second operand.
- **Examples** (from [`programs/test_memory`](programs/test_memory)):
  ```asm
  STR 0x0, r0         ; Store r0 at direct address 0x0 (OP=11, 2 words)
  STR [r1], r0        ; Store r0 at indirect address in r1 (OP=00, 1 word)
  ```

---

### 7.2 Arithmetic

#### `ADD` (Opcode `6`)

Adds two 16-bit values and stores the result in `<dest>`: `dest = src0 + src1`.

- **Syntax:**
  - `ADD <dest>, <src1>` (`DST = SR0 = dest`)
  - `ADD <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples**:
  ```asm
  ADD r0, r1          ; r0 = r0 + r1 (1 word)
  ADD r1, 0x02        ; r1 = r1 + 2 (2 words)
  ADD r2, r0, r1      ; r2 = r0 + r1 (1 word)
  ADD r2, r0, 0x05    ; r2 = r0 + 5 (2 words)
  ```

---

#### `SUB` (Opcode `7`)

Subtracts `src1` from `src0` and stores the result in `<dest>`: `dest = src0 - src1`.

- **Syntax:**
  - `SUB <dest>, <src1>` (`DST = SR0 = dest`)
  - `SUB <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples**:
  ```asm
  SUB r0, r1          ; r0 = r0 - r1
  SUB r0, 3           ; r0 = r0 - 3
  SUB r2, r0, r1      ; r2 = r0 - r1
  ```

---

#### `INC` (Opcode `8`)

Increments a register (or adds `src1` in its 2-operand form).

- **Syntax:**
  - `INC <dest>` (`DST = dest`, `SR0 = 0`, `SR1 = 0`, `OP = 00`)
  - `INC <dest>, <src1>` (`DST = SR0 = dest`, `SR1` / ext = `src1`)
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src1>` → `SR1` / ext *(2-operand form only)*: `reg` or `lit`
- **Examples** (from [`programs/test_arithmetic`](programs/test_arithmetic)):
  ```asm
  INC r0              ; Increment r0 (1 word)
  INC r0, 2           ; 2-operand form accepted by assembler (2 words)
  ```

---

#### `DEC` (Opcode `9`)

Decrements a register (or uses `src1` in its 2-operand form).

- **Syntax:**
  - `DEC <dest>` (`DST = dest`, `SR0 = 0`, `SR1 = 0`, `OP = 00`)
  - `DEC <dest>, <src1>` (`DST = SR0 = dest`, `SR1` / ext = `src1`)
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src1>` → `SR1` / ext *(2-operand form only)*: `reg` or `lit`
- **Examples** (from [`programs/test_arithmetic`](programs/test_arithmetic)):
  ```asm
  DEC r0              ; Decrement r0 (1 word)
  DEC r0, 2           ; 2-operand form accepted by assembler (2 words)
  ```

---

#### `MUL` (Opcode `18`)

Multiplies `src0` by `src1` and stores the result in `<dest>`: `dest = src0 * src1`.

- **Syntax:**
  - `MUL <dest>, <src1>` (`DST = SR0 = dest`)
  - `MUL <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples** (from [`programs/test_arithmetic`](programs/test_arithmetic)):
  ```asm
  MUL r0, r1          ; r0 = r0 * r1
  MUL r0, 4           ; r0 = r0 * 4
  MUL r2, r0, r1      ; r2 = r0 * r1
  ```

---

#### `DIV` (Opcode `19`)

Divides `src0` by `src1` and stores the quotient in `<dest>`: `dest = src0 / src1`.

- **Syntax:**
  - `DIV <dest>, <src1>` (`DST = SR0 = dest`)
  - `DIV <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples** (from [`programs/test_arithmetic`](programs/test_arithmetic)):
  ```asm
  DIV r0, r1          ; r0 = r0 / r1
  DIV r2, 0x02        ; r2 = r2 / 2
  DIV r3, 0b0010      ; r3 = r3 / 2
  DIV r4, r0, r1      ; r4 = r0 / r1
  ```

---

### 7.3 Bitwise Logic

#### `AND` (Opcode `10`)

Performs bitwise AND: `dest = src0 & src1`.

- **Syntax:**
  - `AND <dest>, <src1>` (`DST = SR0 = dest`)
  - `AND <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples** (from [`programs/test_logic`](programs/test_logic)):
  ```asm
  AND r0, r1
  AND r0, 0x0F
  AND r3, 0b1010
  ```

---

#### `OR` (Opcode `11`)

Performs bitwise OR: `dest = src0 | src1`.

- **Syntax:**
  - `OR <dest>, <src1>` (`DST = SR0 = dest`)
  - `OR <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples** (from [`programs/test_logic`](programs/test_logic)):
  ```asm
  OR r0, r1
  OR r0, 0xF0
  OR r3, 0b0011
  ```

---

#### `NOT` (Opcode `12`)

Performs bitwise negation (one's complement).

- **Syntax:**
  - `NOT <dest>` (`DST = dest`, `SR0 = 0`, `SR1 = 0`, `OP = 00`)
  - `NOT <dest>, <src1>` (`DST = dest`, `SR0 = 0`, `SR1` / ext = `src1`)
- **Operands:**
  - `<dest>` → `DST`: `reg`
  - `<src1>` → `SR1` / ext *(2-operand form only)*: `reg` or `lit`
- **Note:** Unlike `ADD`/`AND`/`OR`, the 2-operand form of `NOT` does **not** copy `<dest>` into `SR0`.
- **Examples** (from [`programs/test_logic`](programs/test_logic) and [`programs/test_all`](programs/test_all)):
  ```asm
  NOT r0              ; Bitwise NOT on r0 (1 word)
  NOT r4, r5          ; r4 = ~r5 (1 word)
  NOT r4, 0xFF        ; r4 = ~0xFF (2 words)
  ```

---

### 7.4 Bit Shifts & Rotation

#### `SHL` (Opcode `15`)

Shifts `src0` left by `src1` bits: `dest = src0 << src1`.

- **Syntax:**
  - `SHL <dest>, <src1>` (`DST = SR0 = dest`)
  - `SHL <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples** (from [`programs/test_shift`](programs/test_shift)):
  ```asm
  SHL r0, r1
  SHL r0, 1
  SHL r2, 0x02
  ```

---

#### `SHR` (Opcode `16`)

Shifts `src0` right by `src1` bits: `dest = src0 >> src1`.

- **Syntax:**
  - `SHR <dest>, <src1>` (`DST = SR0 = dest`)
  - `SHR <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples** (from [`programs/test_shift`](programs/test_shift)):
  ```asm
  SHR r0, r1
  SHR r2, 1
  SHR r3, 0x02
  ```

---

#### `ROT` (Opcode `17`)

Rotates the 16 bits of `src0` by `src1` bit positions and stores the result in `<dest>`.

- **Syntax:**
  - `ROT <dest>, <src1>` (`DST = SR0 = dest`)
  - `ROT <dest>, <src0>, <src1>`
- **Operands:**
  - `<dest>` → `DST` (and `SR0` in 2-operand form): `reg`
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Examples** (from [`programs/rotation`](programs/rotation) and [`programs/test_shift`](programs/test_shift)):
  ```asm
  ROT r0, 1           ; Rotate r0 by 1 bit
  ROT r0, r1          ; Rotate r0 by r1 bits
  ROT r2, 0x04        ; Rotate r2 by 4 bits
  ```

---

### 7.5 Stack Operations

#### `PUSH` (Opcode `13`)

Pushes a 16-bit register value or immediate literal onto the hardware stack.

- **Syntax:** `PUSH <src1>`
- **Operands:**
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Unused fields:** `SR0 = 0`, `DST = 0`
- **Examples** (from [`programs/test_stack`](programs/test_stack)):
  ```asm
  PUSH r0             ; Push register r0 (OP=00, 1 word)
  PUSH 0xDEAD         ; Push literal 0xDEAD (OP=11, 2 words)
  ```

---

#### `POP` (Opcode `14`)

Pops the top 16-bit word from the hardware stack into a register.

- **Syntax:** `POP <dest>`
- **Operands:**
  - `<dest>` → `DST`: `reg`
- **Unused fields:** `SR0 = 0`, `SR1 = 0`, `OP = 00`
- **Example** (from [`programs/test_stack`](programs/test_stack)):
  ```asm
  POP r3              ; Pop top of stack into r3 (1 word)
  ```

---

### 7.6 Control Flow & Subroutines

#### `CMP` (Opcode `23`)

Compares `src0` against `src1` (computing `src0 - src1` without storing the result) to update the CPU's zero and negative condition flags for subsequent `JMPZ` / `JMPN` instructions.

- **Syntax:** `CMP <src0>, <src1>`
- **Operands:**
  - `<src0>` → `SR0`: `reg`
  - `<src1>` → `SR1` / ext: `reg` or `lit`
- **Unused fields:** `DST = 0`
- **Examples** (from [`programs/test_all`](programs/test_all)):
  ```asm
  CMP r0, r1          ; Compare r0 with r1 (OP=00, 1 word)
  CMP r0, 10          ; Compare r0 with 10 (OP=11, 2 words)
  ```

---

#### `JMP` (Opcode `3`)

Unconditional jump to a 16-bit instruction address.

- **Syntax:** `JMP <target>`
- **Operands:**
  - `<target>` → ext (`Src1`): `lit` or `label`
- **Unused fields:** `SR0 = 0`, `SR1 = 0`, `DST = 0`, `OP = 11` (always 2 words)
- **Examples**:
  ```asm
  JMP loop
  JMP 0x80
  ```

---

#### `JMPZ` (Opcode `4`)

Conditional jump if the zero flag is set (e.g., `src0 == src1` after `CMP`).

- **Syntax:** `JMPZ <target>`
- **Operands:**
  - `<target>` → ext (`Src1`): `lit` or `label`
- **Unused fields:** `SR0 = 0`, `SR1 = 0`, `DST = 0`, `OP = 11` (always 2 words)
- **Examples**:
  ```asm
  CMP r0, 10
  JMPZ equalLabel
  ```

---

#### `JMPN` (Opcode `5`)

Conditional jump if the negative flag is set.

- **Syntax:** `JMPN <target>`
- **Operands:**
  - `<target>` → ext (`Src1`): `lit` or `label`
- **Unused fields:** `SR0 = 0`, `SR1 = 0`, `DST = 0`, `OP = 11` (always 2 words)
- **Examples**:
  ```asm
  CMP r0, 5
  JMPN negfound
  ```

---

#### `CALL` (Opcode `20`)

Calls a subroutine at `<target>`, saving the return address so `RET` can resume execution at the instruction following `CALL`.

- **Syntax:** `CALL <target>`
- **Operands:**
  - `<target>` → ext (`Src1`): `lit` or `label`
- **Unused fields:** `SR0 = 0`, `SR1 = 0`, `DST = 0`, `OP = 11` (always 2 words)
- **Examples**:
  ```asm
  CALL calc
  CALL 0x90
  ```

---

#### `RET` (Opcode `21`)

Returns from a subroutine invoked by `CALL`.

- **Syntax:** `RET`
- **Operands:** None
- **Encoding:** `0xA800` (`BASE=21`, `SR0=0`, `SR1=0`, `DST=0`, `OP=00`, 1 word)

---

#### `HLT` (Opcode `22`)

Halts CPU execution.

- **Syntax:** `HLT`
- **Operands:** None
- **Encoding:** `0xB000` (`BASE=22`, `SR0=0`, `SR1=0`, `DST=0`, `OP=00`, 1 word)

---

## 8. Annotated Program Walkthroughs

### Example 1: Conditional Branching & Word Addressing ([`programs/test_control`](programs/test_control))

```asm
MOV r0, in0         ; Word 0:  BASE=0,  SR0=0, SR1=0(in0), DST=0(r0), OP=01 -> 0x0001
CMP r0, 10          ; Word 1:  BASE=23, SR0=0(r0), SR1=0, DST=0, OP=11    -> 0xB803
                    ; Word 2:  Literal 10                                   -> 0x000A
JMPZ label          ; Word 3:  BASE=4,  SR0=0, SR1=0, DST=0, OP=11          -> 0x2003
                    ; Word 4:  Resolved address of `label` (6)              -> 0x0006
HLT                 ; Word 5:  BASE=22, SR0=0, SR1=0, DST=0, OP=00          -> 0xB000

label:              ; Symbol `label` = Word 6
    MOV r0, 0xffff  ; Word 6..7:   0x0003, 0xFFFF
    MOV r1, 0xffff  ; Word 8..9:   0x0007, 0xFFFF
    MOV r2, 0xffff  ; Word 10..11: 0x000B, 0xFFFF
    MOV r3, 0xffff  ; Word 12..13: 0x000F, 0xFFFF
    MOV r4, 0xffff  ; Word 14..15: 0x0013, 0xFFFF
    HLT             ; Word 16:     0xB000
```

Generated Logisim output:

```text
v2.0 raw
1 b803 a 2003 6 b000 3 ffff 7 ffff 
b ffff f ffff 13 ffff b000 
```

### Example 2: Subroutines & Rotating Output ([`programs/rotation`](programs/rotation))

```asm
; This program rotates the bits of each register and output it

    MOV r0, 0b00000001
    MOV r1, 0b00000010
    MOV r2, 0b00000100
    MOV r3, 0b00001000
    MOV r4, 0b00010000
    MOV r5, 0b00100000
    MOV r6, 0b01000000
    MOV r7, 0b10000000

loop:
    CALL calc
    JMP loop

calc:
    ROT r0, 1
    ROT r1, 1
    ROT r2, 1
    ROT r3, 1
    ROT r4, 1
    ROT r5, 1
    ROT r6, 1
    ROT r7, 1

    MOV out0, r0
    MOV out1, r1
    MOV out2, r2
    MOV out3, r3
    MOV out4, r4
    MOV out5, r5
    MOV out6, r6
    MOV out7, r7

    RET
```

---

## 9. Implementation Notes & Edge Cases

When writing assembly for this assembler, keep the following parser/assembler behaviors in mind:

1. **No tabs or CRLF line endings:** [`skipSpaces()`](internal/tokenizer.go#L106-L110) only skips `' '` (ASCII space). Tabs (`\t`) and `\r` trigger an `unexpected token` panic. Use spaces and LF (`\n`) line endings.
2. **Alphanumeric-only label names:** [`isAlnum()`](internal/utils.go#L9-L11) only permits `0-9`, `a-z`, `A-Z`. Characters like `_` in labels (e.g., `my_label:`) will panic in the tokenizer.
3. **Undefined labels:** In [`getLiteralValue()`](internal/assembler.go#L112-L125), if a label used as an operand is missing from `symbolTable`, Pass 1 still incremented `count` by 2, while Pass 2 omits the extension word—causing address misalignment. Always verify that every referenced label is defined.
4. **Indirect addressing restrictions:** Bracketed `[rx]` operands are only accepted by `LOAD` (2nd param) and `STR` (1st param), and only accept `r0`–`r7` inside the brackets.
5. **Diagnostic errors panic:** Syntax, type, or arity errors (such as passing a literal as the second operand of `STR`, or passing an operand to `RET`/`HLT`) raise a Go panic with `line <n> col <m>: <message>`.
