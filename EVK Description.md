# EVK Module Description

## Overview 

This section is dedicates to understanding the basics of how the EVK/M10 GNSS module transmits data to the controller, as well as give an insight into the `NMEA` data specification/protocol.

## NMEA Specification
The way that the EVK module packages and transmits the data is by formatting it into the either the NEMEA or UBX format. Since the module allows you to use either through configuration, this driver works with the NMEA format.

In short, the NMEA format specifies that a message is a comma separated package appended with extra data, more specifically:

[![](./imgs/nmea_format.png)](https://content.u-blox.com/sites/default/files/u-blox-M10-SPG-5.10_InterfaceDescription_UBX-21035062.pdf)

Breaking down theses files down we have:

- **Start Character**: The `$` character used to specify that a new message is starting.
- **Address Field**: In the code we called it "Caller ID" but in reality it is made up of 2 different information:
    - *Talker Identifier*: Specifies the constellation that generated the message, can be one of the following 

    <div align="center">

    |GNSS Constellation| Abbreviation | 
    |------------------|--------------|
    |GPS               | GP           |
    |SBAS              | GP           |
    |GLONASS           | GL           |
    |Galileo           | GA           |
    |BeiDou            | GB           |
    |NavIC             | GI           |
    |GZSS              | GQ           |

    </div>

    - *Sentence Formatter*: The unique code that specifies the type of message that follows. A complete list of 
    messages are available in the [u-blox's Interface Description](https://content.u-blox.com/sites/default/files/u-blox-M10-SPG-5.10_InterfaceDescription_UBX-21035062.pdf), section 2.6 `NMEA messages overview`.

- **Data Fields (payload)**: This is where the content of the message lies. The fields is comma separated, with the possibility of having null fields, *i.e* just two commas one after the other, such as `132.3,W,,`. 
Every message has a different order and number of fields, which are specified in the [interface's description document](https://content.u-blox.com/sites/default/files/u-blox-M10-SPG-5.10_InterfaceDescription_UBX-21035062.pdf).

- **Checksum Field**: Value used to check transmission integrity.

- **End Sequence**: Signifies the end of the message, composed of `\r\n` space characters.

## I2C Interface

In contrast to most simple embedded sensors, the M10 has a `streaming buffer`, *i.e* the NMEA messages are put in a 
4kByte buffer at the rate each message was configured, and the user has to read it fast enough as to not fill such buffer.  
If the buffer is filled, the "stream" to the buffer stops and the messages are lost. 

Furthermore, if the buffer is not read every 1.5 seconds,  a timeout happens and the stream of any messages with rate faster than that is halted, although this timeout can be extended 
by setting the `CFG-I2C-EXTENDEDTIMEOUT` configuration.

All information available to the I2C interface is in the following register layout:
![](./imgs/register_layout.png)

To read the stream buffer:

-  First the user needs to check the number of bytes are available to read. Such information is divided into 2 registers: `0xFD`, which holds the most significant byte of the number, and `0xFE`, which hold the least significa byte.
- Read the `n` bytes available from the data stream register, with `0xFF` address.

In the next section we will go into more detail on some caveats regarding reading the stream buffer, specially in micro-controllers with limited memory and the concept called `message slicing`, and how to work around it.