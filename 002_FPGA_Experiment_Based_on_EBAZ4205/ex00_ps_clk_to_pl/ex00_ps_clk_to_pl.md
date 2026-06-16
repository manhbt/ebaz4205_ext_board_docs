---
created: 2026-06-10T22:41:29 (UTC +07:00)
tags: []
source: ../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md
author:
---

# Experiment #0: Using the PS section to provide a clock for the PL logic (this method can be used on boards without a soldered PL crystal oscillator).

>  ## Summary
> This article introduces a method to provide a logic clock for the PL by sharing the clock with the PS. This method is applicable to ZYNQ boards that do not have a soldered PL crystal oscillator (for example, the mining board EBAZ4205 does not have this crystal oscillator by default).

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning properly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   This experiment did not use a PL-end crystal oscillator.
-   **This article demonstrates the technology on Vivado version 2018.3.**

## **I. Creating a Project**

1) Create a new project, and select the chip model XC7Z010CLG400-1

2) Create a block design

a. Go to IP INTEGRATOR → Create Block Design, enter the design name in the pop-up dialog box, and finally click "OK", as shown in the figure below.

![](images/image-59.png)

2) In the right-hand window, click the plus sign, search for ZYNQ in the selection box, find ZYNQ7 PROCESSING SYSTEM, double-click to open it.

![](images/image-2.png)

3) The software automatically generated a Zynq block as shown in the image below. Next, some corresponding settings need to be configured. Double-click the Zynq core in the image below.

![](images/image-3.png)

4) Configure the clock function in ZYNQ:

Locate the Clock Configuration option in the settings menu. Under PL Fabric Clocks, set your desired clock frequency. There are four frequencies available, similar to the functions of a PLL. Here, we set FCLK\_CLK0 to a 50MHz clock. (You can add or modify other frequencies or more clocks as needed). **(Note that our board's input clock is 33.33MHz, so the default setting is fine; otherwise, you'll need to modify the Input Frequency.)**

5) In the pop-up window, find DDR Configuration → DDR Controller Configuration → DDR3. In the Memory Part drop-down menu, select the corresponding DDR3 according to the DDR on your board. The model used in this experiment is MT41K128M16JT 125. Select 16-bit data width. Finally, click "OK", as shown in the figure below.

![](images/image-5.png)

6) After completing the above operations, click "Run Block Automation" as shown in the following figure.

![](images/image-13.png)

In the pop-up options, keep the default settings and click "OK" to complete the configuration of the ZYNQ7 Processing System, as shown below.

![](images/image-51.png)

7) Right-click the line to the right of FCLK\_CLK0, then click Make External to pull out the PS clock, as shown in the figure below.

![](images/image-14.png)

、

The result after extraction is shown in the following figure.

![](images/image-15.png)

8) Connect a wire between FCLK\_CLK0 and M\_AXI\_GP0\_ACLK to provide a clock for the PS (failure to connect will result in an error; alternatively, you can disable the AXI interface in the ZYNQ settings to avoid this connection). The final result should look like the image below.

![](images/image-16.png)

The ZYNQ PS section setup is now complete. Next, we'll design our own PL module code and its connection to the ZYNQ PS section.

At this point, you can check if there are any design errors in the block design. If there are no errors, the front design is correct.

![](images/image-17.png)

9) Create a hardware description: Source → Design Source, right-click the BLOCK project we created, and click Create HDL Wrapper as shown in the figure below (this step is equivalent to converting the drawing into the corresponding hardware description language).

![](images/image-12.png)

In the pop-up dialog box, keep the default settings; the generated _wrapper_ file will be automatically set as the top-level file.

10) Create a new .v file, named LED in this document, and copy the code from Project 1 into it (see Project 1 for details).

![](images/image-18.png)

![](images/image-19.png)

Copy the following code into LED.V

```
module LED(
     input clk,
     output led
 );
 parameter T1MS = 26'd50_000_000 ; // 50MHz crystal clock
 reg [25:0]time_count=26'd0;//Clock counter
 reg led_r=1'b0;
 always@(posedge clk)
     if(time_count>=T1MS)begin
         time_count<=26'd0;
         led_r<=~led_r;
     end
     else time_count<=time_count+1'b1;
 assign led=led_r;
 endmodule
```

11) Now that we have the clock (ZYNQ's PS module) and the FPGA's LED module, the next step is to combine the two modules. Here we can create a top-level TOP.V module and then instantiate the ZYNQ and LED modules in this top-level module (the way to create TOP.v is the same as the way to create LED.V above).

Copy the following code to TOP.V

```
`timescale 1ns / 1ps
module TOP(
  output led
);

wire clk;
LED in_1(
     .clk(clk),
     .led(led)
 );

ZYNQ_CORE_wrapper u_2(
    .FCLK_CLK0_0(clk)
);

endmodule
```

A closer look reveals that, in addition to instantiating the LED and ZYNQ modules, the code also connects the clock outputs of the LED module and the ZYNQ module together via a wire.

12) Synthesize the program

![](images/image-20.png)

After synthesis, we can see that the program's topology has changed; TOP has become the top-level module.

![](images/image-21.png)

10) In the Source window, create a constraint file.

![](images/image-22.png)

![](images/image-23.png)

Open the constraint file you just created

![](images/image-13-1024x521.png)

Add the following code to assign LED pins.

```
set_property PACKAGE_PIN H18 [get_ports led_0]
set_property IOSTANDARD LVCMOS33 [get_ports led_0]
```

13) After completion, click the "Generate Bitstream" option (it will prompt you whether to save the constraint file; just click "OK").

After the above operations, the hardware PL and PS setup and layout are complete. However, since the clock is generated by the PS, the ARM on the PS side can only provide a clock signal to the PL when it is running. **Directly downloading the bitstream file to the ZYNQ will not cause the PS to work, nor will it output a clock to the PL.** (If your motherboard works directly, it is likely that your motherboard is set to boot from FLASH or TF, and the PS section has been started and initialized after power-on. However, the clock output by the ZYNQ at this time may not be the 50MHz set in this experiment.)

To make the PS client work, you need to create a project in the SDK, even an empty project will work.

## **The following is the process of creating an empty PS project.**

1) In Vivado, select File → Export → Export hardware…, and in the pop-up dialog box, check “include bitstream” and click “OK” to confirm.

![](images/image-14.png)

Check the "include bitstream" box.

![](images/image-15.png)

2) Go to File → Launch SDK. In the pop-up dialog box, save the default settings and click "OK". The system will then open the SDK project.

![](images/image-16.png)

3) Create a new project: File → New → Application Project. Enter your project name in the new project window and select Empty Application.

![](images/image-17.png)

![](images/image-25.png)

And create a main.c file in the empty application.

![](images/image-18.png)

![](images/image-6.png)

Then copy the following code into it (this is equivalent to creating an empty program; if you need to add other functions to your Photoshop program, just modify it according to the previous chapters).

```
#include "xparameters.h"
#include "xplatform_info.h"

int main(void){
  return 0;
}
```

Then click save.

## **Download to the board for verification.**

1) For newly created projects, it's best to configure Run As first: Right-click the project and select Run As -> Run Configurations.

![](images/image-19-1024x889.png)

2) In the pop-up window, check both the "Reset entire system" and "Program FPGA" options. This will prevent the intermittent failure to work when downloading and debugging the program. **(After this operation, the system will automatically configure the FPGA, eliminating the need for manual programming of the FPGA as per previous projects.)**

If the dialog box shown below does not appear in Photoshop, you can directly double-click the application (System Debugger) on the left.

![](images/image-29-1024x705.png)

3) After setting it up, select `Run As` ->  `Launch on Hardware (System Debugger)` .

![](images/image-14.png)

**After the above operations, you can see the LED flashing regularly, proving that our PS is correctly outputting the clock to the PL.**

## **The project in this chapter:**

-   **Download the complete project for this article:  [14\_CLK\_PS\_TO\_PL\_TEST](./14_CLK_PS_TO_PL_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
