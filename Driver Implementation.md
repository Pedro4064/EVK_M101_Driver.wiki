# Driver Implementation

## Overview 

The general execution flow of how the EVK-M10 driver reads the GNSS data is described by the following diagram:

<div align="center">

![](./imgs/overall_fluxogram.png)

</div>

- *Module Communication Stage*: The first thing the driver does is read the stream buffer through I2C.
- *Local Parsing Stage*: After reding the stream buffer and copying the data to a local, stack allocated, array, the driver enters the "Local Parsing Stage". 
    - The parsing follows a delegator architecture, that is, it identifies what message is currently being parsed by its `caller id` (which is just the address field from the NMEA specification), and then delegates the parsing to a pre-mapped $^1$ function.  If, however, no parsing function was specified for that type of message, it shall be discarded.
    - If the local copy of the buffer was fully parsed, the next time the user requests to read the module's data it shall return to the *module comm stage*.
    - If the local copy of the buffer still has unparsed data, go back to the first stages of local parsing.

> [!NOTE]
> $^1$ How exactly the type of NMEA message (Talker Identifier + Sentence Formatter) is mapped to a parser
> function will be described in more detail in later sections.

## Code Organization

The driver is divided as follows:

<div align="center">

![](./imgs/driver_organization.png)

</div>

## Parsing Delegation

## Handling Message Slicing - Parser States