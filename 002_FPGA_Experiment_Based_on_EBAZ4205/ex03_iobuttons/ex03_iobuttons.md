# Experiment 3 based on EBAZ4205 FPGA: Demonstration of button functions (IO input function) in the PL section of Zynq7010
> ## Summary
> This chapter demonstrates the I/O input function of the PL section by introducing how to read key presses.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
-   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

## ****I. Hardware Introduction****

First, let's look at the schematic. The schematic shows five buttons connected to the board, and by default, they are pulled up to 3.3V via pull-up resistors. This means that when a button is not pressed, the signal pin for the KEY button is at 3.3V; when a button is pressed, this signal pin is pulled low to GND, which is 0V. Similarly, we can see that two buttons are connected to pins T19, P19, U20, U19, and V20 of the FPGA chip, respectively.

![](images/image-111.png)

To enable button functionality, indicator lights are introduced here. The adapter board has three indicator lights as shown in the diagram below. Pulling the LED driver pin high illuminates the indicator light, and pulling it low turns it off. The indicator lights are connected to pins H18, K17, and E19 of the main chip, respectively.

![](images/image-113.png)

## **II. Project Creation**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

## **III. Code Writing**

Normal button presses cause voltage fluctuations at the moment of pressing. Although it's just a single press, the voltage may actually change countless times. Therefore, normal button codes need debouncing. Debouncing is a bit complicated and will be discussed at the end of this article.

## **1) Program demonstration without debouncing**

**To make it easier to understand the concepts of input and output, here's a simple program that uses a button without debouncing to control an LED** (generally, debouncing is not needed for communication between chips; only buttons require it).

Firstly, in the original LED driver program, we used "output," which means output. Therefore, we need to set our buttons to "input" to represent input.

The complete code is relatively simple and will not be described in detail here. See below for details (functionally, pressing any one of the three buttons (up, middle, or bottom) will light up the corresponding light among the three buttons).

**The program runs using sequential logic** synchronized by a clock signal . Changes in the LED and key occur only on the rising edge of clk, and are thus affected by the clock.

```
`timescale 1ns / 1ps
module KEY_TEST(
    input clk,
    output LED1,
    output LED2,
    output LED3,
    input KEY1,
    input KEY2,
    input KEY3
);

reg LED1_r=0;
reg LED2_r=0;
reg LED3_r=0;

always@(posedge clk)begin
    if (KEY1 == 0)LED1_r <= 1'b1;
    else LED1_r<=1'B0;

    if (KEY2 == 0)LED2_r <= 1'b1;
    else LED2_r<=1'B0;

    if (KEY3 == 0)LED3_r <= 1'b1;
    else LED3_r<=1'B0;
end

assign LED1 = LED1_r;
assign LED2=LED2_r;
assign LED3=LED3_r;

endmodule
```

The constraint file is as follows

```
set_property PACKAGE_PIN H18 [get_ports LED1]
set_property PACKAGE_PIN K17 [get_ports LED2]
set_property PACKAGE_PIN E19 [get_ports LED3]
set_property PACKAGE_PIN T19 [get_ports KEY1]
set_property PACKAGE_PIN U20 [get_ports KEY2]
set_property PACKAGE_PIN U19 [get_ports KEY3]
set_property PACKAGE_PIN N18 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports LED1]
set_property IOSTANDARD LVCMOS33 [get_ports LED2]
set_property IOSTANDARD LVCMOS33 [get_ports LED3]
set_property IOSTANDARD LVCMOS33 [get_ports KEY1]
set_property IOSTANDARD LVCMOS33 [get_ports KEY2]
set_property IOSTANDARD LVCMOS33 [get_ports KEY3]
set_property IOSTANDARD LVCMOS33 [get_ports clk]
```

**After saving, compile and synthesize the code, then download it to the board and run it. You'll see that pressing any one of the three buttons on the adapter board will light up the corresponding LED.**

That concludes the basic introduction to the input function.

Button control can also be a combinational logic **(not recommended)**  . The LED state is only related to the button and has nothing to do with the clock. This method is equivalent to running a wire and a NOT gate in series between the LED and the button inside the FPGA.

LED1=(KEY1==0)?1'b1:1'b0;

**This method also eliminates the need to create a corresponding REG register (LED\_r) for the LED. The drawback is that the signals are not synchronized, making it unsuitable for large systems.**

## **2) Program demonstration with debouncing**

**The methods described above do not include button debouncing and are suitable for data transfer between different chips and simple button applications. To improve button stability in the system, additional button debouncing functionality needs to be added.**

The reason for button debouncing: Usually, when a button switch is closed, due to mechanical characteristics, the button will not be immediately turned on, nor will it be turned off immediately. Instead, there will be multiple bounces at the moment of closing and opening. The bounce will interfere with the button signal itself.

Normal key bounce occurs within 20ms, while a single key press, even a short one, takes over 50ms. Therefore, we can use 20ms as the debouncing time limit.

**The idea behind button debouncing** :

a. The initial state counter is 0, jump to state b.

b. Upon detecting a button press (i.e., a level of 0), the counter starts counting and jumps to state c.

c. The counter continuously checks the voltage value before it reaches 20ms. If a non-zero voltage value is detected, it is considered a jitter signal, and the system returns to the initial state a. If the voltage value is zero within 20ms, the button is considered valid, and the system jumps to state d.

d. The button valid signal is set. When a non-zero button level is detected, the button valid signal is cleared to 0.

(The above is the debouncing process for determining if a button is pressed. If the button release does not participate in the decision-making process, then button release debouncing is not required; otherwise, button release also requires debouncing.)

Next, I'll start writing the debouncing program:

```
`timescale 1ns / 1ps
module KEY_TEST(
    input clk,
    output LED,
    input KEY
);

reg [1:0]debounce_mode=2'd0;
reg [19:0]debounce_count=20'd0;

reg [1:0]KEY_r=0;
always@(posedge clk)begin
    KEY_r[1] <= KEY_r[0];
    KEY_r[0]<= KEY;
end
wire KEY_NEGEDGE=(KEY_r[1]&~KEY_r[0])?1'b1:1'b0;


reg KEY_value=0;
always@(posedge clk)begin
    if (debounce_mode == 0) begin
        debounce_count <= 20'd0;
        debounce_mode<=2'd1;
        KEY_value<=0;
    end
    else if(debounce_mode==1)begin
        if (KEY_NEGEDGE == 1) begin
            debounce_count <= 20'd0;
            debounce_mode<=2'd2;
        end
    end
    else if(debounce_mode==2)begin
        if(debounce_count>=20'd1_000_000)debounce_mode<=2'd3;
        else begin
            if(KEY==1)debounce_mode<=2'd0;
            debounce_count<=debounce_count+1'b1;
        end
    end
    else begin
        if(KEY==1)debounce_mode<=2'd0;
        KEY_value<=1'b1;
    end
end
```

**Simple code explanation**

The code uses two registers to shift the key's button state, and then finds the falling edge of the button by comparing the button changes before and after (the previous moment is high level, the next moment is low level, which represents a falling edge, i.e. (KEY\_r\[1\]&~KEY\_r\[0\])). When the system is at the falling edge, KEY\_NEGEDGE outputs a high level.

```
reg [1:0]KEY_r=0;
always@(posedge clk)begin
    KEY_r[1] <= KEY_r[0];
    KEY_r[0]<= KEY;
end
wire KEY_NEGEDGE=(KEY_r[1]&~KEY_r[0])?1'b1:1'b0;
```

\`debounce\_mode\` represents the current state of the state machine. The values 0, 1, 2, and 3 represent the four steps (a, b, c, and d) of the previously described key debouncing approach. These can be viewed in relation to each step. 0 represents initialization. In mode 1, a falling edge is detected. If a falling edge is detected, mode 2 is entered. In mode 2, a counter is started, and the key state is checked for a change to 1. If it is, it's considered a debouncing interference, and the system returns to mode 0 to wait for the next falling edge. If the counter doesn't change the key clock for more than 20ms, the key is considered valid, and mode 3 is entered. In mode 3, the key's output value \`KEY\_value\` is changed.

debounce\_count is a 20-bit counter that starts counting from the falling edge of the button press and stops after 20ms (20ms corresponds to the 1,000,000th pulse of a 50MHz clock).

KEY\_value represents the final debouncing key value. KEY\_value=1 means the key is active and remains active. Here, the key press result is mapped directly to the LED indicator by assigning LED=KEY\_value;, allowing for better visualization of the key press result.

Add constraint files:

```
set_property PACKAGE_PIN H18 [get_ports LED]
set_property PACKAGE_PIN T19 [get_ports KEY]
set_property PACKAGE_PIN N18 [get_ports clk]
set_property IOSTANDARD LVCMOS33 [get_ports LED]
set_property IOSTANDARD LVCMOS33 [get_ports KEY]
set_property IOSTANDARD LVCMOS33 [get_ports clk]

set_property CLOCK_DEDICATED_ROUTE FALSE [get_nets {clk_IBUF}]
```

This demonstration only shows one button. If you want to create multiple buttons, you can design them using module instantiation. Please try it yourself. If you need to add button release debouncing, the principle is the same, and you can study it on your own.

## **The project in this chapter:**

-   **Download the complete project for this article:**
    -   **Program without button debouncing: [03\_KEY\_TEST](./03_KEY_TEST.zip)**
    -   **Program with button debouncing: [03\_PL\_KEY\_DEBOUNCE](./03_PL_KEY_DEBOUNCE.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
