# EBAZ4205 motherboard troubleshooting and troubleshooting common problems

> ## Summary
> Because everyone's EBAZ4205 samples come from various sources, their quality is uncertain, and you need to check them yourself. Here are some checking tips.

---

## **First, power the system.**

-   If you are using our adapter board, you can directly power the motherboard via 5V USB.
-   If there is no adapter board, you can power it using the port as shown in the diagram below. **(Remember, the power and ground must not be reversed, otherwise the board will be damaged. When connecting the ribbon cable, be careful not to connect it to a regular port, otherwise it will also be damaged.)** If the power is connected to the power socket on the right, you need to solder an additional diode on the back. (You can also short-circuit it with a wire, or remove one of the three diodes that were originally soldered on the board.)

## **2\. Power-on test to check if the pre-installed system firmware is running normally.**

If the EBAZ4205 board has not been modified, it defaults to NAND FLASH boot. If the code has not been erased or the boot method changed, after power-on (the power-on method is mentioned above), the green indicator light among the two lights closest to the network port will remain constantly lit. After one minute, the other red indicator light will flash (indicating that the board is working normally, the built-in mining program is running successfully, the system has a built-in Linux system, and the Linux command line can be read via the serial port).

## **3\. If there is a malfunction, you can first use a multimeter to measure the voltage of each circuit.**

## **(If the 3.3V section only measures 2.5V, and you are using an adapter board for power supply, please see the supplementary section at the end of the article.) For other power supply issues, please see process four.**

![](images/1706966806391.png)

## **IV. Summary of Common Hardware Failure Problems**

I've had a lot of experience with EBAZ4205, and I've repaired at least a few hundred sets. Most of the problems are caused by components being knocked off or damaged during transport and stacking. So here's a simple list of some easily noticeable defects for you to check and quickly find the problem.

-   The most common problem is a broken or knocked-off ferrite bead (which can be replaced directly with a 0603 ferrite bead or a 0603 0-ohm resistor). There are two locations, as shown in the diagram below: **(L110, FB10).**

![](images/image-27.png)

-   If you encounter abnormal power supply voltages, please check if the enable (EN) resistor for the corresponding voltage is missing or damaged (if the problem is at 1.8V, please check if the transistor circuit within the coil is working properly), and check if any capacitors are missing in the power supply circuit on the front of the board.

![](images/image-28.png)

-   Additionally, if the board's default program fails to start, you should also check if the board's startup resistor is in the correct position or damaged.

1.  If the 20K resistor is at R2584, then it's NAND FLASH boot.
2.  If the 20K resistor is at R2577, then it's an SD (TF) card boot.

![](images/image-31.png)

-   If the board doesn't have any of the problems listed above, and the power supply is working properly, but it's still not operating normally, please first connect a programmer to Vivado to check if the main chip can be recognized by the Vivado software. **If it can be recognized, but the PS program cannot run, it's highly likely that there's a problem with the DDR circuitry** .

In this case, **first check whether the DDR traces have been broken (check for signs of breakage in the serpentine traces)** , and whether the resistors circled in the image below have fallen off or cracked (cracked resistors are not easily detected; you can use a multimeter to measure each resistor one by one).

![](images/image-29.png)

If the problem persists, check the VREF voltage divider resistors of the DDR, as shown in the diagram below. These six resistors are all 1.2KΩ. If these resistors are missing or damaged, the DDR will also malfunction.

![](images/image-30-1024x759.png)

-   **The above are common and easily encountered problems. If these methods still do not solve your problem, carefully inspect the entire board, observing for any fallen or damaged resistors or capacitors, scratches on the motherboard, and also checking the ZYNQ main chip for signs of burning.**

## **Additional information regarding the potential incompatibility between the adapter board's power supply and the power supply of some motherboards, along with a description and solution.**

**Some motherboards (1% probability) may malfunction when powered by an adapter board. Please see below.** ( **If the green light on the 4205's built-in power-on program remains constantly lit, it indicates that the motherboard is working normally** and you don't need to worry about this.)

Because of the presence of three reverse polarity protection diodes in the motherboard interface area, when the expansion board is powered, the 5V from the USB port is reduced to only 4.5V after passing through the motherboard diodes. This causes the 5V to 3.3V power chip on some batches of motherboards to malfunction **(actual testing shows that only about 2.5V remains at 3.3V).** ( **Most motherboards do not have this problem; over 99% of motherboards are problem-free** .)

In this situation, the three diodes near the connector can be shorted. This allows the adapter board's 4.5V to power the mainboard directly without passing through the diodes **(in this case, the 12V terminal should not be supplied with power, otherwise there is a risk of burning out the adapter board).**

![](images/image-26-edited.png)

**Of course, not all 3.3V power supply outputs of only 2.5V are caused by this reason; it could also be due to a damaged power chip or a burnt-out main chip.**
