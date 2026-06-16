# Troubleshooting EBAZ4205 Issues

> ## Summary
> As the title suggests, I occasionally encounter errors during SDK debugging of mining rigs. The error messages vary slightly each time, but are roughly as follows:

---

![](images/image-14.png)

Then, downloading the FPGA code failed again.

![](images/image-15.png)

**Causes**

1) The DDR configuration information is incorrect during VIVADO hardware configuration. Please check carefully.

2) The mining rig's built-in program starts running as soon as it's powered on, causing a conflict with the original code during the download process and resulting in download failure **(this has a high probability of occurring).**

**Solution (Method 5 is recommended)**

**The first issue** is to check if the DDR information was entered incorrectly during software configuration.

**The second type of problem** (high probability of occurrence)

1) Generally, powering the board **back on** and testing several times will usually succeed.

2) If the second method (power off) also fails, or the success rate is very low, erasing the NAND code can be considered.

3) Besides erasing the NAND code, you can also put the board into JTAG boot mode by adjusting the startup resistor (or temporarily short-circuiting the startup resistor with tweezers), thus preventing it from being affected by the program running inside the board.

4) Method four: Boot the board from the TF card, but do not insert the TF card. This way, the system cannot read the program after each boot, and there will be no conflict or error with online PS debugging (if the TF card is inserted and has an executable image, it will work normally according to the image).

5) Recently, I discovered that the debug program download process can be configured to reset the system and re-download the PL (Program File Explorer) during each download. After changing this setting, the new debug code can be downloaded normally regardless of whether other programs were running on the system previously. **(Recommended)** 20220510

**Method 3 temporarily boots the system in JTAG mode to enter debug mode. The operation process is as follows:** (Alternatively, you can adjust the resistor position to make the hardware default to JTAG boot. This method is similar to the fourth method and will not be described in detail.)

To temporarily boot the board from JTAG debug mode, simply keep IO2 low for the moment of power-on.

As shown in the diagram below, you can use the tweezers to keep R2585 short-circuited before powering on the board (the system is not powered on at this time), and then power on the board to boot the system from JTAG mode (if successful, the original program that came with the board will not run). After successfully entering JTAG mode, you can release the tweezers.

![](images/16375592801.png)

Please handle with extreme care to avoid damaging the wiring and circuitry.

## **Method 4: Switching to TF card boot**

1.  To change from NAND FLASH boot to TF card boot, simply move the 20K resistor of R2584 to the position of R2577 (the position shown in the diagram is for NAND FLASH boot; simply move this resistor from the bottom to the top).

![](images/image-4.png)

2\. After changing the boot mode to TF card mode, do not insert the TF card. This way, the system will not be able to read the program each time it boots up, thus avoiding conflicts and errors with online PS debugging.

Method 4 can also **temporarily** boot the system from the TF card. Before booting, short-circuit R2577 with tweezers, then power on the device. After powering on, release the tweezers, and the system will temporarily boot from the TF card. Without a TF card, the system will not work by default.

## **Method** 5 (Recommended **method )**

1.  In the normal Photoshop debugging interface, click the settings item under RUN AS, as shown in the image below.

![](images/image-42.png)

2\. In the settings, check the options to reset the entire project and download the FPGA code as shown in the image below, and then click Apply and RUN.

![](images/image-43.png)

3\. After that, each time you select the project and click the green arrow "RUN", the entire system will be automatically reset and the FPGA code will be automatically downloaded (no need to manually download the FPGA code anymore). The success rate is very high and there will be no errors (if there was an error last time, you must power cycle and test again after changing the settings).
