At first, you see all information in this page can be found [here](https://github.com/acmlira/pic16f628a/blob/master/PIC16F628A.pdf).

## Program Memory organization
PIC16F628A has a 13-bit program counter capable of addressing an 8K x 14 program memory space. Program memory map and stack:

![](https://imgur.com/Ldhkysg.png) 

Here we must pay attention to the addresses of the Reset vector and the Interrupt vector.

## Data Memory organization

The memory of our microcontroller is divided into 4 banks, they can be seen in the following image:

![](https://imgur.com/dgXCaJz.png) 

Some registers can be observed, they will be detailed here.

