# Experiment #4 based on EBAZ4205: Demonstration of Vivado's built-in simulation function in FPGA

> ## Summary
> When working on projects using FPGAs, most of the time is spent on debugging. In addition to actually running the FPGA on the board to see the results and debugging with ILA, you can also use software for simulation. This article will briefly demonstrate the simulation function built into Xilinx.

---

-   **This section applies to Smart ZYNQ SP SP2 and SL boards (excluding Smart ZYNQ Standard Edition). For Standard Edition boards or other boards from this site, please refer to the corresponding board catalog.**
-   **This article demonstrates the technology on Vivado version 2018.3.**

Simulation is crucial in our design process. When the logic we write is complex, routing and synthesis using Vivado can take tens of minutes or even several hours. Sometimes, after finally synthesizing and generating the bit data, we find that there is a problem with our logic. Modifying and downloading again can take a lot of time, and we may not even be able to find the problem. This is where the importance of simulation becomes apparent.

The simulation function differs from the ILA function. The ILA function can be understood as the logic analyzer inside the FPGA, which is equivalent to acquiring the signal waveforms inside the FPGA and uploading them to the software for display. The simulation function, on the other hand, is equivalent to simulating the results and intermediate signal waveforms based on the logic we have written. Through simulation, we can determine whether each module works as expected and whether there are any unexpected problems during the program design process.

Another advantage of simulation is that it allows you to observe waveforms from time 0 and add a large number of observation signals, which is incomparable to downloading to the board to observe the results or using ILA to capture waveforms.

Beginners may be resistant to simulation, but if you master simulation skills, you can achieve twice the result with half the effort.

This article uses a simple counter project to demonstrate the use of the ILA functional module.

This demonstration is based on Vivado version 2018.3. Please explore other versions on your own.

## **I. Creating a Vivado Project**

1) Specific steps: Create a new VIVADO project. Open the software and select "Create Project," as shown in the image below.

![](images/Create-Project.png)

2) Click NEXT. In the second dialog box that appears, enter the project name in "Project name"; select the save path in "Project location"; check "Create project subdirectory", and finally click "Next".  **Note: All paths must not contain Chinese characters in their names.**

![](images/image-35.png)

3) Click the RTL PROJECT option, then click NEXT.

![](images/image.png)

4) Leave the "Add Sources" option blank in step four, then click "NEXT".

5) Leave the "Add Constraints" option blank in step five, then click "NEXT".

6) Select chip model XC7Z020CLG484-1

![](images/40fe2010bc01c1ed8650aa64b79d7059_image-3-1024x846-1.png)

7) Confirm the selected information and click "Finish" to complete the Vivado project creation.

![](images/image-4-1024x859.png)

## **II. Add our Verilog logic**

1) On the main interface, click "Add Sources" on the left, then click the "Add or create design sources" checkbox and click "NEXT".

![](images/image-5.png)

2) In the Add Sources window that appears, select Create FILE as shown in the image below. In the pop-up window, select Verilog as the category. Enter the file name in FILE name, here we use "count\_module" instead. Click OK and then click FINISH.

![](images/image-87.png)

3) In the pop-up window, you can fill in the module's input and output signals. Since this part can be done in the code, just click OK to complete the creation of the Verilog file.

![](images/image-88.png)

3) Code: Here we implement a simple function in the code. Every 100 counts (0-99) of the FPGA chip's internal counter time\_count, the result register toggles once (from 1 to 0, or from 0 to 1).  **The program is very similar to Project 1, but for demonstration purposes, the counter's time has been shortened.**

![](images/image-89.png)

```
`timescale 1ns / 1ps
module count_module(
     input clk,
     input rst_n
);
parameter T1MS = 7'd99;
reg [7:0]time_count;
reg result;
always@(posedge clk or negedge rst_n)
     if(!rst_n)begin
        time_count<=26'd0;
        result<=1'b0;
     end
     else if(time_count>=T1MS)begin
         time_count<=26'd0;
         result<=~result;
     end
     else time_count<=time_count+1'b1;
endmodule
```

## **III. Creating the simulation file _testbench_**

1) Return to the main interface, click "Add Sources" on the left, click the "Add or create simulation sources" checkbox, and then click "Next".

![](images/image-90.png)

2) Select "Create File". In the pop-up dialog box, enter the name of the testbench (here, use "count\_tb", where "tb" is an abbreviation for "testbench"), and then click "OK".

![](images/image-91.png)

3) In the next dialog box, select OK and then select YES in the pop-up yellow box.

![](images/image-92.png)

4) At this point, you can find the count\_tb.v file that we just created in the project's simulation directory.

![](images/image-93.png)

Double-click to open count\_tb.v and then add the testbench incentive code to it.

```
`timescale 1ns / 1ps
module count_tb(

    );

reg clk_i;
reg rst_n_i;

initial begin
      clk_i = 0;
      rst_n_i = 0;
      #200;
      rst_n_i = 'b1;
  end

always #5 clk_i = ~clk_i;

count_module u_test(
    .clk(clk_i),
    .rst_n(rst_n_i)
);

endmodule
```

**Note: The syntax for testbench code differs slightly from standard logic, and most testbench code is not synthesizable.**

```
testbench content comments:

The initial module starts working from time 0 and executes only once. #200 is equivalent to a delay of 200 unit cycles (note that this is a non-compilable statement).

#200; followed by rst_n_i=1'b1; means that rst will be set from 0 to 1 after 200 units of time.

`always #5 clk_i = ~clk_i;` means that the value flips every 5 units of time, which is 10 units of time per cycle.

The simulation time unit is described at the very top of the program: `timescale 1ns / 1ps //simulation time unit/simulation time precision`

The function `count_module u_test()` is equivalent to instantiating the `count_module` program and naming it `u_test`.
```

5) After the simulation code is written, save the file.

**You can also press the green arrow to precompile and check for any errors in the code.**

## Perform simulation

1) Select "Run Behavioral simulation" to start the simulation.

![](images/image-95.png)

Note: The other options represent Run Behavior Simulation (functional simulation), Run Post-Systhesis Functional Simulation (functional simulation after synthesis), Run Post-Systhesis Timing Simulation (timing simulation after synthesis), Run Post-Implementation Functional Simulation (functional simulation after implementation/place-and-route), and Run Post-Implementation Timing Simulation (timing simulation after implementation/place-and-route). Generally, we only need to select functional simulation.

2) Next, our simulation main interface appeared.

The Scope window is designed with a hierarchical structure. When any module is selected in the Scope window, the corresponding module's signal registers will appear in the Objects window.

![](images/image-96-1024x220.png)

3) Here we right-click our instantiated u\_test module and select Add to Wave Window to add all signals under u\_test to the observation window.

![](images/image-97.png)

This will allow the observation window to display the signals and registers we need.

![](images/image-98.png)

4) Since the signal above is newly added, we need to rerun the simulation and then click Run all (if we don't rerun, the newly added signal line will not have a waveform).

![](images/image-100.png)

Use your mouse to zoom out and drag the waveform to the left back to the beginning to see...

![](images/image-101.png)

Our simulation has started working normally, and we can see that rst\_n starts to go high from low at 200ns, which is the same as our setting, while clk\_i continues to work with a period of 10ns.

![](images/image-102.png)

Expand the waveform, right-click the time\_count counter, and in Radix, change our data format to unsigned decimal.

![](images/image-103-1024x521.png)

We can observe that our counter starts incrementing from 0 to 1 from the second rising edge after the reset signal goes high, and increments once with each rising edge.

![](images/image-104-1024x213.png)

After the counter increments to 99, on the next rising edge, the counter changes from 99 to 0, and the result signal toggles once.

![](images/image-105.png)

Zooming out the waveform reveals that the result register is oscillating between 0 and 1 at 1µs intervals (100 x 10ns, since the counter counts 0-99), with a period of 2µs.

![](images/image-106.png)

Of course, we can also right-click on our time\_count counter and select Waveform Style -> Analog to display the analog waveform (such as a sine wave or triangle wave) corresponding to the value.

![](images/image-107.png)

Because the count ranges from 0 to 99 and then back to 0, the shape of the wave looks somewhat like a triangular wave, as shown in the image below.

![](images/image-108.png)

**The above is a simple introduction to the built-in simulation functions of Vivado. Of course, Vivado's simulation capabilities extend far beyond what I've described, and you'll need to explore them on your own. I won't go into detail here.**

-   **Download the complete project for this article: [04\_PL\_SIMULATION\_TEST](./04_PL_SIMULATION_TEST.zip)**
-   **VIVADO version: 2018.3**
-   **Applicable motherboards for this project: Smart ZYNQ (SP / SP2 / SL) (Not applicable to Smart ZYNQ Standard Edition)**
