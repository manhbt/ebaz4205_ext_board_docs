# Functional modifications before using the EBAZ4205 motherboard

> ## Excerpt
> This article introduces some modifications to the motherboard to make it more suitable for development board debugging.

---

## **I. Power Supply Upgrade**

-   If you are using our adapter board, you can directly power the motherboard via 5V USB **(in this case, no modification is usually required, unless you encounter the situation mentioned in the supplementary content at the bottom of the article, in which case you need to short any one of the three diodes).**
-   If there is no adapter board, you can use the port to supply power as shown in the diagram below. 5V-12V is acceptable. **(Remember, the power and ground must not be reversed, otherwise the board will be burned out. When connecting the ribbon cable, be careful not to connect it to a regular port, otherwise it will also be burned out.)** If the power is connected to the power socket on the right, an additional diode needs to be soldered on the back. (You can also short-circuit it with a wire, or remove one of the three diodes originally soldered on the board.)

![](images/image.png)

Power supply directly through terminals

![The alt attribute of this image is empty; the file name is image-13.png](images/image-13.png)

If a large power supply terminal is used, a diode needs to be added.

## **II. Adding a PL crystal oscillator**

The crystal oscillator in the PL section of the motherboard is not soldered by default. There are two ways to use the PL logic section:

-   Share the clock with the PS portion to the PL (this method does not require modification or soldering).
-   The PL section should be soldered with a separate crystal oscillator, including one 3225 active crystal oscillator (50MHz recommended), one 0-22R 0402 resistor, and one 0603 0R resistor or ferrite bead.

1) Solder a 0603 0-ohm resistor or a 0603 ferrite bead (ferrite bead recommended) at position L29 on the back of the board.

![](images/image-10.png)

The L29 on the back can use a 0603 0R resistor or a 0603 ferrite bead.

2) Solder a 3225-packaged 50MHz active crystal oscillator at position X5 on the front of the board (a hot air gun may be needed), and solder a 0402-packaged resistor with a capacitance between 0 and 22 ohms at position R1372.

![](images/image-11.png)

X5 is used to solder a 50MHz 3225 active crystal oscillator, and R1372 is used to solder a 0-22Ω 0402 resistor.

## **3\. Add a TF card slot** (add according to usage needs)

1) Solder the TF card slot on the front of the motherboard.

![](images/image-1.png)

2) If the board requires booting from an SD card, move the R2584 to the R2577.

![](images/image-8.png)

## **IV. Soldering the pin headers at the JTAG position**

![](images/image-2.png)

## **Additional information regarding the potential incompatibility between the adapter board's power supply and the power supply of some motherboards, along with a description and solution.**

**Some motherboards (1% probability) may malfunction when powered by an adapter board. Please see below.** ( **If the green light on the 4205's built-in power-on program remains constantly lit, it indicates that the motherboard is working normally** and you don't need to worry about this.)

Because of the three reverse polarity protection diodes on the motherboard connector, when the expansion board is powered, the USB 5V is reduced to only 4.5V after passing through the motherboard diodes. This causes the 5V to 3.3V power chip on some motherboards to malfunction **(actually, the 3.3V is reduced to approximately 2.5V).** ( **Most motherboards do not have this problem; over 99% of motherboards are problem-free** ). In this situation, the three diodes near the connector can be shorted. This allows the adapter board's 4.5V to power the motherboard directly without passing through the diodes **(in this case, the 12V terminal should not be supplied with power, otherwise there is a risk of burning out the adapter board).**

Of course, not all 3.3V power supply outputs of only 2.5V are caused by this reason; it could also be due to a damaged power chip or a burnt-out main chip.
