# Hamming-Code-Encoder-Decoder-Verilog-
A Verilog implementation of a Hamming(7,4) Encoder and Decoder capable of generating parity bits, detecting single-bit errors, and correcting them using syndrome logic. Includes separate testbenches for encoder and decoder with XSIM simulation support in Vivado.
Hamming Code Encoder–Decoder (Verilog)

This project implements a Hamming(7,4) Encoder and Decoder in Verilog. It is capable of:

Encoding 4-bit data into a 7-bit Hamming code

Detecting and correcting single-bit errors

Identifying error positions using the syndrome

Recovering the original data even if one bit gets flipped

The project contains:

✔ Hamming Encoder Module

Takes 4-bit input data

Generates 3 parity bits

Produces a 7-bit encoded output

Follows even-parity Hamming code logic

Useful for communication systems and memory protection

✔ Hamming Decoder Module

Accepts a 7-bit encoded input (possibly corrupted)

Computes syndrome bits

Detects which bit is wrong

Corrects the wrong bit (single-bit error correction)

Extracts final 4-bit corrected data

✔ Separate Testbenches

encoder_tb.v → Simulates the encoder

decoder_tb.v → Simulates the decoder

Both testbenches are designed for Vivado XSIM and show waveform-level behavior.

✔ Simulation

The encoder testbench verifies:

Correct parity generation

Correct 7-bit output

The decoder testbench verifies:

Error detection

Error correction

Proper syndrome calculation

Corrected data output

🌟 What You Can Learn From This Project

How error detection and correction works in hardware

How Hamming codes protect data

How to write clean, modular Verilog code

How to build and run separate testbenches in Vivado

How syndrome bits trace the exact position of the error
