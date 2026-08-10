# Half Subtractor using Verilog

## Overview

A Half Subtractor is a combinational logic circuit used to subtract one single-bit binary number (B) from another single-bit binary number (A). It produces two outputs:

- Difference
- Borrow

---

## Truth Table

| A | B | Difference | Borrow |
|---|---|------------|--------|
|0|0|0|0|
|0|1|1|1|
|1|0|1|0|
|1|1|0|0|

---

## Boolean Equations

Difference = A ⊕ B

Borrow = A' · B

---

## Project Files

```
Half-Subtractor/
│── README.md
│── half_subtractor.v
│── half_subtractor_tb.v
│── half_subtractor.vcd
│── simulation.png
```

---

## Software Required

- Icarus Verilog
- GTKWave

---

## Compilation

```bash
iverilog -o half_subtractor half_subtractor.v half_subtractor_tb.v
```

---

## Run Simulation

```bash
vvp half_subtractor
```

---

## View Waveform

```bash
gtkwave half_subtractor.vcd
```

---

## Expected Output

```
A B | Difference Borrow
0 0 | 0 0
0 1 | 1 1
1 0 | 1 0
1 1 | 0 0
```

---

## Applications

- Arithmetic Logic Unit (ALU)
- Digital subtraction circuits
- Computer arithmetic
- Binary processing systems

---

## Author

Your Name

## License

MIT License