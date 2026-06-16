# A simple tutorial demonstration of

> ## Summary
> Since most of the information on this website is based on version 2018.3, many Vitis users have expressed that they do not know how to operate it. Therefore, this article provides a simple Vitis usage tutorial for your reference.

---
Since most of the information on this website is based on version 2018.3, many Vitis users have expressed that they do not know how to operate it. Therefore, this article provides a simple Vitis usage tutorial for your reference.

**This article uses Vivado version 2020.2 as an example; other versions can be tried by yourself.**

**Note: The chip model, DDR model, and LED I/O in this text are based on the Smart ZYNQ SP and SL motherboards. If you are using the Smart ZYNQ standard version or other boards, please modify the information accordingly.**

This demo project demonstrates the EMIO LED lighting program in Photoshop, allowing users unfamiliar with Vitis to quickly get started with Vitis. **(Note: The Vivado section is largely the same as version 2018.3; please refer to the examples in version 2018.3.)**

## **I. Hardware Introduction**

To demonstrate the function of the two buttons, two indicator lights are introduced here. Pulling the LED driver pin high illuminates the indicator light, and pulling it low turns it off. The indicator lights are connected to pins P20 and P21 of the main chip, respectively.

![](images/image-21.png)

## **II. Creating a Vivado Project**

1) Specific steps: Create a new VIVADO project. Open the software and select "Create Project," as shown in the image below.

![](images/Create-Project.png)

2) Click NEXT. In the second dialog box that appears, enter the project name in "Project name"; select the save path in "Project location"; check "Create project subdirectory", and finally click "Next".  **Note: All paths must not contain Chinese characters in their names.**

![](images/image-4.png)

3) Click the RTL PROJECT option, then click NEXT.

![](images/image-5.png)

4) Leave the "Add Sources" option blank in step four, then click "NEXT".

![](images/image-7.png)

5) Leave the "Add Constraints" option blank in step five, then click "NEXT".

![](images/image-6.png)

6) Select the chip model  **(xc7z020clg484-1)**

![](images/image-8.png)

7) Confirm the selected information and click "Finish" to complete the Vivado project creation.

![](images/image-9.png)

## **III. Create a BLOCK design**

1) IP INTEGRATOR → Create Block Design. In the pop-up dialog box, enter the design name and click "OK", as shown in the figure below.

![](images/image-1.png)

2) In the right-hand window, click the plus sign, search for ZYNQ in the selection box, find ZYNQ7 PROCESSING SYSTEM, double-click to open it.

![](images/image-2.png)

3) The software automatically generated a Zynq block as shown in the image below. Next, some corresponding settings need to be configured. Double-click the Zynq core in the image below.

![](images/image-3.png)

4) In the pop-up window, find DDR Configuration → DDR Controller Configuration → DDR3. In the Memory Part drop-down menu, select the corresponding DDR3 according to the DDR on your board. The model used in this experiment is MT41K256M16RE-125. Select 16-bit data width. Finally, click "OK", as shown in the figure below.

![](images/image-70.png)

5) In the GPIO section of the PS's MIO configuration options, add two EMIO channels (since this test uses two, you can adjust this accordingly if you need to add buttons or other I/O).

![](images/image-11.png)

6) Finally, click "Run Block Automation" as shown in the image below. Keep the default settings in the pop-up options and click "OK" to complete the configuration of the ZYNQ7 Processing System.

![](images/image-43.png)

7) Bring out the EMIO GPIO you just added, right-click GPIO\_0 —-> Make External

![](images/image-44.png)

8) Connect M\_AXI\_GP0\_ACLK to FCLK\_CLK0 with a wire **(you can also disable AXI in the configuration page to avoid this connection).**

![](images/image-47.png)

9) Source → Design Source, right-click the BLOCK project we created, and click create HDL wrapper as shown in the figure below.

![](images/image-12.png)

Keep the default settings in the pop-up dialog box.

![](images/image-13.png)

The software automatically generates HDL files for us.

![](images/image-14.png)

## **IV. Create a constraint file and define the pins.**

(This uses the constraint method; you can also manually select the pins in the RTL configuration interface.)

1）Add Source → Add or create constraints 点Next

![](images/image-15.png)

Since no constraint files have been created for this project, we will create one here. We will set the name of the constraint file in the "File name" field and click "FINISH" to complete the creation of the constraint file.

![](images/image-16.png)

2) In Sources → Constraints, locate the constraint file you just created, double-click it, and open the XDC constraint file.

![](images/image-17.png)

Copy the following code into the constraint file to configure the output GPIO pins (the actual IO pins are marked on the silkscreen of all pin adapter boards).

```
set_property IOSTANDARD LVCMOS33 [get_ports GPIO_0_0_tri_io[0]]
set_property IOSTANDARD LVCMOS33 [get_ports GPIO_0_0_tri_io[1]]

set_property PACKAGE_PIN P20 [get_ports GPIO_0_0_tri_io[0]]
set_property PACKAGE_PIN P21 [get_ports GPIO_0_0_tri_io[1]]
```

## **V. Generate bit file**

Press the green arrow to compile the project (select OK in the pop-up window, and set the CPU CORE to maximum).

![](images/image-19.png)

Press Generate Bitstream to complete the synthesis and generate the bit file.

![](images/image-18.png)

## **VI. Vitis Project Creation**

**1) Export hardware**

File→Export→Export hardware…

![](images/image-20.png)

Select Next in the pop-up dialog box.

![](images/image-12.png)

Check the box for "include bitstream" and then select "Next".

![](images/image-13-1024x405.png)

Note down the exported address, then select Next.

![](images/image-14-1024x375.png)

Then select Finish

![](images/image-15-1024x381.png)

**2) Start Vitis and create a project.**

1) Launch in Vivado: Tools -> Launch Vitis IDE

![](images/image-16.png)

**Note: If you encounter a startup failure like the one shown below, it means you only installed HDL and not Vitis. Please refer to this CSDN page to add Vitis** [: https://blog.csdn.net/tcjy1000/article/details/126567610](https://blog.csdn.net/tcjy1000/article/details/126567610)

![](images/image-17.png)

2) After starting Vitis, define the workspace in the project directory **(note that the directory name cannot contain Chinese characters).**

![](images/image-18.png)

3) Select "Create Platform Project" to create a project.

![](images/image-19.png)

Select Next

![](images/image-20.png)

4) Select "Create project from existing xsa file" and, as shown in the image below, locate and load your xsa file.

![](images/image-21-1024x916.png)

5) Here we define the project name as LED\_TEST

![](images/image-22.png)

6) Select next

![](images/image-23.png)

7) Choose to create an empty project

![](images/image-24.png)

8) Add a main.c file to the project src -> New -> File as shown in the image below.

![](images/image-25.png)

9) Enter main.c in the pop-up window and save.

![](images/image-26.png)

10) Open the main.c file you just created and write the following code.

One thing to note is that the EMIO I/O port numbers start from 54. That is, the EMIO ports I created in VIVADO are numbered sequentially from 54-55-56 on the PS side. (Tip: those less than 54 are MIO, which are the hardware I/O ports of the chip's PS.)

```
#include "xparameters.h"
#include "xgpiops.h"
#include "xstatus.h"
#include "xplatform_info.h"
#include "sleep.h"

#define LED1    	54
#define LED2  		55

#define GPIO_DEVICE_ID  	XPAR_XGPIOPS_0_DEVICE_ID
XGpioPs Gpio;


void Gpio_Init(void){
	XGpioPs_Config *ConfigPtr;

	ConfigPtr = XGpioPs_LookupConfig(GPIO_DEVICE_ID);
	XGpioPs_CfgInitialize(&Gpio, ConfigPtr,ConfigPtr->BaseAddr);

	XGpioPs_SetDirectionPin(&Gpio, LED1, 1);
	XGpioPs_SetOutputEnablePin(&Gpio, LED1, 1);

	XGpioPs_SetDirectionPin(&Gpio, LED2, 1);
	XGpioPs_SetOutputEnablePin(&Gpio, LED2, 1);

	XGpioPs_WritePin(&Gpio, LED1, 0);
	XGpioPs_WritePin(&Gpio, LED2, 0);
}



int main(void)
{
	Gpio_Init();

	while(1){

		XGpioPs_WritePin(&Gpio, LED1, 0);
		XGpioPs_WritePin(&Gpio, LED2, 0);

		sleep(1);

		XGpioPs_WritePin(&Gpio, LED1, 1);
		XGpioPs_WritePin(&Gpio, LED2, 1);

		sleep(1);

	};

	return 0;
}
```

![](images/image-27-1024x767.png)

## **Download to the board for verification.**

Select the LED\_TEST project we generated, expand the icon to the right of the green arrow (RUN), and select Run As → 1 Launch on Hardware.

![](images/image-29.png)

**You can see the LEDs on the board flashing.**

## **Remark**

If the program does not run as expected, please check if the FPGA program is set to autoload. Right-click on our project, then select Run As → Run Configurations to configure.

![](images/image-30-1024x652.png)

Then check both "Reset entire system" and "Program FPGA" boxes, and then select "run" to try.

![](images/image-31-1024x554.png)

**The above is a simple demonstration of Vitis in Vivado version 2020.2. If you are using other versions of Vivado with Vitis, the operation may be slightly different. Please explore and try it yourself.**
