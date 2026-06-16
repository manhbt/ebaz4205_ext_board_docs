# Experiment 11 on FPGA based on EBAZ4205: FPGA UART serial communication experiment based on the PL end.

> ## Summary
> This article will briefly introduce the UART protocol and implement a UART functional module using Verilog code.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning correctly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

## **I. About UAR**

### **What is UART?**

UART is a serial communication protocol used to transmit data between devices. It is commonly used to connect computers to external devices (such as sensors, displays, modules, etc.).

Unlike other protocols (such as SPI or I2C), UART does not require a synchronous clock signal, hence it is called an asynchronous protocol. This means that the transmitting and receiving devices do not need to share a synchronous clock. Each device has its own clock and synchronizes data transmission via a start bit.

### **The UART protocol consists of:**

-   **Start Bit** : This bit indicates the start of data transmission. It is a logic low level (0) (it is high when the bus is idle, so a signal different from the idle state is sent first when communication begins; the start bit is also used for clock synchronization).
-   **Data bits** : Contain the data to be transmitted, typically 8 bits. The least significant bit is sent first, and the most significant bit is sent last.
-   **Parity Bit** (optional): Used for data verification, there are two types: parity and even. Sometimes it is used to detect errors in transmission.
-   **Stop bit** : A bit that marks the end of data transmission, usually a logic high level (1).
-   **Idle period** : The UART protocol specifies that when the bus is in an idle state, the signal line state is (1).

In other words, if we observe the UART waveform, we can see that when there is no communication, the UART signal line remains at a high level (i.e., idle state). When a falling edge event occurs, we consider that a data transmission will take place.

![](images/image-9-1024x556.png)

For two devices to communicate using UART, the TX and RX signal lines need to be crossed. In addition to the TX and RX signals, the two devices also need to share a common ground (GND).

![](images/image-10-1024x282.png)

-   **UART voltage levels actually come in two specifications; the voltages are different, and the logic is opposite, so they cannot be directly connected.**
    -   **RS232**  (±12V, where +12V represents logic 1 and -12V represents logic 0) is mostly used for communication in older computer serial ports and industrial equipment.
    -   **TTL232** (3.3V/5V represents logic 1, 0V represents logic 0) is commonly used in embedded systems such as microcontrollers and development boards.
    -   RS232 and TTL232 can be converted using dedicated chips, such as the MAX232 chip.

## **II. Creating a Vivado Project**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

## **Experiment content:**

-   **In this experiment, we will design a simple UART module with the following specific functions:**
    -   After power-on, the serial port automatically sends the following string:**`hellofpga.com`**
    -   After transmission is complete, it enters **loopback mode** : the data received via serial port is directly returned to the original source (Loopback).
    -   The serial port module has a system clock of 50MHz, a baud rate of 115200, 8-bit data, no parity, and 1 stop bit (8N1).
-   **The project will be designed in three modules:**
    -   **Top-level module `uart_top.v`** (sends a string during initialization  `"hellofpga.com"`, and enters loopback mode after sending is complete)
    -   **The serial port transmission module `uart_tx.v`** (serially transmits the input 8-bit data in UART format (1 start bit + 8 data bits + 1 stop bit)).
    -   **Serial port receiving module `uart_rx.v`** (samples the input RX signal, identifies the start bit, and extracts 8 bits of data)

**a) Create a top-level module ( `uart_top.v`)**

```
`timescale 1ns / 1ps
module uart_top(
    input wire clk,
    input wire rst_n,
    input wire rx,
    output wire tx
);

    localparam INIT = 2'd0;
    localparam SENDING = 2'd1;
    localparam LOOP = 2'd2;

    reg [1:0] state = INIT;
    reg start_tx = 0;
    reg [7:0] tx_data;
    wire tx_busy;
    wire [7:0] rx_data;
    wire rx_done;

    reg [3:0] send_index = 0;
    reg [7:0] send_buf [12:0];

    reg [7:0] tx_buf;
    reg tx_req;

    initial begin
        send_buf[0] = "h";
        send_buf[1] = "e";
        send_buf[2] = "l";
        send_buf[3] = "l";
        send_buf[4] = "o";
        send_buf[5] = "f";
        send_buf[6] = "p";
        send_buf[7] = "g";
        send_buf[8] = "a";
        send_buf[9] = ".";
        send_buf[10] = "c";
        send_buf[11] = "o";
        send_buf[12] = "m";
    end

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            state <= INIT;
            send_index <= 0;
            start_tx <= 0;
            tx_req <= 0;
        end else begin
            case (state)
                INIT: begin
                    state <= SENDING;
                    send_index <= 0;
                end

                SENDING: begin
                    if (!tx_busy && !start_tx && send_index < 13) begin
                        tx_data <= send_buf[send_index];
                        start_tx <= 1;
                        send_index <= send_index + 1;
                    end else if (start_tx && tx_busy) begin
                        start_tx <= 0;
                    end else if (send_index >= 13 && !tx_busy) begin
                        state <= LOOP;
                    end
                end

                LOOP: begin
                    if (rx_done && !tx_req) begin
                        tx_buf <= rx_data;
                        tx_req <= 1;
                    end

                    if (tx_req && !tx_busy && !start_tx) begin
                        tx_data <= tx_buf;
                        start_tx <= 1;
                        tx_req <= 0;
                    end else if (start_tx && tx_busy) begin
                        start_tx <= 0;
                    end
                end
            endcase
        end
    end

    uart_tx #(
        .CLK_FREQ(50000000),
        .BAUD_RATE(115200)
    ) u_tx (
        .clk(clk),
        .rst_n(rst_n),
        .tx_data(tx_data),
        .tx_start(start_tx),
        .tx(tx),
        .tx_busy(tx_busy)
    );

    uart_rx #(
        .CLK_FREQ(50000000),
        .BAUD_RATE(115200)
    ) u_rx (
        .clk(clk),
        .rst_n(rst_n),
        .rx(rx),
        .rx_data(rx_data),
        .rx_done(rx_done)
    );

endmodule
```

When the system starts up, the top-level UART module first sends a string "hellofpga.com" via the serial port. After sending, it enters loopback mode. Loopback mode means that any data received is immediately sent back from TX, realizing the UART data feedback function and facilitating testing of the serial port's functionality.

The entire module is divided into three states: initialization (INIT), sending a fixed string (SENDING), and loopback (LOOP). To avoid transmission conflicts, a send request flag is added to the loopback section  `tx_req`to ensure no packet loss after receiving data. The baud rate and clock frequency for both sending and receiving can be configured via parameters for flexible modification. ( `tx_req` This is a  **"send ready flag** ," indicating that data has been received but not yet sent; transmission will only begin when the sending module is idle, preventing data conflicts or omissions.)

**b) Create a serial port sending module (`uart_tx.v`** )

Function: Serially transmits the input 8-bit data in UART format (1 start bit + 8 data bits + 1 stop bit). ( `tx_start` Pull-high signal starts transmission; high during transmission `tx_busy` indicates current transmission.)

```
`timescale 1ns / 1ps
module uart_tx #(
    parameter CLK_FREQ = 50000000,
    parameter BAUD_RATE = 115200
)(
    input wire clk,
    input wire rst_n,
    input wire [7:0] tx_data,
    input wire tx_start,
    output reg tx,
    output reg tx_busy
);

    localparam BAUD_TICK = CLK_FREQ / BAUD_RATE;

    reg [15:0] baud_cnt = 0;
    reg [3:0] bit_idx = 0;
    reg [9:0] tx_shift = 10'b1111111111;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            tx <= 1;
            tx_busy <= 0;
            baud_cnt <= 0;
            bit_idx <= 0;
            tx_shift <= 10'b1111111111;
        end
        else begin
            if (tx_start && !tx_busy) begin
                tx_shift <= {1'b1, tx_data, 1'b0};
                tx_busy <= 1;
                baud_cnt <= 0;
                bit_idx <= 0;
            end
            else if (tx_busy) begin
                if (baud_cnt == BAUD_TICK - 1) begin
                    baud_cnt <= 0;
                    tx <= tx_shift[bit_idx];
                    bit_idx <= bit_idx + 1;

                    if (bit_idx == 9) begin
                        tx_busy <= 0;
                        tx <= 1;
                    end
                end
                else begin
                    baud_cnt <= baud_cnt + 1;
                end
            end
        end
    end
endmodule
```

When  `tx_start` the signal is high and the transmitter is currently idle, the module packages the data into a 10-bit transmission frame (start bit + data + stop bit) and begins   outputting it bit by bit at a fixed baud rate (determined by the parameter)  `CLK_FREQ` .  During transmission,  it remains high (indicating that the transmitter is busy) until all bits have been transmitted.`BAUD_RATE``tx``tx_busy`

 The module internally calculates the transmission cycle for each bit  by using parameters  `CLK_FREQ` and  controlling the baud rate . **These two parameters can be modified when instantiating the module to adapt to different system clocks and serial port baud rates.**`BAUD_RATE``BAUD_TICK = CLK_FREQ / BAUD_RATE`

**c) Create a serial port receiving module ( `uart_rx.v`**  )

Function: Sample the input rx signal, identify the start bit, extract 8 bits of data, output the extracted 8 bits of data `rx_data`, and pull `rx_done`the signal high (for one cycle) to indicate that reception is complete.

```
module uart_rx #(
    parameter CLK_FREQ = 50000000,
    parameter BAUD_RATE = 115200
)(
    input wire clk,
    input wire rst_n,
    input wire rx,
    output reg [7:0] rx_data,
    output reg rx_done
);

    localparam BAUD_TICK = CLK_FREQ / BAUD_RATE;
    localparam HALF_BAUD = BAUD_TICK / 2;

    reg [15:0] baud_cnt = 0;
    reg [3:0] bit_cnt = 0;
    reg [7:0] rx_shift = 0;
    reg [1:0] rx_sync = 2'b11;
    reg rx_busy = 0;
    reg start_edge = 0;

    always @(posedge clk) begin
        rx_sync <= {rx_sync[0], rx};
    end

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            start_edge <= 0;
        else
            start_edge <= (!rx_busy && rx_sync == 2'b10);
    end

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            rx_busy <= 0;
            rx_done <= 0;
            baud_cnt <= 0;
            bit_cnt <= 0;
            rx_shift <= 0;
            rx_data <= 0;
        end
        else begin
            rx_done <= 0;

            if (start_edge) begin
                rx_busy <= 1;
                baud_cnt <= 0;
                bit_cnt <= 0;
            end

            if (rx_busy) begin
                baud_cnt <= baud_cnt + 1;

                if ((bit_cnt == 0 && baud_cnt == HALF_BAUD) || (bit_cnt > 0 && baud_cnt == BAUD_TICK)) begin
                    baud_cnt <= 0;
                    bit_cnt <= bit_cnt + 1;

                    if (bit_cnt >= 1 && bit_cnt <= 8) begin
                        rx_shift[bit_cnt - 1] <= rx_sync[1];
                    end

                    if (bit_cnt == 9) begin
                        rx_data <= rx_shift;
                        rx_done <= 1;
                        rx_busy <= 0;
                    end
                end
            end
        end
    end

endmodule
```

Since  `rx` the signal is asynchronous to the system, the input signal  `rx` is synchronized first. Registers are used for  `rx_sync` synchronization to eliminate potential problems caused by clock domain crossover.  `start_edge` The start position of received data is determined by detecting the first edge (falling edge) of the UART data.

Once data reception begins, the module  `baud_cnt` receives data bit by bit according to the time intervals set by the baud rate (using a counter). Each received bit is stored in a register  `rx_shift` until 8 bits (a complete byte) are received. Once a byte has been received, it is output  `rx_data`, and  `rx_done` a signal is sent to the outside to indicate that data is ready.

In addition, data sampling is performed at the center point of the data (sampling is performed when  `baud_cnt` the count `HALF_BAUD`reaches the center point of the data bit), ensuring that the data is sampled at the most stable moment, thus guaranteeing the reliability and accuracy of data reception.

**d) Finally, add a constraint file to define the pins (PIN.XDC).**

```
set_property PACKAGE_PIN M19 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports rx]
set_property IOSTANDARD LVCMOS33 [get_ports tx]
set_property IOSTANDARD LVCMOS33 [get_ports rst_n]
set_property PACKAGE_PIN M17 [get_ports rx]
set_property PACKAGE_PIN L17 [get_ports tx]
set_property PACKAGE_PIN K21 [get_ports rst_n]
```

## **III. Compile and synthesize the code, and then run it.**

1) Connect the motherboard's UART port (Type C port) to the computer using a data cable. (If it's an SL motherboard, an external JTAG downloader is also required; if it's an SP/SP2 motherboard, the downloader and UART share a Type C port.) 2) On the computer, open a serial port assistant beforehand, set the baud rate to 115200, and enable the serial port function. 3) Program the FPGA chip on Vivado.

After successful completion, you can see the characters of hellofpga.com on the serial port assistant. Then, the motherboard system enters loopback mode. In loopback mode, if we send any content to the motherboard through the serial port assistant, the motherboard will send back the parsed data and display it on the receiving page of the serial port assistant, as shown in the figure below, which proves that our serial port module is working successfully.

![](images/image-11.png)

## **The project in this chapter:**

-   **Download the complete project for this article:  [11\_PL\_UART\_TEST](./11_PL_UART_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
