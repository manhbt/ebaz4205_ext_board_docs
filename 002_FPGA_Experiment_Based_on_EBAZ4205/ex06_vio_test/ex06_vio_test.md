# Experiment 6 on FPGA based on EBAZ4205: Testing the VIO online debugging function based on PL

> ## Summary
> VIO, or Virtual Input/Output Unit, can monitor and drive the logic signals inside the FPGA in real time. This article will demonstrate the specific debugging process.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

Often, we need to input specific values when debugging programs to find the optimal parameters. Previously, we could only transmit data to the system via serial port or buttons, but this placed certain hardware requirements (a corresponding hardware interface was necessary), and also required writing additional FPGA code for the serial port. Xilinx offers an alternative approach: the VIO virtual input/output core. With VIO, we can accomplish the above requirements simply by using a JTAG data line on VIVADO.

Unlike ILA, VIO provides real-time data (displaying current values), while ILA can only capture waveforms over a short period. VIO also supports parameter input.

## **I. Creating a Vivado Project**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

## ****II. Adding the VIO module****

1) This article uses a simple counter project to demonstrate the use of the VIO function module.

```
`timescale 1ns / 1ps
module VIO_TEST(
     input CLK,
     output LED0,
     output LED1
 );


 wire [1:0]LED_STATE; // Clock counter

 assign LED0 = LED_STATE[0];
 assign LED1=LED_STATE[1];

endmodule
```

The program is very simple; the states of LED0 and LED1 correspond to LED\_STATE\[0\] and LED\_STATE\[1\], respectively.

2) Next, we will use VIO to input the value of LED\_STATE. This is equivalent to using VIO to control the LED light to turn on and off.

Calling the VIO module

In Vivado software, open the IP Catalog and search for VIO, as shown in the image below.

![](images/image-30.png)

Here, two probes are selected as the input to display the status of two LEDs.

The output option selects one probe to input the LED\_STATE value into the system.

![](images/image-31.png)

Both inputs are set to 1 digit.

![](images/image-32.png)

The output data is selected to be 2 bits wide, and the default value is set to 0.

![](images/image-33.png)

Then select OK to generate VIO resources.

3) Add the instantiation code for the VIO module to the code we wrote earlier (instantiation is the process of creating an entity).

```
vio_0 u_vio (
  .clk(CLK), // input wire clk
  .probe_in0(LED0), // input wire [0 : 0] probe_in0
  .probe_in1(LED1), // input wire [0 : 0] probe_in1

  .probe_out0(LED_STATE) // output wire [2 : 0] probe_out0
);
```

The complete code is as follows:

```
`timescale 1ns / 1ps
module VIO_TEST(
     input CLK,
     output LED0,
     output LED1
 );


 wire [1:0]LED_STATE; // Clock counter

 assign LED0 = LED_STATE[0];
 assign LED1=LED_STATE[1];


 vio_0 u_vio (
  .clk(CLK), // input wire clk
  .probe_in0(LED0), // input wire [0 : 0] probe_in0
  .probe_in1(LED1), // input wire [0 : 0] probe_in1
  .probe_out0(LED_STATE) // output wire [2 : 0] probe_out0
);

endmodule
```

Add constraint file

```
set_property IOSTANDARD LVCMOS33 [get_ports LED0]
set_property IOSTANDARD LVCMOS33 [get_ports LED1]
set_property IOSTANDARD LVCMOS33 [get_ports CLK]
set_property PACKAGE_PIN H18 [get_ports LED0]
set_property PACKAGE_PIN K17 [get_ports LED1]
set_property PACKAGE_PIN N18 [get_ports CLK]
```

Then select "run" and "generate bitstream" to perform synthesis and routing, and generate binary files.

![](images/image-81.png)

![](images/image-80.png)

## **III. Download Code**

1) Connect the JTAG port to the motherboard and power on the motherboard. Select "open target" to connect to the target board.

![](images/image-82.png)

2) The following image will appear after the connection is successfully established.

![](images/image-83.png)

3) Right-click to select the chip model and click "program device" to download the FPGA code (these operations are the same as for a normal FPGA project).

![](images/image-84.png)

4) Select Program to download

![](images/image-47.png)

1) After the previous download operation is completed, if the system runs without problems, a VIO debug window will automatically pop up, as shown in the figure below.

![](images/image-35.png)

2) The default debug window is empty with no parameters to adjust. Here, click the plus sign, then select all the signals that appear, and click OK.

![](images/image-36.png)

At this point, we have the debugging window for the signal we need.

![](images/image-37.png)

3) Because we need to adjust LED\_STATE bit by bit, we will convert the hexadecimal representation of LED\_STATE to binary here.

![](images/image-38.png)

4) With the preparations complete, let's proceed with the actual testing. First, without any action, both LEDs should be off by default. Next, select the VALUE of the LED\_STATE signal and change the signal value to 10.

![](images/image-39.png)

5) After making the changes and clicking OK, we will find that one of the LED lights is lit up.

![](images/image-48.png)

Now, observing our VIO window, we can see that one of the two input windows has become 1, and there is an upward arrow on the right (indicating that the signal has changed from low to high).

![](images/image-40.png)

6) Similarly, we changed LED\_STATE from 10 to 01 (you can see that the signal in the input window below has also changed to 1 and 0, one with an upward arrow and the other with a downward arrow).

![](images/image-42.png)

The same LED light is reversed from before.

![](images/image-49.png)

7) VIO has other uses as well. We can also convert the signals we observed earlier into LED indicator lights.

![](images/image-44.png)

Set the low level to gray and the high level to red.

![](images/image-45.png)

The other input signal was processed in the same way, and the following debugging results were obtained (red and gray, corresponding to the on and off of the LEDs on the board, making the debugging more intuitive).

![](images/image-46.png)

Of course, there are many other ways to play (including setting the output to a button format). This is just a simple demonstration; please try them out yourself.

Through the above experiments, we can see that VIO can write and read specified signals in the actual running program in real time, which greatly shortens our debugging time when doing engineering.

## **The project in this chapter:**

-   **Download the complete project for this article: [23\_VIO\_TEST download](./23_VIO_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
