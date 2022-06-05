# Advanced circuit elements
To create advanced circuit elements, we need to give board as input. We create necessary gates on this board, and add our pins from self.input_dict.
We connect our pins with gates and output pins on the board according to such schemes:

## Half adder
A half adder is a type of adder, an electronic circuit that performs the addition of numbers. The half adder is able to add two single binary digits and provide the output plus a carry value. It has two inputs, called A and B, and two outputs S (sum) and C (carry). The common representation uses a XOR logic gate and an AND logic gate.

### Half adder truth table:

![](https://static.javatpoint.com/tutorial/digital-electronics/images/half-adder2.png)
### Visual representation:
![image](https://user-images.githubusercontent.com/92806105/172046290-d4d3e6bf-f3dc-4562-bb76-a09812006a2d.png)

## Full Adder
Full Adder is the adder which adds three inputs and produces two outputs. The first two inputs are A and B and the third input is an input carry as C-IN. The output carry is designated as C-OUT and the normal output is designated as S which is SUM.
A full adder logic is designed in such a manner that can take eight inputs together to create a byte-wide adder and cascade the carry bit from one adder to the another.

### Full Adder truth table:

![](https://static.javatpoint.com/tutorial/digital-electronics/images/full-adder2.png)

### We implemented the Full Adder with the help of two Half adders, as in the scheme below:

![](https://media.geeksforgeeks.org/wp-content/uploads/4-34.png)

## 3 to 8 Decoder
Decoder is a multiple-input, multiple-output combinational logic circuit. It converts the n-bit data inputs into the coded 2n outputs. It decodes the information hidden by the encoder (the overview of which can be found further down this documentation).
### Decoder truth table:

![](https://i0.wp.com/www.electroniclinic.com/wp-content/uploads/2020/05/3-to-8-decoder-truth-table.png?resize=504%2C360&ssl=1)

### Visual representation:

![](https://static.javatpoint.com/tutorial/coa/images/decoders.png)

## Multiplexer
A multiplexer, also known as a data selector, is a device that selects between several analog or digital input signals and forwards the selected input to a single output line. The selection is directed by a separate set of digital inputs known as select lines.
### Truth table:
![](https://static.javatpoint.com/tutorial/digital-electronics/images/multiplexer5.png)

### Visual representation:
![](http://img.f-alpha.net/electronics/digital_electronics/multiplexer/circuit_diagram_4-to-1_multiplexer.gif)


## Half Substractor:
The half subtractor is also a building block for subtracting two binary numbers. It has two inputs and two outputs. This circuit is used to subtract two single bit binary numbers A and B. The 'diff' and 'borrow' are two output states of the half subtractor.

### Half Substractor truth table:
![](https://static.javatpoint.com/tutorial/digital-electronics/images/half-subtractor2.png)
### Visual representation:
![](https://media.springernature.com/full/springer-static/image/art%3A10.1007%2Fs11082-019-1978-6/MediaObjects/11082_2019_1978_Fig1_HTML.png)


## Substractor:

The Half Subtractor is used to subtract only two numbers. To overcome this problem, a full subtractor was designed. The full subtractor is used to subtract three 1-bit numbers A, B, and C, which are minuend, subtrahend, and borrow, respectively. The full subtractor has three input states and two output states i.e., diff and borrow.

### Subsractor truth table:
![](https://static.javatpoint.com/tutorial/digital-electronics/images/full-subtractor2.png)

### Visual representation:
![](https://www.electrically4u.com/wp-content/uploads/2020/07/image-23.png)

## Encoder:
The combinational circuits that change the binary information into N output lines are known as Encoders. The binary information is passed in the form of 2N input lines. The output lines define the N-bit code for the binary information. In simple words, the Encoder performs the reverse operation of the Decoder. At a time, only one input line is activated for simplicity. The produced N-bit output code is equivalent to the binary information.
In 4-input lines, one input-line is set to true at a time to get the respective binary code in the output side. That’s why we used priority encoder. You can pass a lot of True input-lines, and still get a respective result. 
### Encoder 4-to-2 bit truth table:
![](https://media.geeksforgeeks.org/wp-content/uploads/truth-table-priority-encoder.jpg)
Here, the input, Y3 has the highest priority, whereas the input, Y0 has the lowest priority. In this case, even if more than one input is ‘1’ at the same time, the output will be the (binary) code corresponding to the input, which is having higher priority.

### Visual representation:
![](https://coderlessons.com/wp-content/uploads/2019/07/priority_encoder.jpg)

## Encoder 8-to-3 bit(same realisation):
### The truth table:
![](https://i.stack.imgur.com/Vn9AV.png)
### Visual representation:
![photo_2022-06-05_14-00-07](https://user-images.githubusercontent.com/92806105/172047438-6b4237f5-5c54-4014-b170-03f36be05e21.jpg)


## Shifter:
Shifting is moving a bit pattern to the left or right. The following figures show a left and a right shift operation:

![shift-op](https://user-images.githubusercontent.com/92806105/172047565-19d04272-3727-4aca-904c-9bdc2ae37ba8.gif)

### Visual Representation:
![](http://www.mathcs.emory.edu/~jallen/Courses/355/Syllabus/1-circuits/shifter.gif)

There are 2 classes in our realization(ShiftLeft and ShiftRight), but they are constructed according to this scheme. Control is equal to 0 if we want to shift left, and control is equal to 1 if we want to shift right.

## 1-bit ALU:
The digital function that implements the micro-operations on the information stored in registers is commonly. called an Arithmetic Logic Unit (ALU). The ALU receives the information from the registers and performs a given. operation as specifies by the control.
The output depends on Multiplexer.

00 - Addition

01 - Substraction

10 - AND

11 - NOT

They are the two last inputs.

Also there are carry in and carry out which are third and fourth inputs. We need them from addition and substraction. It better to write them as zero and zero as we do not have carry in and borrow in at the beginning of the operation.

![photo_2022-06-05_19-11-22](https://user-images.githubusercontent.com/92806105/172059933-c6bd65c7-811a-41f2-b9c0-aee32787c468.jpg)


## 4-bit ALU:

![photo_2022-06-05_14-07-46](https://user-images.githubusercontent.com/92806105/172047662-47e70975-6d64-45a4-876b-bce0dd9b8d83.jpg)