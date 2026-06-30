JTAG-TAP-Controller
This project implements a 16-state JTAG TAP (Test Access Port) Controller in Verilog, compliant with the IEEE 1149.1 standard. The TAP controller is a key part of boundary scan testing in digital systems, allowing test and debug access to on-chip components without physical probing. It features a clean, modular FSM design and includes a simulation testbench that drives TMS sequences to verify correct TAP state transitions.

what is a TAP Controller?
The Test Access Port (TAP) Controller is a finite state machine that governs the operation of the JTAG interface. It controls data flow between the JTAG interface and internal scan chains through instructions and data registers. This project simulates that FSM, enabling transitions between the 16 standardized TAP states using TCK, TMS, and TRST_N.

TAP Controller State Encoding
