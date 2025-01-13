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

In some cases, however, the message might be cut due to buffer size limitations (called message slicing), and for those cases the execution path changes a bit from the described above, and it is explained better in the next sections, namely in the [Handling Message Slicing - Parser States](#handling-message-slicing---parser-states) sections.

> [!NOTE]
> $^1$ How exactly the type of NMEA message (Talker Identifier + Sentence Formatter) is mapped to a parser
> function will be described in more detail in later sections.

## Code Organization

The driver is divided as follows:

<div align="center">

![](./imgs/driver_organization.png)

</div>

Where the `NmeaParser` is a module that has useful functions for parsing raw nmea character arrays to Nmea objects, while the `M10GnssDriver` is responsible for the communication through $I^2C$ and keeping track of the current parsing state even through message slicing.

## Parsing Delegation

The main idea of the driver is to be as modular as possible, and to do so all parsing is made by dedicated functions, and every parsing function is linked to a specific address field from the NMEA specification. 

As we discussed in the `Driver Implementation` page, the address field is made of two different key information: 

- `Talker Identifier`: Which  specifies the satelite constellation.
- `Sentence Formatter`: Which specifies the message that follows.

And since the idea of the module is to embrace most use cases, the mapping between the parsing function and the address field is made using a structure similar to a `lookup table` with **Wild Cards**. 

The wildcard is represented as `*` (like in most regex and unix systems) and can be present in both the taker identifier as well as in the sentence formatter portion of the address field, in any number.

One example is:

```c
nmea_message_parsing_table_entry nmea_message_parsing_table[NUM_PARSING_TABLE_ENTRIES] = {

                                                                {
                                                                    .message_origin = "GNRMC",
                                                                    .parser_function = M10GnssDriverRmcParser
                                                                },
                                                                {
                                                                    .message_origin = "**GSV",
                                                                    .parser_function = M10GnssDriverGsvParser
                                                                }
                                                            };
    
```

In this example, the `M10GnssDriverRmcParser` parsing function is called if and only if the message is of type `GNRMC`. On the other hand, the `M10GnssDriverGsvParser` function is called whenever a message is of type `GSV`, regardless of the constellation of origin.

### New Parsing Functions

To add a parsing function, all you need to do is create a function that returns nothing (`void`) and accepts as input a pointer to an `nmea_caller_id` (which is just an alias `typedef unsigned char nmea_caller_id[6]`) and add it to the lookup table `nmea_message_parsing_table` on the `m10gnss_driver.c` file (line 55).

It is important, however, to create a function that handles message slicing correctly, for examples of how to do it and the available mechanisms from the `NmeaParser` library, see the `M10GnssDriverRmcParser` implementation.




## Handling Message Slicing - Parser States

### Brief Overview of `NmeaParser`

Before getting into the artifacts that make message slicing handling possible, it is first important to have a general idea of how the NmeaParser works.

NmeaParser is a library (`nmea_parser.c`) that has tools to help parsing the raw stream buffer into different data formats, such as utc data-time format, float, int, etc. Before using those tools, however, the most basic thing that the parser does is get each message field (which is comma separated, as per the NMEA standard), one at a time through the `NmeaGetNextFieldRaw` function.

It is possible, however, that a message field is not completely contained in in the local buffer (due to message slicing), and because of it the `NmeaGetNextFieldRaw` handles context switching and informs the user when that happens through the `nmea_raw_field_status` (enum that indicates the state of the parsing of the field) in the `nmea_raw_field_metadata` returned. When that happens, the `nmea_raw_field_status` assumes the `PARSING_EN_ROUTE` value, indicating to the user that they need to read the stream buffer before continuing.

