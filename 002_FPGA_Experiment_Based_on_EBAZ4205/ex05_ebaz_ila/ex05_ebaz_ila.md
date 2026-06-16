# Experiment 5 on FPGA based on EBAZ4205: Demonstration of FPGA hardware debugging ILA function

> ## Summary
> When working on projects using FPGAs, most of the time is spent on debugging. In addition to running the actual board and checking the results and using VIVADO's simulation function, you can also use Xilinx's built-in ILA function for debugging. This article will briefly demonstrate Xilinx's ILA function.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

The working principle of ILA is equivalent to placing a small logic analyzer inside the chip and using the probes of this logic analyzer to capture different signals inside the chip, and then uploading and displaying the waveforms of these signals. Based on these waveforms, we can determine whether the various modules are working as expected, or where the signals do not match the design, thereby achieving the purpose of debugging.

During operation, ILA automatically stores the user's signal in BRAM and then reads it to the PC via JTAG for waveform display.

ILA works similarly to simulation, but the waveforms captured by ILA are the actual results of the code being compiled, synthesized, downloaded to the FPGA, and run, while simulation outputs results under ideal conditions. The two can differ when the program is complex or when timing constraints are not well controlled. Therefore, when the program does not perform as expected and you are at a loss for direction, you can use ILA to capture the waveforms of key signals. Because ILA captures waveforms during actual execution, the results are more convincing.

## **I. Creating a Vivado Project**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

## ****II. Adding the ILA module****

1) This article uses a simple counter project to demonstrate the use of the ILA functional module.

Code: Here we implement a simple function in the code. Every 100 counts (0-99) of the FPGA chip's internal counter \`time\_count\`, the \`result\` register toggles once (from 1 to 0, or from 0 to 1). The ILA module detects these two signals within the chip.  **The program for the counter variable (\`time\_count\`) and the result register (\`result\`) is very similar to Project 1, but for demonstration purposes, the counter time has been shortened.**

```
`timescale 1ns / 1ps
module ILA_TEST(
     input clk
 );
 parameter T1MS = 7'd99; //50MHz crystal clock
 reg [7:0]time_count; // Clock counter
 reg result;
 always@(posedge clk)
     if(time_count>=T1MS)begin
         time_count<=26'd0;
         result<=~result;
     end
     else time_count<=time_count+1'b1;
endmodule
```

2) Call the ILA module

In Vivado software, open the IP Catalog and search for ILA, as shown in the image below.

![](images/image-76.png)

3) Modify the parameters in the pop-up ILA configuration interface (because we need to collect 2 signals, i.e., 2 probes, so change the number of probes to 2. Since our count is from 0 to 99, a depth of 1024 is enough to sample for several cycles, so the sampling depth remains unchanged here).

![](images/image-77.png)

4) Modify the probe's bit width. Since our time\_count is 7 bits and the result variable is 1 bit, change it to 7 and 1 respectively. Then click OK, and in the pop-up window, select generate to generate the ILA module (this will take a little time).

![](images/image-78-1024x440.png)

5) Remember the module names and signal components shown in the diagram below.

![](images/image-79.png)

6) Add the instantiation code for the ILA module to the code we wrote earlier (instantiation is the process of creating an entity).

```
ila_0 u_0(
.clk(CLK),
.probe0(time_count),
.probe1(result)
) ;
```

The complete code is as follows:

```
`timescale 1ns / 1ps
module ILA_TEST(
     input CLK
 );
 parameter T1MS = 7'd99; //50MHz crystal clock
 reg [7:0]time_count; // Clock counter
 reg result;
 always@(posedge CLK)
     if(time_count>=T1MS)begin
         time_count<=26'd0;
         result<=~result;
     end
     else time_count<=time_count+1'b1;


ila_0 u_0(
    .clk(CLK),
    .probe0(time_count),
    .probe1(result)
) ;

endmodule
```

Add constraint files:

```
set_property IOSTANDARD LVCMOS33 [get_ports CLK]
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

![](images/image-85.png)

1) After completing the previous download operation, if the system runs without problems, an ILA debug window will automatically pop up. As shown in the image below, click the arrow (Run trigger for this ILA core) to start sampling.

![](images/image-86-1024x492.png)

2) After that, we will read the probe logic waveform data for 1024 (depth) clock cycles.

![](images/image-87-1024x330.png)

3) We can zoom in and out to see waveform details using Ctrl + mouse wheel.

4) The system defaults to displaying data in hexadecimal. You can view the decimal value by right-clicking the waveform and selecting Radix -> Unsigned Decimal (or you can select signed).

![](images/image-88.png)

5) We can see from the waveform that the system changes the state of result every time it counts to 99.

![](images/image-89.png)

Furthermore, the result exhibits a periodic change.

![](images/image-90.png)

6) Alternatively, you can select Waveform Style -> Analog to display the analog waveform (such as a sine wave or triangle wave) corresponding to the numerical value.

![](images/image-91.png)

Because the count ranges from 0 to 99 and then back to 0, the shape of the wave looks somewhat like a triangular wave, as shown in the image below.

![](images/image-92.png)

**The above is a simple introduction and usage of ILA functions. Of course, ILA's functions extend far beyond what I've described, including triggering functions such as only triggering waveform sampling when the target value reaches certain specific values. These functions require further exploration and will not be elaborated upon here.**

## **The project in this chapter:**

-   **Download the complete project for this article: [](images/02_PL_LED_WATER.zip)[PL\_ILA\_TEST](./16_PL_ILA_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
