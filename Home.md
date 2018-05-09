Abstract

The goal of this project is data acquisition from projection welding machine and
logging the data to CSV sheets. SunROM FTDI connector along with RS232
cable is used to interface the welding machine and computer. A .NET application
can use methods that perform the encoding and decoding automatically.
GUI designed in Csharp is used for displaying the acquired data and to log the
data into CSV sheet. The log files can be then viewed as per requirement. An
application-specific protocol can define the contents of the data being transmitted
and might also specify lower-level parameters such bit rate and number
of data bits. This project may serve as data monitoring system for the projection
welding machine. BBUSB(Bread Board USB) provides a virtual COM
port to the Artech designed board. This application logs the following fields:
Weld Counter, Set Voltage, L-Bank Voltage, R-Bank Voltage, Weld Current
Low Limit, Peak Time, RMS Current, Half Peak Time and Weld Status