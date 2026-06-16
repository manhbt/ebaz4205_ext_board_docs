# Experiment 10 on FPGA based on EBAZ4205: Demonstration of a passive buzzer based on ZYNQ PL resources

> ## Summary
> This article describes how to drive a passive buzzer using PL resources on the EBAZ4205 platform.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

**1.) Circuit section**

![](images/image.png)

The driving section of the passive buzzer is shown in the figure above. When the transistor is turned on, current flows through the buzzer. When the transistor is turned off, the current stops flowing through the buzzer.

The buzzer driver is connected to pin D18 of the EBAZ4205.

**2) Brief introduction to passive buzzers**

Unlike active buzzers, passive buzzers do not emit sound as soon as they are powered on. Passive buzzers do not have an internal oscillation drive unit. They need to be driven by a certain oscillation frequency to make the buzzer emit sound at a specific frequency. The disadvantage is that the driving method is slightly more complicated, but the advantage is that it can produce sounds of different pitches.

The following are the frequencies corresponding to each musical key, as found in the research.   

![](images/211109okhwaq6sgkq4fvsk.jpg.thumb.jpg)

Based on the frequency value of each tone, the pre-reload value of the PWM transmitter module can be calculated. Below are the calculated tone frequencies and the corresponding pre-reload values output by the PWM transmitter module at the corresponding frequencies. (These values correspond to a 50MHz clock speed.)

For example, at a frequency of 50 MHz, the number of oscillations per second is 50,000,000. The period of 261.6 Hz is 261.6 cycles per second. Therefore, one cycle of 261.6 Hz at 50 MHz is equivalent to 50,000,000/261.6 = 191,131 oscillations, which is the pre-reload value shown in the diagram below.

![](images/211110u8dkmpvsp8kd2dk3.jpg.thumb.jpg)

Because the duty cycle of the PWM driving the buzzer is 50%, the high and low levels each occupy half of the time. Therefore, the preload period for the high and low levels is half of the entire period, i.e., the full preload value/2. This can also be replaced by shifting one bit to the right.

3) Code Implementation

```
`timescale 1ns / 1ps
module BEEP_MODULE(
    input clk, // 50m waveform
    output reg beep
);

parameter D0=191130;
parameter RE=170241;
parameter MI=151698;
parameter FA=143183;
parameter SO=127550;
parameter LA=113635;
parameter XI=101234;

//PWM sound generation module, used to generate specific PWM waveforms
reg [16:0]beep_pwm_count;
reg [16:0]beep_pwm;
always@(posedge clk)
    if(beep_pwm_count>=beep_pwm)begin
        beep_pwm_count<=17'd0;
        beep<=~beep;
     end
    else beep_pwm_count<=beep_pwm_count+1'b1;

reg [2:0]voice_mode;
parameter T500_MS = 26'd25_000_000 ;
reg [24:0]time_count;//


// Used for register initialization
initial begin
    voice_mode<=3'd0;
    time_count<=25'd0;
end

//A 0.5-second timer that changes the tone every 0.5 seconds, using voice_mode to adjust the pitch.
 always@(posedge clk)
     if(time_count>=T500_MS)begin
         time_count<=25'd0;
         if(voice_mode>=3'd6)voice_mode<=3'd0;
         else voice_mode<=voice_mode+1'b1;
     end
     else time_count<=time_count+1'b1;

 //Assign the pitch value corresponding to the current voice_mode to the beep_pwm register.
 // Shifting one position to the right sets the preset value to half the actual wavelength.
 always@(posedge clk)
    case(voice_mode)
        3'd0:beep_pwm<=D0>>1;
        3'd1:beep_pwm<=RE>>1;
        3'd2:beep_pwm<=MI>>1;
        3'd3:beep_pwm<=FA>>1;
        3'd4:beep_pwm<=SO>>1;
        3'd5:beep_pwm<=LA>>1;
        3'd6:beep_pwm<=XI>>1;
    endcase

endmodule
```

**The project in this chapter:**

-   **Download the complete project for this article: [04\_PL\_BEEP](./04_PL_BEEP.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
