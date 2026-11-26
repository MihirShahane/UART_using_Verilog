UART_using_Verilog

This project is a basic implementation of UART (Universal Asynchronous Receiver-Transmitter) communication using Verilog HDL. It demonstrates how data is transmitted and received serially between two modules.

Objective

The main aim of this project was to understand the working of UART communication and get hands-on experience with designing and integrating digital modules using Verilog.

Working

The transmitter sends data serially, one bit at a time. The receiver takes this serial input and reconstructs the original data. Both modules are connected through the "UART_top" module, allowing the complete communication process to be tested.

Modules

The project consists of three modules:

1. Transmitter

- Handles the transmission of data.
- Converts parallel data into a serial bit stream.
- Sends the data bit by bit.

2. Receiver

- Handles the reception of serial data.
- Converts the received serial data back into parallel data.

3. UART_top

- Top-level module that integrates the Transmitter and Receiver.
- Instantiates both modules and connects them to establish communication.

