# Experiment 9 on FPGA based on EBAZ4205: Use of FPGA on-chip resources BLOCK RAM IP core

> ## Summary
> Almost all FPGA chips have internal BLOCK RAM memory units, and ZYNQ is no exception. This article will mainly introduce the use of BRAM IP cores.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

Microprocessors like microcontrollers and STM32 have internal RAM for caching variables, and FPGAs are no exception. In FPGA design, we frequently need to cache data (such as intermediate variables, temporary image files, or matrix operation templates). So how do we implement temporary data storage in FPGA design? There are many methods. We can store this data in external DDR and SDRAM, or we can store it internally within the FPGA chip.

There are two ways to implement data caching within an FPGA chip: one is hardware-based block RAM (which can be understood as an internal RAM chip, essentially a physical storage module), and the other is DRAM (Distributed RAM), which is constructed from the FPGA's logic resources.

DRAM and BRAM each have their advantages and disadvantages. The most obvious difference is that BRAM does not occupy FPGA logic resources, while DRAM requires LUTs and lookup tables. BRAM is more complex to use (requiring clock synchronization and some control signals), while DRAM only needs to call the lookup table (it can store and read asynchronously without a clock, which is equivalent to combinational logic). BRAM can store more data, while DRAM is more affected by the idle FPGA logic resources (DRAM is usually recommended when there is only a small amount of data, such as a few bytes). When there is a lot of data, such as caching a line of image data or storing convolution templates, BRAM (a few kilobytes to hundreds of kilobytes) is used. When storing very large amounts of data, such as an entire image (several megabytes or even tens of megabytes), it is recommended to use external memory chips (SDRAM or DDR). Of course, the method of use is not fixed. As long as the program of the project can run, it is fine to use an external memory stick.

We can use BRAM to generate various forms of RAM, such as ROM FIFO, etc.

## **I. Creating a Vivado Project**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

## **II. Adding a PLL IP core**

1) In Vivado software, select "IP Catalog".

![](images/image-95.png)

2) In the pop-up window, search for BRAM and double-click Block Me in the search results. This will launch the clock module setup wizard.

![](images/image-107.png)

3) The BRAM inside the Xilinx 7 series FPGA can be configured as a  **true dual-port RAM** (capable of reading and writing simultaneously), a **simple dual-port RAM** (one port can only read and the other can only write) , **a single-port RAM** (with only one port), and a ROM, as shown in the figure below.

![](images/image-108.png)

4) Various RAMs are used in a similar way. Here we will choose a **simple dual-port RAM** for demonstration.

![](images/image-109.png)

5) Next, configure port A (here we create an 8-bit wide, 16-bit deep RAM). The depth represents the number of 8-bit wide RAM cells; 16 is used here for demonstration purposes.

![](images/image-121.png)

There are three operating modes: read-first, write-first, and hold mode. Since we are using a simple dual-port RAM, which has two ports, one for writing and one for reading, we should select hold mode for operating mode.

6) Next is the B port configuration. The bit width and depth will match the A port by default, so no modification is needed. Note that the Primitives Output Register option is enabled by default. This means that data read from the B RAM's B port will pass through a register. In high-speed pipeline designs, this can improve timing performance by synchronizing the data and output clocks. However, it will cause a one-beat delay in the B RAM output data, so this requires special attention (mentioned below). After that, select OK to generate the IP module.

![](images/image-122.png)

The other options allow you to import an initialization file to assign initial values to the RAM, but we don't need that here, so we'll leave it blank.

![](images/image-123.png)

7) Then click to confirm and save, and generate the BRAM resource.

To make the BRAM call results more intuitive, we add an ILA module (the ILA module is equivalent to the logic analyzer function inside the FPGA).

**Add the ILA module to the IP menu.**

![](images/image-5.png)

Change the number of probes to 6 (we need to capture 6 signals).

![](images/image-6.png)

In the settings section on the second page of ILA, set the bit width for each probe individually.

![](images/image-7.png)

Then click OK to save and generate the ILA resource.

## **III. Programming**

The following is the program design section of this experiment, which is divided into three stages.

-   The first phase (mode=0) initializes the system registers (including the address of the bram call, read/write enable registers, etc.) (mode 0).
-   The second stage (mode=1) involves incrementing the address of port a from 0 to 15 and storing the corresponding 0-15 values in the bram. After storing 16 numbers, the read/write function of port a is switched to read, meaning no more data is written.
-   The third stage (mode=2) (the address of port b increments from 0 to 15, and the output data of port b is read. When it increments to 15, the value of mode is assigned to 3)
-   In the fourth stage (mode=3), no operation is performed and the value of mode is assigned to 0, so that the four stages loop together. **(Why loop here? Because if you don't add a loop, the FPGA will have already completed all the read and write operations before you even start capturing waveforms with ILA at the moment of power-on, so you won't be able to see the complete process. Therefore, it is necessary to loop through the entire process here for easy observation.)**

The following is the complete program.

```
`timescale 1ns / 1ps
module BRAM_TEST(
    input CLK
);

reg [3:0]addr_a;
reg [3:0]addr_b;
reg wr_en_a;
reg  [1:0]mode=2'd0;
reg [7:0]from_a;
wire  [7:0]dout_b;

always@(posedge CLK)begin
    if(mode==0)begin
        addr_a<=4'd0;
        from_a<=8'd0;
        addr_b<=4'd0;
        wr_en_a<=1'b1;
        mode<=2'd1;
    end
    else if(mode==1)begin
        if(addr_a==4'd15)begin
            mode<=2'd2;
            wr_en_a<=1'b0;
        end
        else begin
            addr_a<=addr_a+1'b1;
            from_a<=from_a+1'b1;
        end
    end
    else if(mode==2)begin
        if(addr_b==4'd15)begin
            mode<=2'd3;
        end
        else addr_b<=addr_b+1'b1;
    end
    else mode<=2'd0;
end


blk_mem_gen_0 u_bram (
  .clka(CLK),
  .ena(1'b1),
  .wea(wr_en_a),
  .addra(addr_a),
  .dina(din_a),
  .clkb(CLK),
  .enb(1'b1),
  .addrb(addr_b),
  .doubtb(doubt_b)
);

ila_0 ila_u (
	.clk(CLK),
	.probe0(mode),
	.probe1(wr_en_a),
	.probe2(addr_a),
	.probe3(from_a),
	.probe4(addr_b),
	.probe5(dead_b)
);

endmodule
```

This program contains only one always block. Depending on the value of the mode register, it executes the functions of the four stages mentioned above. The values of din\_a and addr\_a remain constant. This represents the address number stored at each address, which is a number between 0 and 15.

## **IV. Adding Constraint Files**

```
set_property PACKAGE_PIN N18 [get_ports CLK]
set_property IOSTANDARD LVCMOS33 [get_ports CLK]
```

Then compile and synthesize.

## **V. Observe the waveform and view the test results using online ILA.**

The compiled program will be programmed into the FPGA.

![](images/image-8.png)

Keep the default options and select program.

![](images/image-9.png)

The system will then automatically add an ILA window (which contains all the signals we observed with the probe in our previous program).

![](images/image-10.png)

Click the arrow to start capturing signals.

![](images/image-11.png)

The signal we were going to observe was then captured.

![](images/image-12.png)

If the data is in hexadecimal, you can select all the observed signals and switch the data base.

![](images/image-13.png)

The following image shows the captured waveform. Here are a few notes: the output has a two-clock-clock delay relative to the address (the process of reading the address from the RAM block and outputting the address data requires clock synchronization, hence the first clock, while the output data needs to pass through the RAM port register, hence the second clock). The second clock delay can be canceled by disabling the output register in the RAM settings interface, but this is detrimental to system stability under high-speed access conditions.

![](images/image-14-1024x344-1.png)

The program is relatively simple. When actually calling the BRAM module, besides using ILA for verification, simulation can also be used. Additionally, extra attention needs to be paid to the output delay during the use of the BRAM module (this delay is easily overlooked in actual projects, leading to bugs).

## **The project in this chapter:**

-   **Download the complete project for this article: [PL\_BRAM\_TEST download](./19_PL_BRAM_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
