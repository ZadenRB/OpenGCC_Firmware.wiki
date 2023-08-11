# Overview
Joybus is the protocol is used by the N64, Game Boy Advance, and GameCube to communicate with controllers. This page focuses on Joybus as it relates to GameCube controllers, but be sure to check out [Additional Reading](#additional-reading) below for more info on N64 and Game Boy Advance.

# Hardware
Joybus operates over a single 3.3V bi-directional open-collector data line. This means the data line is at 3.3V normally, and the console or controller pulls it down to 0V, then releases it to 3.3V as needed to transmit data. Each bit begins with the data line pulled low, and when the line is released determines if the bit is a 0 or a 1. For a 0, the line is held low for 75% of the bit, and let high for the final 25%. For a 1, the line is held low for 25% of the bit, and let high for the final 75%. Additionally, the "stop bit" sent by the controller to indicate the end of the transfer is low for 50%, and high for the final 50% of the bit. The controller stop bit is low for 33%, and high for 66%.

You'll notice I've been describing these high and low states in terms of percentages. This is because bit-lengths vary - 0s and 1s sent by the console last 5us (5 millionths of a second) each, while the console stop bit is only 3us. All bits sent by the controller are 4us in length. Even this isn't quite accurate, as though modern controller adapters will send bits that are precisely 5us in length, real consoles (and to a lesser extent, OEM controllers) aren't as accurate with their timing. I haven't conducted thorough data collection on this, but my Wii's bits are often more like 4.3us each. This is another reason for the percentage descriptions above. In practice, it's best to leave some buffer, and consider a bit high or low based on it's value somewhere between 1.5 to 2us after the data line is pulled low. For reference, below is the ideal shape of each bit (where each major grid line is 1us).

![Joybus Bits](https://github.com/ZadenRB/OpenGCC_Firmware/assets/20938000/fa90c910-15e5-456e-b06c-9284d4db7f81)

# Protocol

Because Joybus operates over a single data line, the console and controller cannot both transmit simultaneously. Instead, the controller sends a command, and the controller processes it and responds with the appropriate data. A generic transaction is outlined below (future diagrams will not include stop bits).



# Additional Reading

- [N64brew](https://n64brew.dev/wiki/Joybus_Protocol)
- [Simple Controllers](https://simplecontrollers.com/blogs/resources/gamecube-protocol)
- [Console Protocols](https://sites.google.com/site/consoleprotocols/home/nintendo-joy-bus-documentation?authuser=0)
- [int03](http://www.int03.co.uk/crema/hardware/gamecube/gc-control.html)