# ZYNQ Petalinux Development

> ## Summary
> Petalinux development doesn't necessarily require installing Vivado on Ubuntu , but if we're using it to develop PYNQ, then a PYNQ build environment is necessary . This chapter will demonstrate how to install Vivado and the JTAG cable driver step by step on Ubuntu. You can decide whether you need to install Vivado on Ubuntu based on your own use case.

---
**Petalinux development doesn't necessarily require installing Vivado on Ubuntu** , **but if we're using it to develop PYNQ, then a PYNQ build environment is necessary** . This chapter will demonstrate how to install Vivado and the JTAG cable driver step by step on Ubuntu. You can decide whether you need to install Vivado on Ubuntu based on your own use case.

**To maintain consistency with previous information, we will choose to install Vivado version 2018.3 here.**

Below is a complete step-by-step installation guide with pictures. Please refer to it. If you need to install the Windows version of Vivado, please refer to the link below.

[Vivado 2018.3 Download and Installation (Windows)](../003-vivado-2018-3.md)

## **Vivado download**

Xilinx's official website has a download center where you can download the desired versions of Vivado, PetaLinux, and other tools.

[https://www.xilinx.com/support/download.html](https://www.xilinx.com/support/download.html)

![](images/image-93-1024x587.png)

Since the 2018.3 version we're installing is relatively early, we'll click on the Vivado archive to expand the Vivado version list.

![](images/image-94.png)

Then click on the 2018.3 version we want.

![](images/image-95-1024x791.png)

After expanding, select Vivado HLx 2018.3: All OS installer Single-File Download to download **(this version is for all systems and can also be installed on Linux).**

![](images/image-96.png)

Click the title to download.

![](images/image-97.png)

Note that you will be required to register a Xilinx account here. Just create one for yourself (having an account will make it easier to download materials from the official website in the future).

![](images/image-98.png)

After registering and logging in, click the previous link, fill in the corresponding information in the form, scroll to the bottom, and click "download" to start downloading.

![](images/image-100.png)

If you find the webpage download too slow, you can copy the link and download it using Xunlei.

![](images/image-99-1024x336.png)

After a long wait, the installation package was finally downloaded.

![](images/image-101.png)

## **VIVADO Installation**

1) Unzip the installation package

Right-click to extract the compressed file (the image below shows right-click extraction in Windows 11; note that you need to install decompression software beforehand, and please ensure that you have enough space on your hard drive before extraction).

![](images/image-103-1024x503.png)

Wait for decompression to complete

![](images/image-104.png)

2) Start Installation

Here we choose to copy the already extracted installation folder (because extracting it in a virtual machine is slow and will take up twice the space of the installation package).

![](images/image-24-1024x884.png)

Choose a temporary location to store the installation folder. For convenience, we'll choose the desktop. Right-click on an empty area of the desktop and select Paste.

![](images/image-25.png)

Wait for the file copying to complete.

![](images/image-26.png)

Once the file copying is complete, double-click to enter the folder.

![](images/image-27.png)

Right-click in an empty area of the folder and select "Open in Terminal" to open the command-line terminal.

![](images/image-28.png)

Enter the following command in the command line: \`sudo ./xsetup\` to start the installation.

```
sudo ./xsetup
```

![](images/image-29.png)

The system will prompt you to enter the administrator password (if you followed my previous steps on Ubuntu, the password here is the same 1234 that I was prompted to set before).

![](images/image-30.png)

If everything goes smoothly, the Vivado installation interface will pop up, as shown in the image below.

![](images/image-31.png)

Since our installation package is version 2018.3, the software will automatically search for the latest version. Here, we'll ignore this and select "continue," then click "Next."

![](images/image-32.png)

![](images/image-33.png)

**In the version selection section, check the Vivado HL Design Edition** box , and then click Next.

-   Vivado HL WebPACK: Free version, with minimal features.
-   Vivado HL Design Edition: Paid, moderate functionality
-   Vivado HL System Edition: Paid, with the most features. The System Edition includes a system generator for DSP with MATLAB.
-   Documentation Navigator (Standalone): Documentation, installed separately.

![](images/image-49.png)

Here you can select based on the actual chip model used, which can save hard drive resources (for example, if you only use the ZYNQ7010 or ZYNQ7020 series, you can directly select ZYNQ-7000 in SOC; other chip series can be deselected. For example, in the image below, I only kept the options in SOCS). Other settings such as DESIGN TOOLS can be kept at their default settings (make sure to keep the SDK checkbox).

![](images/image-35.png)

Please ensure the installation path remains the default.

![](images/image-36.png)

A prompt will then appear asking if you want to create a new path; just click YES.

![](images/image-37.png)

Click Install to proceed with the installation.

![](images/image-38.png)

Then came the lengthy installation process, which took about 20 minutes.

![](images/image-39.png)

![](images/image-40.png)

The software then displays a certificate management interface.

Since the software itself is paid, we can choose a 30-day trial version (which can only be used for 30 days). If we want to use it for a longer period, we can only obtain a license through purchase or other channels.

![](images/image-42.png)

Those with certificates can import them using the Load License method.

![](images/image-43.png)

Certificates can be obtained by purchasing genuine copies from the official website if possible, or through searching on Baidu **(this will not be elaborated here, nor can it be; please try it yourself** ).

We tried opening VIVADO, clicking on the command line, and entering the following code in the command line.

```
source /tools/Xilinx/SDK/2018.3/settings64.sh
```

![](images/image-44.png)

Then type vivado

```
living
```

The command line will then begin loading Vivado. If Vivado is started, as shown in the image below, the installation has been successful.

![](images/image-45-1024x334.png)

## **JTAG cable driver installation**

If you need to install the JTAG driver, follow these steps.

Run the following command in the terminal window to navigate to the corresponding directory.

```
cd /tools/Xilinx/Vivado/2018.3/data/xicom/cable_drivers/lin64/install_script/install_drivers/
```

Next, use the following command to install the downloader driver. You will be prompted to enter the administrator password; just enter it correctly.

```
sudo ./install_drivers
```

![](images/image-46-1024x437.png)

The JTAG driver installation is now complete. Next, plug in the JTAG downloader. The system will prompt you to connect using the host machine or a virtual machine. Here, we choose to connect to the virtual machine, as shown in the image below.

![](images/image-47.png)

Next, we connect the JTAG cable to the FPGA motherboard and then open Vivado for testing. If the software can detect our FPGA chip at this point, it proves that JTAG has been successfully installed.

![](images/image-48-742x1024.png)
