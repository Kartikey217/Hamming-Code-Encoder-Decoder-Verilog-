# Hamming-Code-Encoder-Decoder-Verilog-
A Verilog implementation of a Hamming(7,4) Encoder and Decoder capable of generating parity bits, detecting single-bit errors, and correcting them using syndrome logic. Includes separate testbenches for encoder and decoder with XSIM simulation support in Vivado.
Hamming Code Encoder–Decoder (Verilog)

This project implements a Hamming(7,4) Encoder and Decoder in Verilog. It is capable of:

*Encoding 4-bit data into a 7-bit Hamming code

*Detecting and correcting single-bit errors

*Identifying error positions using the syndrome

*Recovering the original data even if one bit gets flipped

The project contains:

✔ Hamming Encoder Module

1 Takes 4-bit input data

2 Generates 3 parity bits

3 Produces a 7-bit encoded output

4 Follows even-parity Hamming code logic

5 Useful for communication systems and memory protection

✔ Hamming Decoder Module

1 Accepts a 7-bit encoded input (possibly corrupted)

2 Computes syndrome bits

3 Detects which bit is wrong

4 Corrects the wrong bit (single-bit error correction)

5 Extracts final 4-bit corrected data

✔ Separate Testbenches

# encoder_tb.v → Simulates the encoder

# decoder_tb.v → Simulates the decoder

Both testbenches are designed for Vivado XSIM and show waveform-level behavior.

✔ Simulation

The encoder testbench verifies:

1 Correct parity generation

2 Correct 7-bit output

3 The decoder testbench verifies:

4 Error detection

5 Error correction

6 Proper syndrome calculation

7 Corrected data output

🌟 What You Can Learn From This Project

* How error detection and correction works in hardware

* How Hamming codes protect data

* How to write clean, modular Verilog code

* How to build and run separate testbenches in Vivado

* How syndrome bits trace the exact position of the error
  
