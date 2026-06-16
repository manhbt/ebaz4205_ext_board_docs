# Experiment 7 on FPGA based on EBAZ4205: PWM demonstration using ZYNQ FPGA resources.

> ## Summary
> PWM, or Pulse Width Modulation, is an important technology in the electronics field (widely used in switching power supplies, motor speed control, LED brightness control, etc.). Microprocessors such as DSPs, microcontrollers, and STM32 all have hardware PWM. This article will introduce how to write a PWM using the Verilog language and demonstrate the effect through a breathing light.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

## **I. Simple Principle Analysis of PWM Adjustment of LED Brightness**

Let's first look at the standard waveform of PWM, as shown in the figure below. The period T and frequency F of the three waveforms (top, middle, and bottom) are the same. The high level of the first waveform accounts for 25% of the entire period T, the second waveform accounts for 50%, and the third waveform accounts for 75%.

![](images/image-94.png)

Because the periods T and frequencies F of the three waveforms are the same—for example, all three PWM waveforms are 1kHz—they will produce 1000 square waves with a period T within one second. If these three waveforms are used to light up three LEDs, each LED will flicker 1000 times (the flicker is imperceptible due to visual persistence). However, because their duty cycles are different (the percentage of the cycle that is high-level is different), the waveform with the highest 25% duty cycle is lit for the shortest time, while the waveform with the highest 75% duty cycle is lit for the longest time. Visually, this results in the LED lit by the third waveform being the brightest, and the LED lit by the first waveform being the dimmest. This is the basic principle of PWM dimming. This same method can also be used to analyze scenarios such as motors.

Similarly, when the duty cycle is 0%, the LED light is completely off, and when the duty cycle is 100%, the LED light is fully on. Using this principle, we can achieve the effect of a breathing light by gradually increasing the duty cycle from 0% to 100% and then gradually decreasing it back to 0%.

## **II. Code Writing**

First, we need to design a periodic counter to count the waveform periods. We define the duty cycle frequency as 1kHz, so one period of the waveform is 1ms. At a 50MHz clock, 1ms is equivalent to 50,000 oscillations (corresponding to binary 1100001101010000, or 16 bits). Therefore, we define a 16-bit register for counting.

```
reg [15:0] period_cnt;
```

The counting code is as follows

```
 reg  [15:0]  time_count;

// A counter from 0 to 50000, i.e., a 1ms counter
always @(posedge clk or negedge rst_n) begin
    if(!rst_n)begin
        time_count<=16'd0;
    end
    else if(time_count == 16'd50_000)
        time_count <= 16'd0;
    else
        time_count <= time_count + 1'b1;
end
```

The line \`if(!rst\_n)begin time\_count <= 16'd0; end\` is responsible for resetting the function; the external \`rst\_n\` signal is connected to the button.

A counter alone cannot output a waveform. Next, we'll write a simple program to output a 50% square wave, requiring only one line of code.

wire led=(time\_count <16’d25\_000)?1:0;

This means that during the process of time\_count counting from 0 to 50\_000, when it is less than 25000, the output is 1, and when it is greater than 25000, the output is 0. Since the whole cycle is 50000, and 25000 is exactly half, half of the high level and half of the low level are generated, which is a standard 50% square wave.

Our goal is to design a breathing light, so we just need to turn 25000 into a register pwm\_perid that goes from small to large and then back to small.

The code is as follows

```
reg  [15:0]  pwm_perid=16'd0;
reg mode=0; //mode=0 increments, mode=1 decrements
always @(posedge clk or negedge rst_n) begin
    if(!rst_n)begin
        pwm_perid<=16'd0;
    end
    else if(time_count== 16'd50_000)begin
        if(mode==1'b0)begin
            if(pwm_perid<16'd50_000) pwm_perid<=pwm_perid+50;
            else mode<=1'b1;
         end
        else if(mode==1'b1)begin
            if(pwm_perid>16'd0) pwm_perid<=pwm_perid-50;
            else mode<=1'b0;
         end
    end
end
```

The increment/decrement procedure changes every 1ms, meaning it changes 1000 times per second. For simplicity, we'll use the \`time\_count\` counter from above as the change period using \`if(time\_count== 16'd50\_000)\`. Of course, you can write your own; it's the same.

The program has a \`reg mode\` function, which records the operating mode. When \`mode\` is 0, \`pwm\_perid\` increments; when \`mode\` is 1, \`pwm\_perid\` decrements.

The mode switching condition is when the duty cycle reaches its maximum, or when the duty cycle is reduced to 0%.

The code is very simple; it can be directly compiled, synthesized, and downloaded into the FPGA for observation.

Add the following constraint file

```
set_property IOSTANDARD LVCMOS33 [get_ports led]
set_property IOSTANDARD LVCMOS33 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports rst_n]
set_property PACKAGE_PIN N18 [get_ports clk]
set_property PACKAGE_PIN H18 [get_ports led]
set_property PACKAGE_PIN T19 [get_ports rst_n]

set_property CLOCK_DEDICATED_ROUTE FALSE [get_nets {clk_IBUF}
```

After downloading, you can see LED1 continuously dimming.

## **The project in this chapter:**

-   **Download the complete project for this article: [PL\_PWM\_TEST](./17_PL_PWM_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
