Welcome to the PMODGPS wiki!

![](https://github.com/JasonMur/PMODGPS/blob/master/pmodgps-0.png)

This is a work in progress.  I have created a very simple VHDL project to read data from the GPS via it's on board UART and and the Raspberry Pi I2C Interface via a FIFO.  The design is purposely fixed at 9.6Kbaud, no CTS/RTS Ctrl and no parity checking, 8 bits and 1 stop bit.

The Python script prints data read from the I2C interface.  Details of the commands and status messages from the PMOD GPS Interface are here.

