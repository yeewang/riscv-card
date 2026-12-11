# RISC-V Reference Card

An unofficial, print-friendly reference for the RISC-V unprivileged instruction set,
checked against the [RISC-V Instruction Set Manual, Volume I, release 20260120][RV].
[Updated PDF](output/pdf/riscv-card.pdf) · [Original upstream PDF][pdf]

## Compiling

Compile the root document `riscv-card.tex` with [LaTeX][latex] from your system's
standard TeX distribution (TeX Live / MikTeX):

```sh
pdflatex riscv-card.tex
```

Or with [tectonic][tectonic]:

```sh
tectonic riscv-card.tex
```

## What's inside?

- RV32I and RV64I instruction formats, opcodes, and semantics
- M, A, F, D, and C encodings for RV32 and RV64, including architecture-specific forms
- Zicsr, Zifencei, and the Zicntr and Zihpm counters
- Pseudoinstructions and integer and floating-point calling conventions

See the [RVI20 profile specifications][rvi20] for mandatory and optional features.
The [Assembly Programmer's Manual][asm] defines pseudoinstructions, and the
[RISC-V ELF psABI][psabi] defines register usage and calling conventions.

Other information from the more official reference cards not specific to the
ISA, like the stack/heap memory layout, IEEE 754 floating-point layout, and size
prefixes, have been omitted.

## Why?

In RISC tradition, the assembly reference for [MIPS][mips-green-sheet]
and [RISC-V][riscv-card] fits onto a single double-sided 'Green Sheet'.

When I took [CS 61C][cs61c] at UC Berkeley in 2017, we were the first semester taught
using RISC-V, and our reference card scans from our [RISC-V textbook][patterson-hennessy]
were low-quality. I wanted a card I didn't have to squint at, so I typeset it in LaTeX.

Print the first and last pages for a double-sided RV32I opcode and calling-convention card.

## Contributing

This repository is not actively developed, but pull requests are accepted for
fixes, new ISA standard extensions, style improvements, or other such changes.
Please include a rebuilt PDF binary in your pull request.

Print-friendly format is preferred, when possible: legible font sizes, clean
page breaks and full letter page width usage.
(A4 support may be a good thing to check.)

Some ideas if you are truly motivated:

- Directly parsing the spec, banishing typos forever
- Build system to select binary or hex instruction opcodes

## Licensing

This work is licensed under the Creative Commons [CC-BY-4.0][CC] license.
(See LICENSE for the full text.)

In brief, feel free to use this for your own purposes, as long as you credit
me, and don't restrict others. (Again, read the license for the specifics.)

This work is adapted from the [RISC-V Instruction Set Manual][RV], published by
RISC-V International under [CC BY 4.0][CC].

[pdf]: https://github.com/jameslzhu/riscv-card/releases/download/latest/riscv-card.pdf
[RV]: https://docs.riscv.org/reference/isa/v20260120/unpriv/unpriv-index.html
[rvi20]: https://docs.riscv.org/reference/rva20-rvi20-rva22/v1.0/rvi20.html
[asm]: https://github.com/riscv-non-isa/riscv-asm-manual
[psabi]: https://riscv-non-isa.github.io/riscv-elf-psabi-doc/
[CC]: https://creativecommons.org/licenses/by/4.0/ "CC-BY-4.0"
[cs61c]: https://cs61c.org/
[patterson-hennessy]: https://www.elsevier.com/books/catalog/isbn/9780128203316
[riscv-card]: https://inst.eecs.berkeley.edu/~cs61c/resources/RISCV_Green_Sheet.pdf
[mips-green-sheet]: https://inst.eecs.berkeley.edu/~cs61c/resources/MIPS_Green_Sheet.pdf
[latex]: https://www.latex-project.org/get/
[tectonic]: https://tectonic-typesetting.github.io/en-US/
