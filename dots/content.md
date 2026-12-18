# DOTS content and composition

Version 0.3.0.

## 1. Introduction

This document specifies the content that the runs of a DOTS stream carry,
the encoding of that content, the composition of the runs into the
surface of the grid, and the timing at which a presenter displays
successive frames. It completes the binary format specified in
[DOTS-BINARY].

Section 1 of [DOTS-BINARY] states how the versions of the two documents
relate.

The presentation of a surface is outside this document, apart from the
timing of frames, which Section 7 specifies. Section 5 describes, for
information, one presentation of blocks.

### 1.1. Conventions

- The conventions of Section 1.1 of [DOTS-BINARY] apply, including the
  requirement IDs. The section prefixes used here differ from those of
  [DOTS-BINARY].
- The normative parts of this document are the requirements and the
  definitions in Section 2. All other text is explanatory.

## 2. Terminology

The terms of Section 2 of [DOTS-BINARY] apply. This document adds the
following.

- **Pixel**: an element of a block, either on or off.
- **Block**: the content of a cell: a matrix of pixels, 2 columns wide
  and 4 rows high, encoded as one octet.
- **Decoded run**: the position of a run together with the blocks
  obtained from its `data`.
- **State**: the block of every cell.
- **Initial state**: the state in which every cell has the block 0x00.
- **Surface**: the block of every cell, as it is to be presented.
- **Presenter**: a reader that shows a surface to a person.
- **Displaying a frame**: showing the surface of the state left by the
  frame.

## 3. Decoded runs

Decoding turns the `data` of a run into blocks. All other sections of
this document work on decoded runs.

- **DEC-1** A reader shall decode the `data` of a run into one block per
  octet.
- **DEC-2** A reader shall assign the `i`-th block of a decoded run,
  counting from 0, to cell `(x + i, y)`, where `(x, y)` is the
  `position` of the run.
- **DEC-3** Every block of a decoded run shall be assigned to a cell
  inside the grid.

## 4. Blocks

- **PIX-1** The pixels of a block are numbered from 0 in row-major
  order: from the top-left pixel, left to right and top to bottom. Bit
  `n` of the octet of a block is set if and only if pixel `n` is on.

Example: the block 0x39 has bits 0, 3, 4 and 5 set. Its pixels, with
`#` for on and `.` for off, are:

```
# .
. #
# #
. .
```

## 5. Braille patterns

A presenter can show the block of a cell as one Unicode Braille Pattern
[UNICODE]. Its code point is U+2800 plus the sum of the values added by
the set bits of the block:

| Set bit     | 0    | 1    | 2    | 3    | 4    | 5    | 6    | 7    |
|-------------|------|------|------|------|------|------|------|------|
| Value added | 0x01 | 0x08 | 0x02 | 0x10 | 0x04 | 0x20 | 0x40 | 0x80 |

Example: the block 0x39 has bits 0, 3, 4 and 5 set, which add 0x01,
0x10, 0x04 and 0x20. The sum is 0x35, so the code point is U+2835,
which is `⠵`.

## 6. Composition

- **CMP-1** A reader shall apply the decoded runs of a frame in the
  order they appear in the stream, starting from the initial state if
  the frame is the first or has a `clear`, otherwise from the state
  left by the preceding frame.
- **CMP-2** A reader shall apply a decoded run by setting, for each of
  its blocks, the block of the cell it is assigned to, and shall change
  nothing else.

A `clear` in the first frame is redundant, so a writer may omit it.

Example: frames 1 and 2 address cell `(3, 0)`, frame 3 clears the grid.
The last column shows that cell after each step.

| Frame | Decoded content at `(3, 0)` | Block |
|-------|-----------------------------|-------|
| 1     | 0xFF                        | 0xFF  |
| 2     | 0x39                        | 0x39  |
| 3     | `clear`                     | 0x00  |

## 7. Presentation timing

- **TIM-1** If `frame-rate` is not 0, a presenter shall attempt to
  display subsequent frames at `frame-rate` Hz.
- **TIM-2** If `frame-rate` is 0, a presenter shall display each frame
  as soon as it has read the `end-of-blocks` of the frame.

If a presenter has not read a frame by the time TIM-1 calls for its
display, the behaviour of the presenter is outside this document.

## 8. Conformance

The requirements of this document apply in addition to those of
[DOTS-BINARY], where Section 7 defines a stream requirement.

- **CON-1** A writer shall emit only streams that satisfy every stream
  requirement of this document.
- **CON-2** A reader shall reject every stream that does not satisfy
  every stream requirement of this document, with the error that
  Section 8 of [DOTS-BINARY] specifies, and shall satisfy every
  requirement of this document whose subject it is.

Table 1: the code and offset of each stream requirement of this
document, as ERR-3 of [DOTS-BINARY] refers to them.

| Requirement | Code           | Offset of                                                              |
|-------------|----------------|------------------------------------------------------------------------|
| DEC-3       | `OUTSIDE_GRID` | the first octet of the first block assigned to a cell outside the grid |

## 9. References

### 9.1. Normative references

- [DOTS-BINARY] DOTS binary format, version 0.3.

### 9.2. Informative references

- [UNICODE] The Unicode Consortium, The Unicode Standard.

[DOTS-BINARY]: binary.md
[UNICODE]: https://www.unicode.org/versions/latest/
