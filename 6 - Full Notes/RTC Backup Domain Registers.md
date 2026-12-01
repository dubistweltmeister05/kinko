[[Rhygen Firmware]]
[[Twitter Posting]]

There is a part in every modern Micro-controller that's worth using, called a RTC - a.k.a, a Real Time Clock. In an ST microcontroller, this is an independent BCD timer/counter. Like a real clock, it  provides a way to keep the time-of-day for the MCU. Once we set the time from any reference input (a network interface, or a hard-coded day/data/time in the codebase while flashing the MCU firmware) it will accurately keep the track of time - as long as the RTC unit of the MCU has power to it. 

This also means that it usually survives re-flashes, main MCU power failures and even MCU hardfaults - given that it's got a source of power attached to it that stays intact (usually, a coin cell). 

Now, in STM chips, the RTC saves it's data into something called Backup Domain. According to google, it is an isolated, ultra-low-power hardware section designed to keep critical functions running when the main power supply is turned off or drops out. The backup domain also has registers that you can store data that you deem to be critical. These registers are integrated into the RTC chips, and are write protected as well. You need to "Unlock" the backup domain before you can access these, and that's usually done via writing to a specific bit of an MCU register.

In the boards that I have worked on, there's about 20 of these, all 32 bits in size.  So - think passwords for connecting to a server, or any whitelists that I need to maintain, or anything that's sort of sensitive and needs to survive a power cycle, gets stored right onto the RTC's backup domain registers!

Keep in mind tho - this isn't completely non-volatile storage. Because if someone yanks the damn coin cell - say goodbye to your data, lol. Rather, this is "persistent" storage, enough to ensure that your data shall survive field malfunctions and glitches. 

A good counter would be - "why not store these sensitive pieces of info into the flash storage?". That's because of sector based addressing of flash chips. That issue is a whole another post, but the crux is that to store a few byte of data, you'll have to isolate an entire SECTOR of a minimum 16KB in these ST MCUs, which is not the best design IMO. Of course, if you need that data to be absolutely safe and secure - you got no other choice but to reserve that sector. 

 The RTC Backup domain registers, simply offer a design alternative! 
 
---
There is a peripheral in almost every modern microcontroller worth using called the RTC (Real-Time Clock).

In STM32 MCUs, the RTC is an independent calendar and timekeeping peripheral. It maintains the time and date, typically in BCD format, once initialized with a reference time. That reference could come from an external source like a network interface, a GPS module, or even a hardcoded date and time during firmware initialization.

As long as the RTC's clock source and power supply remain intact, it can continue keeping time even when the main MCU is powered down. This is typically achieved using a backup power source, such as a coin cell battery.

But there's something else interesting about STM32 MCUs: the Backup Domain also contains Backup Registers.

Depending on the STM32 family, you might have around 20 or more 32-bit backup registers available. These registers can be read from and written to, and their contents can persist across resets and power cycles, as long as the backup domain remains powered.

This makes them a surprisingly useful place to store small pieces of state that you want your firmware to retain across reboots without having to write to Flash or EEPROM.

Think persistent flags, boot state, calibration metadata, counters, or small configuration values that need to survive a reset.

Just remember that these registers aren't secure storage. If you're storing credentials or other sensitive data, persistence alone isn't enough to protect them.