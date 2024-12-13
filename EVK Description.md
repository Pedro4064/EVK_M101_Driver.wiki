# EVK Module Description

## Overview 

This section is dedicates to understanding the basics of how the EVK/M10 GNSS module transmits data to the controller, as well as give an insight into the `NMEA` data specification/protocol.

## NMEA Protocol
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

    - 