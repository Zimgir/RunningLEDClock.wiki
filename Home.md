This repository only includes the code. I might add the schematics later.

Main components:

PIC12F683 which drives the LED circle via 8 74HC595 8-bit shift registers.

PIC16F690 drives the 7 segment display via transistor multiplexing.

DS1307 real time clock keeps the time and gives the pulse to drive the LED circle.

PIC16F690 has an I2C interface to the DS1307 RTC from which it reads the time and outputs it to the segment display.

Before I got into electronics I saw a very similar clock in an office and I told myself that I would like to have the knowledge and skills to design build something like that by myself from scratch. I'm happy I was able to achieve this small goal in this fun project.

![](https://github.com/Zimgir/RunningLEDClock/blob/master/Running_LED_clock.gif?raw=true)