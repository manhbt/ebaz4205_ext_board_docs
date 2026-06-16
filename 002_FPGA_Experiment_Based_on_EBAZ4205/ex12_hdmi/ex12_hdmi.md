# Experiment 12 on FPGA based on EBAZ4205: Demonstration of HDMI function using ZYNQ PL resources.

> ## Summary
> I've always felt that the advanced application area of FPGAs lies in image processing, so this expansion board specifically added an HDMI output interface. This article demonstrates how to use PL logic resources to drive the HDMI circuitry on the adapter board to achieve screen tapping.

---

-   **The experimental procedure applies to commercially available EBAZ4205 boards that are functioning correctly.**
-   **This experiment requires connecting to the EBAZ4205 adapter board at this site.**
-   **This experiment assumes that a 50MHz active crystal oscillator has been soldered onto the EBAZ4205 motherboard.**
    -   If the motherboard does not have a soldered crystal oscillator, you can provide a clock to the PL terminal using the method described below. [The EBAZ4205 ZYNQ provides a clock to the PL logic through the PS section (this method can be used for boards without a soldered PL crystal oscillator).](../ex00_ps_clk_to_pl/ex00_ps_clk_to_pl.md)
-   **This article demonstrates the technology on Vivado version 2018.3.**

**Experiment Content:** In this experiment, we will design an image generation module (800x600 resolution and 1080P resolution) conforming to RGB888 output (color stripe generation module) using Verilog, and output the image using the HDMI resources on the board and display it on an external HDMI display. This will help us become familiar with the HDMI development process of our board and prepare for subsequent FPGA image processing-related development.

**I. Hardware Introduction:**

Schematic diagram of the HDMI section:

![](images/image-2.png)

Schematic diagram of the HDMI section of the expansion board

The HDMI\_TX\_TMDS\_DATA0-1-2 and HDMI\_CLK\_TX\_TMDS signals are both connected to the ZYNQ's PL differential signal line.

As mentioned above, the HDMI port of the EBAZ4205 adapter board is not connected to an external HDMI chip. Instead, it is directly connected to the FPGA's I/O via differential lines. This means that the FPGA's logic implements the function of an external HDMI chip. This method can meet most HDMI output display usage scenarios and supports up to 1080P 60fps video output.

**(Based on feedback, some non-standard HDMI monitors experience compatibility issues, primarily with DIY HDMI small screens. Apart from these, the vast majority of brand-name HDMI monitors work without problems in practice.)**

To drive the HDMI portion and output images, we also need to use an IP core, RGB2DVI, designed by Digilent. The official download address for this IP core is as follows: [https://github.com/Digilent/vivado-library](https://github.com/Digilent/vivado-library) . For ease of use, I've also downloaded this IP core and uploaded it to this site for reference (IP copyright belongs to Digilent): [rgb2dvi.zip](./rgb2dvi.zip)

The input timings of RGB2DVI meet the VGA standard. Below are the parameters for VGA resolution.

![](http://xilinx.eetrend.com/files-eetrend-xilinx/blog/201804/12782-36276-tu_9shi_xu_can_shu_.png)

Timing diagrams, the concept of hidden line removal, and parameters of different regions at different resolutions.

![](http://xilinx.eetrend.com/files-eetrend-xilinx/blog/201804/12782-36275-tu_8ge_ge_qu_yu_de_can_shu_.png)

## **I. Creating a Vivado Project**

**The process of creating the project can be found in Experiment 1, and will not be described in detail here. [Experiment 1 on FPGA based on EBAZ4205: Lighting an LED using ZYNQ PL resources (Complete text and images)](../ex01-zynqplled/ex01-zynqplled.md) (Chip model selected: XC7Z010CLG400-1)**

## **II. Clock Module Design**

We attempted to output an image with a resolution of 800x600. Referring to the VGA resolution parameter table above, the required pixel clock for 800x600 resolution is 40MHz, while the active crystal soldered on our board is 50MHz. Therefore, we need to use the clock management module MMCM to generate the required 40MHz frequency and a 200MHz frequency (5 times the pixel clock) **.**

The VIVADO system provides many powerful built-in modules, including the clock module we need. Here, we only need to call the clock module and input the parameters we need.

1) First, click on the IP Catalog to open the module selector. In the search bar, enter "CLOCKING". The system will automatically display matching Clocking Wizard options. Double-click it.

![](images/image-3.png)

2) In the pop-up window, we change the input frequency to the 50MHz clock soldered on the board, and change the right side to single-ended input.

![](images/image-11-1024x660.png)

3) In the output Clocks option, change clk\_out1 to 40m and clk\_out2 to 200m.

![](images/image-12.png)

4) Scroll to the bottom of the interface. Since our requirements are not high, remove the clock reset and locked options, and finally click OK to generate the module.

![](images/image-15.png)

## 2\. Import the downloaded DVI2RGB module

1) Click Setting

![](images/image-24.png)

2) In the pop-up settings window, as shown in the image below, expand the IP option, select Packager, and then click the plus sign to add a directory. Select the RGB2DVI directory **(the RGB2DVI directory has already been copied to the project directory beforehand)** , and click OK.

![](images/image-28-1024x428.png)

3) Import the RGB to DVI IP address. As shown in the image below, search for "RGB" in the IP manager, double-click it, and open the "RGB to DVI Video Encoder" option.

![](images/image-30.png)

4) Configure the RGB2DVI module. Since we have already set a 5x encoding clock in the clock module, there is no need to generate a module clock in the module itself. As shown in the image below, uncheck the boxes next to "Reset" and "Internal Serial Clock," then click OK.

![](images/image-31.png)

After completion, we obtained two modules.

![](images/image-32.png)

**One thing to note here is that the official RGB2DVI manual clearly states that the corresponding 24-bit wiring sequence is RBG, not RGB. You need to pay extra attention to this when using it.**

![](images/image-53-1024x464.png)

## **IV. Adding our code content**

1) Here, a display module is created. This module is responsible for outputting standard RGB timings, as shown below (color\_bar.v).

```
//www.hellofpga.com//
`timescale 1ns / 1ps
module color_bar (
    input wire clk,
    input wire rst_n,
    output reg hsync,
    output reg vsync,
    output reg de,
    output reg [7:0] rgb_r,
    output reg [7:0] rgb_g,
    output reg [7:0] rgb_b
);


    //`define RES_1080P
    `define RES_800x600

    `ifdef RES_800x600
        parameter H_ACTIVE = 800;
        parameter H_FRONT = 40;
        parameter H_SYNC = 128;
        parameter H_BACK = 88;
        parameter V_ACTIVE = 600;
        parameter V_FRONT = 1;
        parameter V_SYNC = 4;
        parameter V_BACK = 23;
    `endif

    `ifdef RES_1080P
        parameter H_ACTIVE = 1920;
        parameter H_FRONT = 88;
        parameter H_SYNC = 44;
        parameter H_BACK = 148;
        parameter V_ACTIVE = 1080;
        parameter V_FRONT = 4;
        parameter V_SYNC = 5;
        parameter V_BACK = 36;
    `endif


    reg [11:0] h_count = 0;
    reg [11:0] v_count = 0;
    reg pix_data_req;

    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)begin
            h_count<=12'd0;
            v_count<=12'd0;
            pix_data_req<=1'b0;
            de<=1'b0;
        end
        else begin
            if (h_count < H_ACTIVE + H_FRONT + H_SYNC + H_BACK - 1'b1)
                h_count <= h_count + 1;
            else begin
                h_count <= 0;
                if (v_count < V_ACTIVE + V_FRONT + V_SYNC + V_BACK - 1'b1)
                    v_count <= v_count + 1;
                else
                    v_count <= 0;
            end

            hsync <= (h_count < H_SYNC) ? 0 : 1;
            vsync <= (v_count < V_SYNC) ? 0 : 1;

            de <= ((h_count >= H_SYNC + H_BACK ) && (h_count < H_SYNC + H_BACK + H_ACTIVE)
                  &&(v_count >= V_SYNC + V_BACK ) && (v_count < V_SYNC + V_BACK + V_ACTIVE)) ? 1'b1:1'b0;

            pix_data_req <= ((h_count >= H_SYNC + H_BACK -1'b1 ) && (h_count < H_SYNC + H_BACK + H_ACTIVE -1'b1)
                         &&(v_count >= V_SYNC + V_BACK ) && (v_count < V_SYNC + V_BACK + V_ACTIVE)) ? 1'b1:1'b0;
         end
    end


wire [11:0] pix_xpos = pix_data_req ? (h_count - (H_SYNC + H_BACK) ):12'd0;

    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)begin
            rgb_r<=8'h00; rgb_g<=8'h00;  rgb_b<=8'h00;
        end
        else if(pix_data_req)begin
            if(pix_xpos==12'd0)
                begin rgb_r<=8'hff; rgb_g<=8'hff;  rgb_b<=8'hff;  end  //White
            else if(pix_xpos ==( H_ACTIVE / 8 ) * 1)
                begin rgb_r<=8'hff; rgb_g<=8'hff;  rgb_b<=8'h00;  end  //Yellow
            else if(pix_xpos ==( H_ACTIVE / 8 ) * 2)
                begin rgb_r<=8'h00; rgb_g<=8'hff;  rgb_b<=8'hff;  end  //Cyan
            else if(pix_xpos ==( H_ACTIVE / 8 ) * 3)
                begin rgb_r<=8'h00; rgb_g<=8'hff;  rgb_b<=8'h00;  end  //Green
            else if(pix_xpos ==( H_ACTIVE / 8 ) * 4)
                begin rgb_r<=8'hff; rgb_g<=8'h00;  rgb_b<=8'hff;  end  //Magenta
            else if(pix_xpos ==( H_ACTIVE / 8 ) * 5)
                begin rgb_r<=8'hff; rgb_g<=8'h00;  rgb_b<=8'h00;  end  //Red
            else if(pix_xpos ==( H_ACTIVE / 8 ) * 6)
                begin rgb_r<=8'h00; rgb_g<=8'h00;  rgb_b<=8'hff;  end  //Blue
            else if(pix_xpos ==( H_ACTIVE / 8 ) * 7)
                begin rgb_r<=8'h00; rgb_g<=8'h00;  rgb_b<=8'h00;  end  //Black
        end
        else begin
            rgb_r<=8'h00; rgb_g<=8'h00;  rgb_b<=8'h00;
        end
    end


endmodule
```

2) Create a top-level module that calls the clock, RGB2DVI, and stripe display modules (top.v). Note that vid\_pData({R,B,G}) is used **instead of RGB (because the RGB2DVI wiring sequence is RBG, not RGB).**

```
//www.hellofpga.com//
`timescale 1ns / 1ps
module top(
    input clk,
    output[2:0] TMDS_DATA_p,
    output[2:0] TMDS_DATA_n,
    output      TMDS_CLK_p,
    output      TMDS_CLK_n
    );

    wire clk_40m;
    wire clk_200m;
    clk_wiz_0 u2(
        .clk_in1(clk),
        .clk_out1(clk_40m),
        .clk_out2(clk_200m)
    );

    wire VGA_HS,VGA_VS,VGA_DE;
    wire[7:0] R,G,B;


    color_bar u4 (
        .clk(clk_40m),
	    .rst_n(1'b1),
	    .hsync(VGA_HS),
	    .vsync(VGA_VS),
	    .de(VGA_DE),
        .rgb_r(R),
        .rgb_g(G),
        .rgb_b(B)
);


    rgb2dvi_0 u1(
        .aRst_n(1'b1),
        .SerialClk(clk_200m),
        .PixelClk(clk_40m),
        .TMDS_Clk_p(TMDS_CLK_p),
        .TMDS_Clk_n(TMDS_CLK_n),
        .TMDS_Data_p(TMDS_DATA_p),
        .TMDS_Data_n(TMDS_DATA_n),
        .vid_pData({R,B,G}),
        .vid_pHSync(VGA_HS),
        .vid_pVSync(VGA_VS),
        .vid_pVDE(VGA_DE)
    );
endmodule
```

Finally, add the constraint file (HDMI\_TEST.XDC). Because version V1.3 hardware has adjusted the HDMI CLK pin, please use the corresponding constraints according to the version of your actual board.

```
set_property IOSTANDARD LVCMOS33 [get_ports clk]
set_property PACKAGE_PIN D19 [get_ports {TMDS_DATA_p[0]}]
set_property PACKAGE_PIN C20 [get_ports {TMDS_DATA_p[1]}]
set_property PACKAGE_PIN B19 [get_ports {TMDS_DATA_p[2]}]
set_property PACKAGE_PIN F19 [get_ports TMDS_CLK_p]
set_property PACKAGE_PIN N19 [get_ports clk]
```

## **5\. Compile and synthesize the code, and then run it.**

The final display effect is shown in the image. The code above achieves a stable 60Hz HDMI output at 800x600 resolution (complete code is at the end of this article).

![](images/image-33.png)

## **VI. Code Interpretation:**

**1) Different parameters for different resolutions**

The input timings of RGB2DVI meet the VGA standard. Below are the parameters for VGA resolution.

![](http://xilinx.eetrend.com/files-eetrend-xilinx/blog/201804/12782-36276-tu_9shi_xu_can_shu_.png)

Timing diagrams, the concept of hidden line removal, and parameters of different regions at different resolutions.

![](http://xilinx.eetrend.com/files-eetrend-xilinx/blog/201804/12782-36275-tu_8ge_ge_qu_yu_de_can_shu_.png)

Returning to these two images, different resolutions have different parameters. Below are the parameters for 800×600 and 1080P, which can be selected using \`define RES\_800x600\` or \`define RES\_1080P\`. The parameters correspond to the content in the charts above.

```
    //`define RES_1080P
    `define RES_800x600

    `ifdef RES_800x600
        parameter H_ACTIVE = 800;
        parameter H_FRONT = 40;
        parameter H_SYNC = 128;
        parameter H_BACK = 88;
        parameter V_ACTIVE = 600;
        parameter V_FRONT = 1;
        parameter V_SYNC = 4;
        parameter V_BACK = 23;
    `endif

    `ifdef RES_1080P
        parameter H_ACTIVE = 1920;
        parameter H_FRONT = 88;
        parameter H_SYNC = 44;
        parameter H_BACK = 148;
        parameter V_ACTIVE = 1080;
        parameter V_FRONT = 4;
        parameter V_SYNC = 5;
        parameter V_BACK = 36;
    `endif
```

**2) The logic of hsync, vsync, and de is as follows:**

```
if (h_count < H_ACTIVE + H_FRONT + H_SYNC + H_BACK - 1'b1)
    h_count <= h_count + 1;
else begin
    h_count <= 0;
if (v_count < V_ACTIVE + V_FRONT + V_SYNC + V_BACK - 1'b1)
    v_count <= v_count + 1;
else
    v_count <= 0;
end

hsync <= (h_count < H_SYNC) ? 0 : 1;
vsync <= (v_count < V_SYNC) ? 0 : 1;

de <= ((h_count >= H_SYNC + H_BACK ) && (h_count < H_SYNC + H_BACK + H_ACTIVE) &&(v_count >= V_SYNC + V_BACK ) && (v_count < V_SYNC + V_BACK + V_ACTIVE)) ? 1'b1:1'b0;
```

Where `h_count`and `v_count`are counters in the horizontal and vertical directions, respectively.

-   The h\_count cycle is from H\_SYNC to H\_BACK (H\_BP) to H\_ACTIVE to H\_FRONT (H\_FP).
-   The v\_count cycle is from V\_SYNC to V\_BACK (V\_BP) to V\_ACTIVE to V\_FRONT (H\_FP).
-   \`de\` refers to the area where both \`H\_ACTIVE\` and \`V\_ACTIVE\` are valid, i.e., the image display area.

The following diagram shows an LCD control timing sequence from ST, which can also be used to understand the process.

![](images/image-61.png)

**3) The display area of colored stripes:**

a) Add a signal pix\_data\_req, which is similar to de, both representing the valid display area. However, pix\_data\_req counts one pixel earlier than de in the h count, so that the color data to be displayed is prepared before the de signal.

```
pix_data_req <= ((h_count >= H_SYNC + H_BACK -1'b1 ) && (h_count < H_SYNC + H_BACK + H_ACTIVE -1'b1)&&(v_count >= V_SYNC + V_BACK ) && (v_count < V_SYNC + V_BACK + V_ACTIVE)) ? 1'b1:1'b0;
```

b) Add a pix\_xpos signal, which corresponds to the x-coordinate (counting from 0) in the valid display area.

```
wire [11:0] pix_xpos = pix_data_req ? (h_count - (H_SYNC + H_BACK) ):12'd0;
```

c) The logic of the colored stripes is also relatively easy to understand. We divide H\_ACTIVE into 8 equal parts, and each part is displayed in a different color for demonstration. The 8 equal parts are divided in the following way.

(H\_ACTIVE / 8 ) \* n This part represents the 8-part color division. When our current pix\_xpos == (H\_ACTIVE / 8 ) \* n, the corresponding RGB color will be output. **(Because our H\_ACTIVE value is fixed, the multiplication and division here are converted into corresponding results during the Vivado compilation process. The value fed into the FPGA will be a constant, not calculated by the FPGA.)**

```
if(pix_data_req)begin
    if(pix_xpos==12'd0)
        begin rgb_r<=8'hff; rgb_g<=8'hff;  rgb_b<=8'hff;  end
    else if(pix_xpos ==( H_ACTIVE / 8 ) * 1)
        begin rgb_r<=8'hff; rgb_g<=8'hff;  rgb_b<=8'h00;  end
    else if(pix_xpos ==( H_ACTIVE / 8 ) * 2)
        begin rgb_r<=8'h00; rgb_g<=8'hff;  rgb_b<=8'hff;  end
    else if(pix_xpos ==( H_ACTIVE / 8 ) * 3)
        begin rgb_r<=8'h00; rgb_g<=8'hff;  rgb_b<=8'h00;  end
    else if(pix_xpos ==( H_ACTIVE / 8 ) * 4)
        begin rgb_r<=8'hff; rgb_g<=8'h00;  rgb_b<=8'hff;  end
    else if(pix_xpos ==( H_ACTIVE / 8 ) * 5)
        begin rgb_r<=8'hff; rgb_g<=8'h00;  rgb_b<=8'h00;  end
    else if(pix_xpos ==( H_ACTIVE / 8 ) * 6)
        begin rgb_r<=8'h00; rgb_g<=8'h00;  rgb_b<=8'hff;  end
    else if(pix_xpos ==( H_ACTIVE / 8 ) * 7)
        begin rgb_r<=8'h00; rgb_g<=8'h00;  rgb_b<=8'h00;  end
end
```

## **7\. Change the resolution** (1080P)

**1) Modify timing parameters**

If we want to change the resolution to 1080P or another resolution, we only need to adjust the parameters in our \`color\_bar\`. Since our demo code already includes a 1080p parameter, we simply need to change the macro definition in the program from \`define RES\_800x600\` to \`define RES\_1080P\`. For other resolutions, simply modify the corresponding parameters according to the previous VGA timing table.

```

    `ifdef RES_1080P
        parameter H_ACTIVE = 1920;
        parameter H_FRONT = 88;
        parameter H_SYNC = 44;
        parameter H_BACK = 148;
        parameter V_ACTIVE = 1080;
        parameter V_FRONT = 4;
        parameter V_SYNC = 5;
        parameter V_BACK = 36;
    `endif
```

**2) Modify the corresponding clock**

Taking 1080p as an example ( **note that due to factors such as the connector and the fact that the HDMI wiring on the motherboard is not differential, 1080p can only reach 50 frames per second; 60 frames per second will be unstable** ), modify clk\_out1 to 123.75 (1080p 50fps), and modify clk\_out2 to 5 times clk\_out1, i.e., 618.75. (If you want to try setting the clock to 148.5 and 742.5 for 1080p 60fps, this will be less stable; please try it yourself.)

![](images/image-38.png)

**Note: Our clock module aims to provide clock signals only to HDMI, as adding multiple clock outputs could cause the Actual clock to deviate significantly from our setpoints.** (Because the FPGA has multiple internal clock modules, other functions can be instantiated with new clock modules.)

After recompiling and running the program, we can see that the board's resolution has been changed to 1080P.

**Because the clock speed of mmcm exceeds the maximum recommended value for mmcm IP settings in 1080P mode, it may not be compatible with all monitors. Please try it yourself.**

![](images/image.png)

## **The project in this chapter:**

-   **Download the complete project for this article:  [12\_PL\_HDMI\_TEST](./12_PL_HDMI_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboard for this project: EBAZ4205 motherboard + adapter board**
