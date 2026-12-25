# Duvvuri Rohith Kumar

**Electronics and Communication Engineering** · [LinkedIn](https://www.linkedin.com/in/duvvuri-rohith-kumar-a187b03a9/)

I build digital circuits in Verilog and SystemVerilog and use simulation to check how they behave at their limits. My projects also explore quantum arithmetic, embedded systems and digital communications.

## Featured work

### [Synchronous FIFO](https://github.com/duvvuri-rohith-kumar/rtl-sync-fifo) · SystemVerilog, Vivado, Artix-7

How do you fix a timing violation without adding a clock cycle? I registered the FIFO flags using the next occupancy count and moved the output registers into FPGA I/O blocks. The revised design matched the original simulation across **1,070 cycles**. In a standalone **100 MHz** benchmark, all 145 endpoints passed setup and hold checks after routing.

[RTL schematic](https://github.com/duvvuri-rohith-kumar/rtl-sync-fifo/blob/main/results/rtl.pdf) · [Full-queue waveform](https://github.com/duvvuri-rohith-kumar/rtl-sync-fifo/blob/main/results/full.png) · [Timing report](https://github.com/duvvuri-rohith-kumar/rtl-sync-fifo/blob/main/reports/routed_timing.rpt)

### [5-bit quantum ALU](https://github.com/duvvuri-rohith-kumar/quantum-5bit-alu) · Python, Qiskit, Aer

A 33-qubit circuit implements **15 operations** on two 5-bit inputs. All 15 Aer simulation examples passed. A separate verifier checked **30,720 basis-state combinations**, including subtraction with a borrow input.

[Circuit diagrams](https://github.com/duvvuri-rohith-kumar/quantum-5bit-alu/tree/main/circuits) · [Simulation results](https://github.com/duvvuri-rohith-kumar/quantum-5bit-alu/tree/main/results) · [Verification code](https://github.com/duvvuri-rohith-kumar/quantum-5bit-alu/blob/main/verify.py)

## More projects

| Project | What it demonstrates |
| --- | --- |
| [16-bit ALU](https://github.com/duvvuri-rohith-kumar/ece-labs/tree/main/alu) | How signed overflow and unsigned carry differ across [11 Verilog test vectors](https://github.com/duvvuri-rohith-kumar/ece-labs/blob/main/alu/results/waveform.png). |
| [Pico reaction timer](https://github.com/duvvuri-rohith-kumar/pico-reaction-timer) | MicroPython timing logic for randomized LED cues, false starts and timeouts, tested on a host computer. |
| [BPSK receiver](https://github.com/duvvuri-rohith-kumar/ece-labs/tree/main/bpsk) | How simulated bit error rates compare with theory over a Gaussian noise channel. |
| [Resistor color code decoder](https://github.com/duvvuri-rohith-kumar/resistor_decoder) | A Streamlit calculator that converts resistor bands into nominal resistance and tolerance limits. |
