# Experiment 2 on FPGA based on EBAZ4205: Designing a running light using ZYNQ's PL (FPGA).

> ## Summary
> Project 1 fully illustrates the entire process of a project, from creation to compilation and synthesis, and finally to program execution. This project further develops upon Project 1 by simultaneously lighting up three LEDs in a flowing light pattern.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

## ****I. Schematic Analysis**** (LEDs and buttons are all on the adapter board)

**LED lights:** Two pieces of information can be seen from the circuit diagram below.

![](images/image-25.png)

Schematic diagram of the LED section of the EBAZ4205 expansion board

Two pieces of information can be gleaned from the circuit diagram above.

1) When the cathodes of the three LEDs are connected to GND, the FPGA pin connected to the LEDs will output a high level, turning the LEDs on; conversely, a low level will turn the LEDs off. 2) The LEDs are connected to pins E19, K17, and H18 of the main chip (PL) section.

![](images/image-26.png)

The adapter board has four buttons. We will use the middle button, KEY3, as the reset button.

![](images/image-27.png)

Clock section circuit on the EBAZ4205 board

For the clock, we chose to solder a 50MHz crystal oscillator onto the EBAZ4205 board, and the clock output pin of this crystal oscillator is connected to pin N18 of the FPGA.

## **II. Project Creation**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

There are many ways to drive LEDs.

1) Direct drive method, which is relatively simple as follows:

```
module LED (

    output LED1,
    output LED2
);
assign LED1=1'b0;
assign LED2=1'B1;


endmodule
```

This method is equivalent to directly connecting the LED's output to VCC and GND internally via the assign method. As shown in the code above, LED1 is connected to GND and is in the off state, while LED2 is connected to the internal VCC and is in the lit state.

This code is quite simple, so I won't elaborate.

2) Next, we will introduce a method to use a counter to light up three LEDs to achieve a flowing light effect.

Since we have a 50MHz crystal oscillator soldered on our board, it oscillates 50,000,000 times per second. Converting 50,000,000 to binary, it occupies 26 bits. Therefore, we define a 26-bit register as a counter.

![](images/image-29.png)

```
reg [25:0]time_count; //[25:0] represents 26 bits
```

1- **Second Counter Module** : The next step is to write a complete 1-second counter module.

```
    parameter T1MS = 26'd50_000_000 ; // 50MHz crystal clock
    reg [25:0]time_count;
    always@(posedge CLK or negedge RSTn)
        if(!RSTn)begin // When reset, the counter is initialized to 0
            time_count <= 26'd0;
        end
        else begin // When not under reset condition
            if(time_count>=T1MS-1'b1) // If the counter reaches 50_000_000, it means one second has been counted.
                time_count <= 26'd0;
            else time_count <= time_count + 1'b1; // The counter increments in other cases.
        end
```

Where parameter T1MS = 26'd50\_000\_000 is a defined constant, as mentioned earlier, under a 50MHz crystal oscillator, the crystal oscillates 50\_000\_000 times per second.

The \`always@\` block (\`posedge CLK\` or \`negedge RSTn\`) represents two conditions for entering the module: one is the rising edge of the system clock (\`posedge\`), and the other is the falling edge of the reset signal (\`negedge\`). Specifically, when the system reset signal is pressed, the \`always@\` block is entered and executed on each rising edge of the clock.

Under reset condition, if(!RSTn) the system initializes the counter module to 0.

When the system is not in the initialization state, time\_count increments by 1 on each rising edge of the clock. When time\_count >= T1MS - 1'b1, that is, when the count reaches 1 second, time\_count is reset to zero.

**LED light switching module**

```
    reg [1:0]led_state;
    always@(posedge CLK or negedge RSTn)
        if(!RSTn)begin//When reset, the counter is initialized to 0
             led_state<=2'd0;
        end
        else begin
             if(time_count==T1MS-1'b1)begin
                if(led_state>=2'd2)led_state<=2'd0;
                else led_state<=led_state+1'b1;
            end
        end

      assign LED1= (led_state==2'd0)?1'b1:1'b0;
      assign LED2= (led_state==2'd1)?1'b1:1'b0;
      assign LED3= (led_state==2'd2)?1'b1:1'b0;
```

Here, a 2-bit led\_state register is defined to control the current display state of the light. As can be seen from the program, whenever time\_count == T1MS-1'b1, led\_state repeatedly increments from 0 to 2.

led\_state cycles repeatedly from 0 to 2, with each state corresponding to the display of an LED. For example, when led\_state = 0, LED1 is on; when led\_state = 1, LED2 is on; and when led\_state = 3, LED3 is on.

The complete project code is as follows:

```
`timescale 1ns / 1ps
module LED (
    input CLK, // Clock
    input RSTn, //Reset
    output LED1,
    output LED2,
    output LED3
    );

    parameter T1MS = 26'd50_000_000 ; // 50MHz crystal clock
    reg [25:0]time_count;
    always@(posedge CLK or negedge RSTn)
        if(!RSTn)begin // When reset, the counter is initialized to 0
            time_count <= 26'd0;
        end
        else begin // When not under reset condition
            if(time_count>=T1MS-1'b1) // 1 second has elapsed
                time_count <= 26'd0;
            else time_count <= time_count + 1'b1; // The counter increments in other cases.
        end

    reg [1:0]led_state;
    always@(posedge CLK or negedge RSTn)
        if(!RSTn)begin // When reset, the counter is initialized to 0
             led_state<=2'd0;
        end
        else begin
             if (time_count == T1MS-1'b1) begin // One second
                if(led_state>=2'd2)led_state<=2'd0; //Repeated loop from 0 to 2
                else led_state<=led_state+1'b1;//increment
            end
        end

      assign LED1= (led_state==2'd0)?1'b1:1'b0;
      assign LED2= (led_state==2'd1)?1'b1:1'b0;
      assign LED3= (led_state==2'd2)?1'b1:1'b0;

endmodule
```

## **III. Pin Constraint File Creation**

The preceding parts are largely the same as those in the first experiment; you can refer to Experiment 1. In Experiment 1, the constraint file was automatically generated through a graphical interface. In this experiment, we will create the constraint file using a different method. The specific steps are as follows:

1) Create a new constraint file

![](images/image-7.png)

2) In the pop-up window, click "create file" and enter the filename of the constraint file in the "file name" field. Then click "ok" and "finish".

![](images/image-9.png)

,

3) Open the constraint file as shown in the image below.

![](images/image-37-1024x449.png)

4) Fill in the constraint information (pin definition, pin voltage, etc.) in the constraint file.

```
set_property IOSTANDARD LVCMOS33 [get_ports LED1]
set_property IOSTANDARD LVCMOS33 [get_ports LED2]
set_property IOSTANDARD LVCMOS33 [get_ports LED3]
set_property IOSTANDARD LVCMOS33 [get_ports CLK]
set_property IOSTANDARD LVCMOS33 [get_ports RSTn]
set_property PACKAGE_PIN H18 [get_ports LED1]
set_property PACKAGE_PIN K17 [get_ports LED2]
set_property PACKAGE_PIN E19 [get_ports LED3]
set_property PACKAGE_PIN N18 [get_ports CLK]
set_property PACKAGE_PIN U20 [get_ports RSTn]
```

The constraint documents for this project can also be set and automatically generated through the graphical interface of Project 1.

## **IV. Project Compilation, Synthesis, Download, and Debugging**

1) Compile and synthesize the program.

![](images/image-10.png)

![](images/image-11.png)

2) Download the program to the board using the JTAG port (see Experiment 1 for steps). You will see the three LEDs on the adapter board flashing sequentially at one-second intervals. Pressing the KEY3 button (the reset button defined in the program) in the middle of the adapter board will return the LEDs to their initial state. (Note: If the bit file does not appear during download, you can add it manually.)

![](images/image-57.png)

## **The project in this chapter:**

-   **Download the complete project for this article:  [02\_PL\_LED\_WATER](./02_PL_LED_WATER.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
