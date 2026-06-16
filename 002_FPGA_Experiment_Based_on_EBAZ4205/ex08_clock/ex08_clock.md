# Experiment 8 on FPGA based on EBAZ4205: Testing of the FPGA on-chip resource MMCM/PLL clock module

> ## Summary
> This article describes how to use the built-in clock module of ZYNQ and output multiple clock signals.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning correctly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

When designing with FPGAs, we sometimes need different clocks to drive various modules. For example, the HDMI section might require both 40MHz and 200MHz clocks simultaneously. If our design includes a camera sensor, we typically need a 24-30MHz clock for that sensor. Or, if the system has SDRAM, we might need a 100MHz or even higher clock for fast data exchange. However, our board usually only has one crystal oscillator. To generate different clocks, we need to use a PLL (Phase-Locked Loop).

PLL stands for Phase Locked Loop, a type of feedback control circuit. PLLs perform system-level clock management and offset control of the clock network, offering functions such as clock multiplication, division, phase shifting, and programmable duty cycle. The clock resources in Xilinx 7 series devices include Clock Management Units (CMTs), each consisting of an MMCM (Multi-Mode Clock Controller) and a PLL. For a simple design, the entire FPGA system can use a single clock or divide the clock using code. However, for slightly more complex systems, multiple clocks and clock phase shifts are often required. Furthermore, clock multiplication cannot be achieved through code-generated output. Therefore, learning how to use Xilinx MMCM/PLL IP cores is an important part of learning FPGA. This chapter will introduce the MMCM/PLL IP core through a simple example.

A PLL (phase-locked loop) provides a system with low jitter, low latency, and clocks of different frequencies and phases, greatly increasing the flexibility of system design and the success rate of FPGA design. It can be said that a PLL is a very important resource in FPGA system design and a key indicator of FPGA chip capabilities.

This experiment will use a PLL to output clocks of different frequencies (100MHz and 25MHz) to drive two identical LED modules (two instantiations of the LED modules in Project 1). The difference in LED display frequencies will be observed. Simultaneously, the two waveforms output by the PLL, with the same frequency (100MHz) but different phases (90 degrees), will be mapped to I/O ports for easy observation with an oscilloscope.

## I. Program Design

1) First, create a project normally (refer to the previous example).

2) Add a PLL IP core. In Vivado software, select "IP Catalog".

![](images/image-95.png)

In the pop-up window, search for "clock" and double-click "Clock Wizard" in the search results. This will launch the clock module setup wizard.

![](images/image-96.png)

4) The system pop-up window is shown in the figure below. Here, we can select the default MMCM. Change the input frequency to 50 on the board (corresponding to the 50M clock chip on the PL side). Keep the other options as default.

![](images/image-97.png)

5) Next, we set the output clock. The PLL in the system can both multiply and down the frequency. The input clock is 50MHz, so we output three clocks for testing: clk1 is 100MHz (frequency increased), clk2 is set to 100MHz but with a 90-degree phase shift (for comparison with clk1), and clk3 is 25MHz (frequency decreased).

![](images/image-103-1024x444.png)

Most of the other options don't need to be modified; just leave them at their default settings. ( **Theoretically, not every frequency can be generated. When the system cannot directly generate the frequency you enter, VIVADO will match the closest output frequency value based on the frequency you input and the several sets of output frequencies** .)

6) Then click OK. In the pop-up window, select generate to generate the clock module.

![](images/image-99.png)

7) Next, instantiate this clock module in our code.

Here's a little trick: in the source directory, under IP -> clk\_wiz\_0 -> Instantitation Template -> clk\_wiz\_0.veo, you can find the reference code for module instantiation, which you can directly refer to (by renaming it) and call it.

![](images/image-100.png)

8) Next, map clk\_100m and clk\_100m\_90deg (phase offset of 90 degrees) to the output of the module respectively, so as to facilitate observation with an oscilloscope. Simultaneously instantiate two identical LED modules and drive them with 100m and 25m clocks respectively.

```
`timescale 1ns / 1ps
module CLOCK_TEST(
    input clk, //50M in
    output clk_out1, //100M out
    output clk_out2, //25M out
    output led1,
    output led2
);

  wire clk_100m;
  wire clk_100m_90deg; //25M out 90deg
  wire clk_25m;
  clk_wiz_0 u_clock(
    .clk_out1(clk_100m),
    .clk_out2(clk_100m_90deg),
    .clk_out3(clk_25m),
    .reset(0),
    .locked(),
    .clk_in1(clk)
 );

  assign clk_out1=clk_100m;
  assign clk_out2=clk_100m_90deg;

 LED_MODULE U1(
     .clk(clk_100m),
     .led(led1)
 );

 LED_MODULE U2(
     .clk(clk_25m),
     .led(led2)
 );
endmodule
```

![](images/image-102.png)

Because the RESET signal in the clock module is active high, the above program simply assigns 0 to the reset signal, i.e., .reset(0) (of course, an external reset signal can also be connected, but it is not connected here for demonstration purposes).

The LED module directly calls the LED module written in Project 1 (normally, if a standard 50m waveform is input, the LED light will change its state once per second).

```
module LED_MODULE(
     input clk,
     output led
 );
 parameter T1MS = 26'd50_000_000 ; // 50MHz crystal clock
 reg [25:0]time_count; // Clock counter
 reg led_r;
 always@(posedge clk)
     if (time_count >= T1MS) begin
         time_count <= 26'd0;
         led_r <= ~led_r;
     end
     else time_count<=time_count+1'b1;
 assign led = led_r;
 endmodule
```

Add constraint file

```
set_property PACKAGE_PIN J18 [get_ports clk_out1]
set_property PACKAGE_PIN G20 [get_ports clk_out2]
set_property PACKAGE_PIN N18 [get_ports clk]
set_property PACKAGE_PIN H18 [get_ports led1]
set_property PACKAGE_PIN K17 [get_ports led2]
set_property IOSTANDARD LVCMOS33 [get_ports clk_out1]
set_property IOSTANDARD LVCMOS33 [get_ports clk_out2]
set_property IOSTANDARD LVCMOS33 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports led1]
set_property IOSTANDARD LVCMOS33 [get_ports led2]
```

Then proceed with compilation, synthesis, and downloading.

## **2\. Observe the flashing of the LED lights.**

After successful testing, we can observe that LED1 blinks once every 1 second (i.e., changes state once every 500ms), and LED1 blinks once every 4 seconds (i.e., changes state once every 2 seconds). Theoretical analysis shows that the driving clock of LED1 is 100MHz (equivalent to 100\_000\_000), so the LED module changes state once every 50\_000\_000, which is exactly half a second, or 500ms. Similarly, the driving clock of LED2 is 25MHz (equivalent to 25\_000\_000), so the LED module changes state once every 50\_000\_000, which is exactly two cycles, or 2 seconds.

## **III. Observe two 100MHz waveforms using an oscilloscope.**

Connect the oscilloscope probes to J18 and G20 as shown in the diagram below:

![](images/image-26.png)

Two 100MHz waveforms can be seen on the oscilloscope, with a certain phase deviation between them.

![](images/image-104.png)

The above are some simple application tests of our PLL module.

**Note: Since the FPGA output impedance is around 50 ohms, while most oscilloscopes have an input impedance of 1MΩ, and because the GPIO is directly connected to the oscilloscope (without any load), impedance mismatch occurs, causing some oscilloscopes to exhibit noticeable ringing when measuring high-speed square wave signals (this is normal and doesn't require much attention). When the measured waveform exhibits significant overshoot, affecting observation, try connecting a resistor in series between the oscilloscope and the signal to eliminate the ringing signal caused by impedance mismatch (50-200 ohms, the higher the better).**  Waveform overshoot is greatly affected by the load size, the measurement method, and the oscilloscope's input impedance.

The ringing signal is similar to the image below (this is normal). This experiment only requires observing the waveform frequency.

![](images/image-106.png)

**Postscript (I also found online that replacing the oscilloscope's grounding clip with a spring probe can solve the ringing problem in the waveform captured by the oscilloscope. I'll buy a spring probe and test it later)** . I'll update this content when the spring probe arrives.

![](images/image-4.png)

The complete project is as follows (for reference only):

## **The project in this chapter:**

-   **Download the complete project for this article:  [CLOCK\_TEST download](./18_CLOCK_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
