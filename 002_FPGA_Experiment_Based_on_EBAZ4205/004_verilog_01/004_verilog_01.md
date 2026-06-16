# Verilog Quick Start Notes

> ## Summary
> This article is a compilation of my Verilog quick start notes, which draws on Xia Yuwen's "Verilog Digital System Design Tutorial ," my own understanding of Verilog, and other online resources on Verilog.

---
This article is a compilation of my Verilog quick start notes, **which draws on Xia Yuwen's "Verilog Digital System Design Tutorial** ," my own understanding of Verilog, and other online resources on Verilog.

Because these notes are relatively simple, and Verilog itself is quite extensive, coupled with my own limitations, they are only intended for those without a Verilog background to quickly understand the concepts. For in-depth and systematic learning of Verilog, it is still recommended to consult a complete Verilog book for the best approach.

Furthermore, although Verilog is very similar to C in many ways, it's crucial to remember that **Verilog is a hardware description language. Distinguish it from software programming languages, because every piece of logic you write will ultimately correspond to actual hardware resources.**

Although the information is written in a basic style, it still took quite a few days to compile. If you have any questions, please leave a message at the bottom of the website. I will reply when I see it and will compile more detailed Verilog module examples later when I have the time.

## **Module Structure**

The basic unit of Verilog design is the module, also known as a block. A module consists of two parts: one part describes the interface, and the other part describes the logical function (the logical function is the function of the module, i.e. how the input affects the output).

```
1 module and_block(
2 input A,
3 input B,
4 output Y
5);
6
7. Assign Y = A & B;
8
9 endmodule
```

The above describes a complete module of AND gates; we will focus on the code structure.

-   **A module begins with \`module\` and ends with \`endmodule\`.**
-   **The module name is followed by "module"** , which is "and\_block" in this case (the name can be changed according to the designed functions).
-   **The parentheses in the module declaration contain port signals, where input represents input signals, output represents output signals, and inout represents bidirectional input/output ports** . Each signal is separated by a comma (",""), and the last signal is left unmarked.
-   **The logical function part of the module (the function of the module, i.e. how the input affects the output, here Y = A & B)**
-   **A semicolon ";" must be added after the closing parenthesis of a module declaration.**

The code above is very simple; its actual function is to output the result of y as the AND operation of the inputs a and b, which is equivalent to the AND gate function shown in the diagram below.

![](verilog-quick-start/image-92.png)

In fact, there are multiple ways to declare a module. Taking the code above as an example, the declaration can be in the following two forms.

```
1 module and_block(
2 input A,
3 input B,
4 output Y
5);
```

```
1 module and_block(A,B,Y);

2 input A ;
3 input B ;
4 output Y;
```

Both methods are acceptable; the difference lies in whether to define the port type during the declaration process or to declare the available signals first and then describe the port type later.

**Note that the A, B, and Y signals mentioned above are all 1-bit. In most applications, the input and output signals are more than 1 bit. In that case, the interface type should be defined as follows.**

```
input  [信号位宽-1:0]端口名;  输入口
output [信号位宽-1:0]端口名;  输出口
inout  [信号位宽-1:0]端口名;  输入/输出口

举个例子
input [2-1:0]A;  就是定义了一个2个bit位宽的 输入信号A
备注(没有说明reg 或者 wire类型的时候， input output 默认定义的A都是 wire类型的)
```

## Data type constants

**1\. Number type**

In Verilog HDL, integer constants can be represented in the following four ways.

-   binary b or B
-   Decimal d or D
-   hexadecimal h or H
-   Octal o or O

**Numbers are generally represented in the format of <bit width><base><number>.** Here are a few examples.

8'd128 where 8 represents an 8-bit width (followed by a single quote), d represents decimal, and 128 represents 128 in decimal.

8'b00000001 also represents 8 bits of binary 00000001 (its value is equivalent to 8'd1, which is 8 bits of decimal 1).

However, \`8'd500\` is **incorrect** because 500 corresponds to the binary representation of 111110100, which is 9 bits, exceeding the 8-bit width. The range of 8 bits is only 0-255. This is crucial to note, otherwise, overflow may occur when writing programs.

**2\. x and z values**

In digital circuits, besides 0 and 1, there are two other cases: indeterminate value and high impedance state. Here, x represents indeterminate value and z represents high impedance state. For signals that have not been initialized, they are generally in an indeterminate value x (which often occurs in simulation). High impedance state means that the signal is not driven by other signals (which can be simply understood as a floating state).

In binary, x and z represent 1 bit; in octal, they represent 3 x or z bits; and in hexadecimal, they represent 4 x or z bits.

**3\. Underscore \_**

Underscores are only used to improve code readability. When a string of numbers is long, we can use underscores to separate it.

For example, 25'd50\_000\_000 is actually equivalent to 25'd50000000, but the code is more readable.

**4\. Parameter**

This can be understood as a constant defined in the C language, where parameter parameter\_name = value.

For example, parameter a=25;

## Data type variables

**Variables** (i.e., quantities whose values can change during program execution) commonly use data types such as reg and wire.

**wire type**

**A wire can be understood as a physical connection** , meaning that as long as the input changes, the output immediately and unconditionally reflects it. It cannot store data and must be driven by a driver (such as a gate or a continuous assignment statement).

```
wire [n-1:0]数据名;    n-1代表数据的位宽是n位 ,数据名代表数据的名称 举个例子
wire [8-1:0]a ;    定义了一个8位的wire型数据，并且命名为a
如果只定义1位的wire型 就不需要定义位宽 比方说
wire b;  就代表定义了1位的wire型
```

**reg type**

**reg stands for register** . A register can only change its value when triggered. When there is no input, it can retain its original value (that is, the register can latch the current data before the next trigger).

**The difference between reg and wire** is that reg can retain the last assignment, while wire data needs to be continuously driven. Wire usually requires the assign statement to connect, while reg generally needs to be assigned in the initial and always blocks (each signal assigned in the "always" block must be defined as type reg).

```

reg的定义同wire型相似
reg[n-1:0]数据名;    n-1代表数据的位宽是n位 ,数据名代表数据的名称 举个例子
reg [8-1:0]a ;       定义了一个8位的reg型数据，并且命名为a
如果只定义1位的reg型 就不需要定义位宽 比方说
reg b;   就代表定义了1位的reg
```

**memory type**

Verilog models memory, describing RAM or ROM, by creating arrays of reg type variables. Each cell in the array is addressed using an array index. Multidimensional arrays do not exist in Verilog. (Memory data is generated by expanding the address range of reg type data.)

```
reg [n-1:0] 存储器名[m-1:0];
其中reg[n-1:0]定义了存储器中存储单元的位宽为n，而[m-1:0]则定义了又多少个这样的存储单元
备注  reg[n-1:0]a; 代表一个n位的寄存器  reg a[n-1:0]a;代表n个1位的存储器 不要弄混了
```

## Operators and expressions:

**1) Arithmetic operators (+, -, ×, /, %)**

```
The usage is similar to that in C, but it's worth noting that when performing arithmetic operations, if any operand has an undefined value x, the entire result will also be an undefined value x.

Furthermore, directly implementing multiplication and division in Verilog wastes combinational logic resources. In practical projects, FPGA DSP resources are used to replace multiplication and division, or multiplication and division of powers of 2 are replaced by bit shifting.
```

2) Bitwise operators (~, |, ^, &, ^~) are similar to those in C language.

```
~ // Inverts the bitwise operand.
& // Bitwise AND performs a bitwise AND operation on corresponding bits of two operands.
| // Bitwise OR performs a bitwise OR operation on corresponding bits of two operands.
^ // Bitwise XOR (XOR) performs a bitwise XOR operation on corresponding bits of two operands.
^~ // Bitwise XOR (XOR NOT) Performs an XOR operation on corresponding bits of two operands, followed by a NOT operation.
```

3) Logical operators (&&, ||, !) are similar to those in C language.

```
The && logical AND operation is performed when both numbers involved are true.
Only the result tells the truth.
The logical OR operation returns true if either of the two numbers being operated on is true.
The logical NOT operator (!) inverts the parameter. Unlike ~, which inverts each bit individually, ! inverts the entire value. If the number was not zero before inversion, it will be zero after inversion; if the number was zero before inversion, it will be 1 after inversion.
```

4) Relational operators (>, <, >=, <=) are similar to those used in C language.

```
There are 4 types in total
a<b
a>b
a<=b
a>=b
If the relation being evaluated is false, return 0; if the relation being evaluated is true, return 1.
If the value of an operand is undefined, the return value will also be undefined.
```

5) Equality Operators

```
== // equals
! = // Not equal to
=== // equals
! == // Not equal to

The operators == and != will also return x if the operands contain an indeterminate value x.
The comparisons performed by === and !=== also compare certain bits of the x and z operations. This means that the result is 1 only if every bit of the operand is exactly the same; otherwise, it's 0.
```

6) The shift operators (<<, >>) are similar to those in C language.

```
The left shift operator fills the lower bits with 0.
The right shift operator fills the high-order bits with 0.
```

7) Concatenation operator ({ })

```
Certain bits of two or more signals can be concatenated to form a new signal.
{a[2:1],b[5:3]} is equivalent to concatenating bits 2 to 1 of a and bits 5 to 3 of b, resulting in {a[2],a[1],b[5],b[4],b[3]}.
```

8) Conditional operator (?:)

```
The conditional operator can output different signals based on the truth value of a conditional statement.

To use the conditional operator, you need to write a logical expression before the ? operator, and then evaluate whether it is true or false. Based on the truth value of the expression, one of the two values is assigned to the output.

Output = condition? true: false;

For example, a = (c > b) ? c : b; // If c is greater than b, then a equals c; otherwise, a equals b.
```

9) Assignment operators (=, <=)

```
<= Non-blocking assignment for sequential logic
= Blocking assignment for combinational logic

Non-blocking assignment (e.g., b <= a;)
Within a statement block, the value of a variable assigned by the statement above cannot be immediately used by the statement below.
The assignment operation is completed only after the block ends, and the assigned variable value is the one obtained from the previous assignment.

Note: Non-blocking assignment <= has a completely different meaning from the less than or equal to operator. One is used for comparison, and the other is used for assignment. Do not confuse them.


Blocking assignment (e.g., b = a;)
The block ends only after the assignment statement has been executed.
The value of b changes immediately after the assignment statement is executed.
When used in sequential logic, it may produce unexpected results.
```

## block statements

(1) Sequential block: begin-end

```
The `begin` and `end` directives can be very simple or very complex. If you just want to learn how to use them, it's simple; just think of them as curly braces in a C function.

always@(posedge clk)begin
   if (a == 0) begin
      ...
   end
   else begin
      ...
   end
end
If you look closely at the simple code above, you'll notice that it's almost identical to the usage of curly braces in C. Actually, for most people, knowing this is enough.

If we want to delve deeper, this gets a bit complicated. First, we call `begin end` a sequential block because the statements within it are executed in order; that is, the next statement is executed only after the previous statement has finished. However, this is a bit different from what we actually do when writing code (most people think that the statements in `begin end` are also parallel, but don't worry, see below).
This problem has two scenarios.
1. When the `begin` and `end` statements contain combinational logic that attempts to assign values while blocking, the internal code will execute one statement at a time, i.e., execute sequentially.
2. When the `begin end` block uses non-blocking assignment with sequential logic (`<=`), all statements within the block will be executed simultaneously when the block completes, meaning they will be executed in parallel. Therefore, in non-blocking assignment, `begin end` can be considered non-sequential.


It's a bit convoluted, but for beginners, there's no need to delve too deeply into it. Just know that `begin` and `end` act as curly braces.
```

(2) Parallel blocks: fork-join. Since this statement is not synthesizable, it will not be discussed in detail here.

## Assignment statement

Verilog has three assignment methods: 1. \`assign\`, 2. \`always\`, and 3. \`initial\`.

```
assign method
The `assign` statement is a continuous assignment statement, primarily used to assign values to `wire` type variables. However, because `wire` type variables do not store values, the output immediately and unconditionally reflects any changes in the input.
For example, `assign a = b + c;` means that as soon as `b` and `c` change, `a` will also change immediately (here, `b` and `c` can be `reg` or `wire` type variables, but `a` must be of type `wire`).
```

```
always method
It is mainly used for assigning values to reg type variables. Because the always block will only be executed if certain triggering conditions are met, the data type to be assigned must be reg type, which has the function of storing data.

`always@( trigger event )` can be categorized into level-triggered and edge-triggered events based on the type of event specified in the parentheses.
Level -triggered events are typically used as combinational logic, and assignments are performed using blocking assignment (=).
Using clock edges for triggering is typically used as sequential logic, and assignment statements use non-blocking assignment (<=).

Example 1 uses combinational logic with the always module.
reg a;
reg b;
reg c;
always @(b or c)begin
   a = b + c;
end

Always conforms to level-triggered combinational logic; when b and c change, a will immediately change accordingly.
Here, always@(b or c) can also be replaced by always@(*) , meaning that whenever any input signal or level in the always module changes...

Example 2 uses the sequential logic of the always module.
reg a;
reg b;
reg c;
always @( posedge clk )begin
   a <= b + c;
end

The `posedge clk` in parentheses is for rising edge triggering. To change it to falling edge triggering, use `negedge clk`.
If there are multiple triggering conditions, separate them with `or`,   for example, `always@(posedge clk or negedge rstn)`.
The `always` parameter conforms to edge-triggered timing logic, and the trigger condition becomes the rising edge of the clock. Whenever the clock shows a rising edge, the statements within the module are executed once.
1. Because 'a' only changes when the clock strikes, the data of 'a' is latched for one clock cycle (clk) each time.
2. `a<=b+c;` The assignment will only be made after the module has finished executing. If there are multiple assignment statements within the `always` module, all assignment statements will be updated simultaneously.
3. Before the rising edge occurs, no matter how b and c change, it will not affect a (this is different from level triggering).

Notes on using the always module
1. Do not mix blocking assignments and non-blocking assignments within the same always block.
2. Do not assign a value to the same variable in two or more always blocks (because the various always blocks run in parallel, assigning a value to the same variable will cause a conflict).
```

```
initial method
The code block is executed only once at the very beginning of the system's runtime. Once all the statements in the initial block have been executed, the execution of the initial block ends.
Most formal tutorials describe the `initial` syntax, stating that it's used to initialize register variable types at the beginning of a simulation, and therefore theoretically is non-synthesizable.
However, in actual use, the compilers of various chip manufacturers can synthesize the `initial` statement to assign initial values to register variables.

For example
reg [1:0]dat;
initial begin
    dat = 2'd2;
end

The above program can actually be compiled and synthesized in the compiler and then downloaded to the chip to work.
This way, after the system powers on, `dat` is assigned the value 2. Using `initial` to initialize registers is quite common.
I don't know why various tutorials claim it's unsynthesizable, but no book is as authoritative as conclusions drawn from practice, right?
```

## Conditional statements

Conditional statements include if else and case.

```
if else
Its usage is very similar to that of the C language.

There are three ways to use it.

1.
if (expression) executes the statement

2.
if(expression1) execute statement1
else execute statement 2

3.
If (expression 1) execute statement 1
else (expression2) executes statement2
...
else (expression n-1) executes statement n-1
else execute statement n

If the expression evaluates to true, the corresponding statement is executed.


A few things to note
1. Conditional statements must be used within a procedural block using either `always` or `initial`.
2. If the expression result is 0, both x and z are treated as false.
3. In C, `if(0<A<5)` cannot be written directly in Verilog; it must be written as `if((0<A)&&(A<5))`.
4. If-else statements have clear priority, while case statements are parallel and have no priority.
5. Remember to add an else statement to the if statement to avoid generating unwanted latches.
```

```
case
The `CASE` statement is a multi-branch selection statement, similar to the multi-level `IF ELSE` statement. However, the logic generated by `IF ELSE` is more complex, so the `CASE` statement is more suitable when the result requires multiple branch selections.

case(expression)
  Branch expression: Execution statement
  default: Execution statement
endcase

A simple case example:
reg[2:0]rega;
reg[2:0]result;

always@(posedge clk)begin
    case (rega)
       3'd0: result<=3'd7;
       3'd1: result<=3'd6;
       3'd2: result<=3'd5;
       default: result <= 3'd0;
    endcase
end


The code is easy to understand. If the current value of rega is 3'd0, then the value of result is selected as 3'd7. If the value of rega is not 3'd0, 3'd1, or 3'd2, then the result=3'd0 in default is executed.
Because posedge clk is introduced here, this is a sequential logic circuit, and all results are latched for one cycle of output.


1. The expression within the parentheses in the `case` statement is the control expression; the expressions for the branching terms below are the branching expressions.
2. When the control expression and the branch expression have the same value, the statement following the corresponding branch expression is executed. If none of the branch expressions match the control expression, the statement following the default expression is executed.
3. A case statement is allowed to have only one default option.
4. Branch execution statements can be grouped using `begin` and `end`, allowing multiple statements to be executed at once within a single branch.

Precautions
1. The branch expression for each branch item must be different from the others; otherwise, problems will occur.
2. After executing the statements in a certain branch, the code exits the case structure, terminating the execution of other case statements.
3. The bit widths of the expressions in a case statement must be equal.
4. Furthermore, not using the `default` statement can easily cause the system to automatically generate unexpected latches.

As in the previous example, if the default is removed, the value of result will be retained when rega is 3'd3, 3'd4, 3'5, etc., which, when synthesized into a circuit, generates an additional latch.
case (rega)
   3'd0: result<=3'd7;
   3'd1: result<=3'd6;
   3'd2: result<=3'd5;
endcase

To avoid generating latches, the best approach is to add an else clause to all if statements and a default clause to all case statements.
```

## **Module instantiation**

```
Module instantiation, or module instantiation, is similar to function calls in C language (note that it cannot be completely understood as module calls, because module instantiation actually generates the corresponding logic. For example, if the same module is instantiated 3 times, then 3 identical logic circuits of the same module are actually generated inside the FPGA, so it is called module instantiation, or simply instantiation).

Modules can be instantiated in other modules, and these instantiated modules can connect to the upper-level modules via ports.

Module instantiation is virtually essential in Verilog's top-down framework development.
```

For example

```
For ease of understanding, this design uses two modules, which respectively employ the simplest bitwise OR and bitwise NOT functions.

The Bit_AND module has a simple function; its core logic is to assign C = A & B, which is equivalent to the bitwise AND operation of A and B.

module Bit_AND(
  input [7:0]A,
  input [7:0]B,
  output [7:0]C
);
  assign C = A & B;
endmodule

The Bit_OR module has a simple function; its core logic is to assign C = A | B, which is equivalent to the bitwise OR of A and B.
module Bit_OR(
  input [7:0]A,
  input [7:0]B,
  output [7:0]C
);
  assign C = A | B;
endmodule


Next, the top-level module instantiates the two modules respectively, adds the instantiation results together, and outputs them as the output signal.
module TOP_module(
  input [7:0]A_top,
  input [7:0]B_top,
  output [7:0]C_top
);

wire [7:0] C_U1;
Bit_AND U1(
  .A (A_top),
  .B (B_top),
  .C (C_U1)
);

wire [7:0] C_U2;
Bit_OR U2(
  .A (A_top),
  .B (B_top),
  .C (C_U2)
);
assign C_top = C_U1 + C_U2;

endmodule
```

This is the RTL diagram generated based on the above logic. As can be seen from the diagram, TOP\_MODULE instantiates a Bit\_AND module (instance name U1) and a Bit\_OR module (instance name U2), and the sum of the outputs of the two modules is the output signal C\_top of the entire top-level module TOP\_MODULE.

![](verilog-quick-start/image-1024x424.png)

```
Bit_AND U1(
  .A (A_top),
  .B (B_top),
  .C (C_U1)
);

This line is the instantiation of Bit_AND in the example above.
Where Bit_AND is the module to be instantiated, and U1 is the name of the instantiated Bit_AND instance.
The dot (.) indicates the module port name. The next set of parentheses () specifies the signals connected to this port.
```

The above is a simple summary of Verilog syntax notes. The notes are quite basic and are intended to help you quickly grasp the basics of Verilog and understand other people's code. There are no shortcuts to learning Verilog; only through continuous hands-on practice and overcoming challenges can you truly understand its intricacies.

Furthermore, this article only introduces some commonly used Verilog syntax. For a more in-depth and systematic study of Verilog, it is recommended to consult a complete Verilog book for the best approach.

Furthermore, although Verilog is very similar to C in many ways, it's crucial to remember that **Verilog is a hardware description language. Distinguish it from software programming languages, because every piece of logic you write will ultimately correspond to actual hardware resources.**

The information is written in a rather basic style. If you have any questions, please leave a message at the bottom of the website, and we will reply when we see it.

