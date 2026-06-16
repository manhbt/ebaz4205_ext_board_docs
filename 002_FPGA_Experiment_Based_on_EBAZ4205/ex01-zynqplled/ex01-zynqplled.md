# Experiment #1 on FPGA based on EBAZ4205: Lighting up an LED using ZYNQ PL resources (Full text and images)

> ## Summary
> Every programmer's first program is "Hello World." In the FPGA field, lighting up an LED is equivalent to "Hello World." You can learn about the complete process of a project from creation to operation through this process. Below, I will use pictures and text to explain each step in detail.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

## ****I. Create a new Vivado project****

1) Specific steps: Create a new VIVADO project. Open the software and select "Create Project," as shown in the image below.

![](images/Create-Project.png)

2) Click NEXT. In the second dialog box that appears, enter the project name in "Project name"; select the save path in "Project location"; check "Create project subdirectory", and finally click "Next". **Note: All paths must not contain Chinese characters in their names.**

![](images/PROJECT-NAME.png)

3) Click the RTL PROJECT option, then click NEXT.

![](images/image.png)

4) Leave the "Add Sources" option blank in step four, then click "NEXT".

5) Leave the "Add Constraints" option blank in step five, then click "NEXT".

6) Select the chip model. The chip used on our board is XC7Z010. Select the corresponding package model in the list bar. The complete model is XC7Z010CLG400-1, as shown below. After selecting, click NEXT.

![](images/image-1.png)

7) Confirm the selected information and click "Finish" to complete the Vivado project creation.

![](images/image-4.png)

## ****II. Add VERILOG file****

1) On the main interface, click "Add Sources" on the left, then click the "Add or create design sources" checkbox and click "NEXT".

![](images/image-5.png)

2) In the Add Sources window that appears, select Create FILE as shown in the image below. In the pop-up window, select Verilog as the category, enter the file name in FILE name (here, we'll use LED), click OK, and then click FINISH.

![](images/image-7.png)

3) In the pop-up window, you can fill in the module's input and output signals. Since this part can be done in the code, just click OK to complete the creation of the Verilog file.

![](images/image-8.png)

## **III. Writing Verilog Code**

1) Double-click to open the LED.V file you just created and write the LED code into it.

![](images/image-9.png)

```
module LED(
     input clk,
     output led
 );
 parameter T1MS = 26'd50_000_000 ; // 50MHz crystal clock
 reg [25:0]time_count; // Clock counter
 reg led_r;
 always@(posedge clk)
     if(time_count>=T1MS)begin
         time_count<=26'd0;
         led_r<=~led_r;
     end
     else time_count<=time_count+1'b1;
 assign led=led_r;
 endmodule
```

2) After writing the code, compile it by pressing the green arrow.

![](images/image-10.png)

3) Next, we need to constrain the pins (there are two ways: one is through a graphical interface, and the other is by writing a constraint file. Both methods produce the same constraint file in the end—this article will introduce the graphical interface method).

Graphical Interface Pin Settings: 1) First, modify the IO interface in Package pins. Connect CLK to pin N18 of the chip, and connect the LED to pin H18 of the chip (the LED on the adapter board). 2) In the right side of the blue window, enter the IO interface and pin electrical properties in I/O std. Here, select LVCOMS3V3 for 3.3V.

![](images/image-13-1024x565.png)

4) Select Save. The first time you save, you will be prompted to enter a name for the constraint file. The pin definition information will be saved to the constraint file.

![](images/image-47.png)

5) After that, a constraint file will be added to the project. The constraint file will contain the pin definitions we just added (we can also directly add and modify the constraint file to define the pins, so we don't need to do the previous step).

![](images/image-36-1024x356.png)

6) After saving, click Generate Bitstream to synthesize and generate the Bit file.

![](images/image-18.png)

7) After successful completion, the dialog box shown below will appear. Click OK to confirm.

![](images/image-21.png)

## **IV. Download and Debugging**

1) Connect the downloader's JTAG port to the board. After powering on the board, click "Auto Connect" under "OPEN TARGET" in "PROGRAM AND DEBUG" to connect the board.

![](images/image-19.png)

If the connection is successful, the device will be displayed in the hardware panel on the right, as shown in the image below.

![](images/image-20.png)

2) Next, download the bit file. Right-click the device and select "Program Device".

![](images/image-51.png)

3) A generated BIT file will appear by default. If it doesn't, you need to manually add the path and click PROGRAM to download.

![](images/image-52.png)

4) After downloading, the board starts running according to our code. The H18 LED starts flashing at 1-second intervals (at the same time, the DONE LED next to the chip also lights up after the program download is complete, indicating that the chip is working normally).

The above describes the completion process of this project. (For an explanation of the LED code, please refer to Experiment 2.)

## **The project in this chapter:**

-   **Download the complete project for this article: [01\_PL\_LED\_TEST](01_PL_LED_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
