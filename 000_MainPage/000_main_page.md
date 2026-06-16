# EBAZ4205 adapter board resource summary

> ## Summary
> Includes schematics, precautions, and engineering documentation for the EBAZ4205 adapter board (black, current model).

---

First of all, thank you for your attention and support. If you have any questions, you can search for the user "manhbt145" on the Facebook app, or the shopee store "linhkien_theone".

**Note that all materials on this site are based on Visual Studio 2018.3. If you are not familiar with the development process, please try to keep the version consistent.**

![The alt attribute of this image is empty; the file name is image-3-1024x714.png](images/image-3-1024x714.jpg)

The default program that comes with the EBAZ4205 uses a pin on the buzzer, causing a ticking sound after power-on. This is normal. The sound will disappear after you erase the EBAZ4205 program or switch the boot method (many people have asked about this, so I'm explaining it here).

## **I. Checking the EBAZ4205 motherboard for defects**

Because everyone's EBAZ4205 motherboards come from various sources, their quality is uncertain. You will need to check them yourself. For checking methods, please refer to the following links: [EBAZ4205 Motherboard Fault Checking and Common Problem Troubleshooting.](../001_HW_Related/001-ebaz4205_troubleshoting/001-ebaz4205_troubleshoting.md)

## **II. EBAZ4205 Motherboard Modification**

To make the EBAZ4205 motherboard more suitable for development, we usually make some simple modifications to it. For details, please refer to the following link: [Functional Modifications Before Using the EBAZ4205 Motherboard.](../001_HW_Related/002-ebaz4205_hw_mod/002-ebaz4205_hw_mod.md) 

## **III. Original data for EBAZ4205 (collected online)**

This information pertains to the motherboard and was previously found on other websites; it includes schematics, PCB layouts, etc.

Download link: [EBAZ original data](./EBAZ%E5%8E%9F%E5%A7%8B%E8%B5%84%E6%96%99.zip)

## **IV. EBAZ4205 Adapter Board Schematic Diagram** ( **Black Adapter Board TYPE C Version Schematic Diagram** )

Schematic: [Black Adapter Board TYPE C Version Schematic Diagram](./EBAZ_4205_ZJB_TYPE-C_Schematic_VN.pdf)

## **V. The purpose of the jumper cap on the serial port on the board is as follows:**

-   When the serial port needs to connect to the PL interface, connect the jumper cap. At this time, the USB to UART chip is connected to the ZYNQ PL.
-   When you need to connect to the PS serial port, remove the jumper cap and use DuPont wires to connect the right-side TXD and RXD pins to the corresponding PS serial port pins on the motherboard (GND does not need to be connected).

![The alt attribute of this image is empty; the file name is image-32.png](images/image-32.png)

## **VI. Power Supply to the Board**

-   If you are using our adapter board, you can directly power the motherboard via 5V USB.
-   If there is no adapter board, you can power it using the port as shown in the diagram below. **(Remember, the power and ground must not be reversed, otherwise the board will be damaged. When connecting the ribbon cable, be careful not to connect it to a regular port, otherwise it will also be damaged.)** If the power is connected to the power socket on the right, you need to solder an additional diode on the back. (You can also short-circuit it with a wire, or remove one of the three diodes that were originally soldered on the board.)

![The alt attribute of this image is empty; the file name is image.png](images/image.png)

Power supply directly through terminals

![The alt attribute of this image is empty; the file name is image-13.png](images/image-4.png)

If a large power supply terminal is used, a diode needs to be added.

## **VII. The JTAG wiring sequence for EBAZ4205 is shown in the figure below.**

![The alt attribute of this image is empty; the file name is image-33.png](images/image-33.png)

## **8\. TF Card Test Firmware (For users who have modified the TF card boot settings only** )

**If your motherboard is already configured for TF card boot** ( **most motherboards default to NAND boot, so copying the following code to the TF card won't work)** , extract the compressed file and copy the boot.bin file to the root directory of an empty TF card (remember to format it to FAT32). Insert the TF card into the motherboard's card slot, and after powering on, you should see the following result.

**Download the TF boot test compressed package** [EBAZ\_4205\_TF\_TEST](./EBAZ_4205_TF_TEST.zip)

-   a) The LCD screen will output colored stripes, and after a few seconds, it will output a changing 3D cube.
-   b) If the HDMI cable is connected to the display, colored stripes will appear on the display.
-   c) If your motherboard has a 50MHz crystal oscillator soldered on, the three LEDs will flash in a sequential manner (this can be used to test whether the crystal oscillator has been successfully soldered).

## **Motherboard related**

-   [EBAZ4205 motherboard troubleshooting and troubleshooting common problems](../001_HW_Related/001-ebaz4205_troubleshoting/001-ebaz4205_troubleshoting.md)
-   [Functional modifications before using the EBAZ4205 motherboard](../001_HW_Related/002-ebaz4205_hw_mod/002-ebaz4205_hw_mod.md) 

## **FPGA Experiment Based on EBAZ4205**

-   [Solution to EBAZ4205: When encountering a situation where the SDK cannot properly debug certain parts of the PS code.](../002_FPGA_Experiment_Based_on_EBAZ4205/001-ebaz4205_ps_debug_error/001-ebaz4205_ps_debug_error.md)
-   [Several methods to add a reset signal to the PL section of the ZYNQ board program](../002_FPGA_Experiment_Based_on_EBAZ4205/002-zynq_pl_rst/002-zynq_pl_rst.md)
-   [Vivado 2018.3 Download and Installation](../002_FPGA_Experiment_Based_on_EBAZ4205/003-vivado-2018-3/003-vivado-2018-3.md)
-   [Verilog Quick Start Notes](../002_FPGA_Experiment_Based_on_EBAZ4205/004_verilog_01/004_verilog_01.md)
-   [A simple tutorial demonstration of Vivado 2019.2 and above with Vitis](../002_FPGA_Experiment_Based_on_EBAZ4205/005_vitis/005_vitis.md)  **(most examples in this article are based on 2018.3, so this section is optional).**

-   [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used on boards without a soldered PL crystal).](../002_FPGA_Experiment_Based_on_EBAZ4205/ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   [Experiment 1 on FPGA based on EBAZ4205: Lighting up an LED using ZYNQ PL resources (Full text and images)](../002_FPGA_Experiment_Based_on_EBAZ4205/ex01-zynqplled/ex01-zynqplled.md)
-   [Experiment 2 on FPGA based on EBAZ4205: Designing a running light using ZYNQ's PL (FPGA).](../002_FPGA_Experiment_Based_on_EBAZ4205/ex02_ledwater/ex02_ledwater.md)
-   [Demonstration of button functions (IO input function) in the PL section of Experiment 3 based on EBAZ4205 FPGA](../002_FPGA_Experiment_Based_on_EBAZ4205/ex03_iobuttons/ex03_iobuttons.md)
-   For the FPGA Experiment 4 based on EBAZ4205, please refer to [the simulation demonstration of the Vivado built-in function of the FPGA Experiment 4 based on Smart ZYNQ (SP/SP2/SL version)](../002_FPGA_Experiment_Based_on_EBAZ4205/ex04_ila_test/ex04_ila_test.md) (Note: Since the simulation does not run the hardware, there is no separate simulation data for the 4205 board).
-   [Experiment 5 on FPGA based on EBAZ4205: Demonstration of FPGA hardware debugging ILA function](../002_FPGA_Experiment_Based_on_EBAZ4205/ex05_ebaz_ila/ex05_ebaz_ila.md)
-   [Experiment 6 on FPGA based on EBAZ4205: Testing the VIO online debugging function based on PL](../002_FPGA_Experiment_Based_on_EBAZ4205/ex06_vio_test/ex06_vio_test.md)
-   [Experiment 7 on FPGA based on EBAZ4205: PWM demonstration using ZYNQ FPGA resources.](../002_FPGA_Experiment_Based_on_EBAZ4205/ex07_pwm/ex07_pwm.md)
-   [Experiment 8 on FPGA based on EBAZ4205: Testing of the FPGA On-Chip Resource MMCM/PLL Clock Module](../002_FPGA_Experiment_Based_on_EBAZ4205/ex08_clock/ex08_clock.md)
-   [Experiment 9 on FPGA based on EBAZ4205: Use of FPGA on-chip resources BLOCK RAM IP core](../002_FPGA_Experiment_Based_on_EBAZ4205/ex09_bram-2/ex09_bram-2.md)
-   [Experiment 10 on FPGA based on EBAZ4205: Demonstration of a passive buzzer based on ZYNQ PL resources](../002_FPGA_Experiment_Based_on_EBAZ4205/ex10_beep/ex10_beep.md)
-   [Experiment 11 on FPGA based on EBAZ4205: FPGA UART serial communication experiment based on the PL end.](../002_FPGA_Experiment_Based_on_EBAZ4205/ex11_uart/ex11_uart.md)
-   [Experiment 12 on FPGA based on EBAZ4205: Demonstration of HDMI function using ZYNQ PL resources.](../002_FPGA_Experiment_Based_on_EBAZ4205/ex12_hdmi/ex12_hdmi.md)

## **PS Experiment Based on EBAZ4205**

-   [PS Experiment 1 Based on EBAZ4205: Lighting an LED Using EMIO via GPIO (Complete Text and Images)](../000_MainPage/000_main_page.mdmio/)
-   [PS Experiment 2 Based on EBAZ4205: Lighting an LED Using AXI-GPIO (Complete Text and Images)](../000_MainPage/000_main_page.md)
-   [PS Experiment 3 Based on EBAZ4205: Demonstration of Button Functionality via GPIO (EMIO Mode)](../000_MainPage/000_main_page.md)
-   [PS Experiment 4: External Interrupt Experiment Based on EBAZ4205](../000_MainPage/000_main_page.md/)
-   [Experiment 5: Timer Interrupt Experiment Based on EBAZ4205 PS](../000_MainPage/000_main_page.md)
-   [Experiment 6: NAND Flash Programming Based on EBAZ4205 (Flash Boot](../000_MainPage/000_main_page.md)
-   [PS Experiment 7 based on EBAZ4205: Placing the program on the TF card and demonstrating TF card booting](../000_MainPage/000_main_page.md) .
-   [PS Experiment 8: UART Function Demonstration Based on EBAZ4205](../000_MainPage/000_main_page.md)
-   [PS Experiment 9: Onboard 100Mbps Network Function Test Based on EBAZ4205 (Based on PS EMIO)](../000_MainPage/000_main_page.md)
-   [Experiment 11 on PS based on EBAZ4205: Data Interaction between PS and PL - PS Accessing the PL's reg Register](../000_MainPage/000_main_page.md)
-   [Experiment 12 on PS based on EBAZ4205: PS-PL data interaction experiment - PL (FPGA) reading and writing PS-side DDR.](../000_MainPage/000_main_page.md) 
-   [Experiment 13 on PS based on EBAZ4205: Data Interaction between PS and PL – PS Accessing BRAM Resources on the PL Side to Achieve Data Interaction between PS and PL](../000_MainPage/000_main_page.md/)  
-   [Experiment Fourteen: Using the PS section to provide a clock for the PL logic (this method can be used on boards without a soldered PL crystal oscillator).](../000_MainPage/000_main_page.md)
-   [PS Experiment Fifteen Based on EBAZ4205: Using a VDMA Module to Buffer Images and Display Them on HDMI (Part 1) - Display of Color Stripes on the PS End](../000_MainPage/000_main_page.md)
-   [PS Experiment Sixteen Based on EBAZ4205: Using a VDMA Module to Cache Images and Display Them on HDMI (Part Two) - Displaying BMP Format Images from a TF Card](../000_MainPage/000_main_page.md)

-   [The thirteenth project of EBAZ4205 uses the hardware SPI resources of Zynq's PS to drive a color LCD (black adapter board).](../000_MainPage/000_main_page.md)
-   [The thirteenth project of EBAZ4205 uses Zynq's PS resources to drive an SPI color LCD (early **purple adapter board** of the hardware SPI solution ).](../000_MainPage/000_main_page.md)

## **A partial illustrated tutorial on Petalinux based on EBAZ4205.**

-   **Petalinux Development Preparations:**
    -   [ZYNQ Petalinux Development Preparation Chapter 1: Installation of Ubuntu and VMware Virtual Machine](../000_MainPage/000_main_page.md)
    -   [ZYNQ Petalinux Development Preparation Chapter 1 (Supplement): Setting up Shared Folders in Ubuntu (Optional)](../000_MainPage/000_main_page.md)
    -   [ZYNQ Petalinux Development Preparation Chapter Two: Installing the Vivado Development Environment on Ubuntu (Optional)](../000_MainPage/000_main_page.md)
    -   [ZYNQ Petalinux Development Preparation Chapter 3: Petalinux Development Environment Installation](../000_MainPage/000_main_page.md)
-   **Petalinux development based on EBAZ4205:**
    -   [Petalinux Development Based on EBAZ4205: Chapter 1 - Vivado Basic Hardware Project Setup](../000_MainPage/000_main_page.md)
    -   [Chapter Two of the Petalinux Development Guide based on EBAZ4205 describes the entire process of creating and compiling a Petalinux project on Ubuntu (with TF card boot).](../000_MainPage/000_main_page.md)
    -   [Chapter 3 of the Petalinux development guide based on Smart Zynq describes how to create an SD card (containing boot and rootfs partitions) that can be used to boot a Petalinux system.](../000_MainPage/000_main_page.md) (The process is the same for EBAZ4205 and will not be explained separately.)
    -   [Petalinux Development Based on EBAZ4205, Chapter 4: Boot Verification](../000_MainPage/000_main_page.md)
    -   [Chapter 5 of the Petalinux development guide based on Smart Zynq explains how to remotely log in to the Petalinux system via SSH](../000_MainPage/000_main_page.mdetalinux-ssh/) (the process is the same for EBAZ4205 and will not be explained separately).
    -   [Chapter Six of Petalinux Development Based on Smart Zynq: Remote File Transfer from Windows to Petalinux System via SCP Command](../000_MainPage/000_main_page.md) (The process is the same for EBAZ4205, and will not be described separately).
    -   [Chapter 7 of Petalinux Development Based on Smart Zynq: GPIO Input/Output Experiments](../000_MainPage/000_main_page.md) (Including EBAZ4205 Part)
    -   [Petalinux Development Based on Smart Zynq, Chapter 8: GPIO Input/Output Experiment 2 – Controlling Input/Output via Application Programming](../000_MainPage/000_main_page.md/) (Including EBAZ4205 Section)
