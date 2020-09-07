# Welcome to the Stm8Development wiki!

### Hardware used: 
* Stm8s103f3 development board 
* TM1637 display module
* St-Link V2

### Hardware Connections
* Stm8 PortA Pin1 (PA1) to TM1637 Clk
* Stm8 PortA Pin2 (PA2) to TM1637 DIO
* Stm8 PortB Pin5 (PB5) to Test Led

### Development Software environment used: 
* Ubuntu Linux
* vi(m) text editor
* Gnu Make
* SDCC compiler
* stm flash 

### Downloads
* SDCC Compiler [here](https://sourceforge.net/projects/sdcc/files/sdcc-linux-x86/3.6.0/)
* Stm8flash [here](https://github.com/vdudouyt/stm8flash)



The project is developed using Ubuntu Linux Command line and SDCC compiler.
Clone the git project, goto Directory - DisplayAlphaNum.

Execute `make`. 
Then connect the Stm8 development board using ST-Link V2 and execute `make flash`. 

DISCLAIMER: 
The code is an example to demonstrate development of STM8 on linux, with sole moto of learning and knowledge sharing.
The project uses (all/part-of) STM8 Library source code and header files, as is provided and licensed by the STMicroElectronics, 
which can be downloaded from [STM8S/A Standard Peripheral Library](https://www.st.com/en/embedded-software/stsw-stm8069.html)
If that code violates any copyright, corrective measures will be taken once brought to notice.

View video displaying numbers and alphabets in sequence on Position 0 Seven segment display [here](https://www.instagram.com/p/CE1jl9kD_iH/?igshid=vwolb06dt7i4)



   


