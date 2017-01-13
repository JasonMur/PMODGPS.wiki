Welcome to the PMODGPS wiki!

This project uses the PMODGPS interface from [Digilent](http://store.digilentinc.com/)
![](https://github.com/JasonMur/PMODGPS/blob/master/pmodgps-0.png)
It is very much a work in progress.  I have created a very simple VHDL project to read data from the GPS via it's on board UART and and the Raspberry Pi I2C Interface via a FIFO.  The UART design is purposely fixed at 9.6Kbaud, no CTS/RTS Ctrl and no parity checking, 8 bits and 1 stop bit.  So I don't expect it to win any design awards.

The Python script prints data read from the I2C interface - again it's a hastily knocked up script but it works!

Details of the commands and status messages from the PMOD GPS Interface are here.
https://github.com/JasonMur/PMODGPS/blob/master/globaltop-fgpmmopa6h-datasheet-v0a.pdf
