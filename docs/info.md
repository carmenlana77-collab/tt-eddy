<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This is the default Tiny Tapeout template design, used as a smoke test before replacing it with the counter4 project.

It adds the two 8-bit inputs `ui_in` (A) and `uio_in` (B) and drives the 8-bit sum onto `uo_out` (SUM). The bidirectional pins are used as inputs only: `uio_out` and `uio_oe` are tied to 0.

## How to test

Run the cocotb testbench in `test/` with `make -B` (Icarus Verilog + cocotb).

The testbench enables the design (`ena = 1`), holds `rst_n` low for 10 clock cycles, then drives `ui_in = 20` and `uio_in = 30` and checks that `uo_out == 50`.

## External hardware

None.
