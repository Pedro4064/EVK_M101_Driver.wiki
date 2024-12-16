# Interfacing Over $I^2C$

As state previously, the communication between the M10 GNSS module and any micro-controller by I2C is made through a "stream buffer", which has a limit of 4KBytes before filling. 

In most micro-controllers, however, the amount of available memory is not enough to pre-allocate sufficient memory and read the whole stream buffer in the worst case scenario (the whole 4KBytes), and so the user pre-allocates a pre-determine amount of data that they see fit for the number and rate of messages. 

If there is a momentary loss of connection, however, causing more messages to be put in the buffer, the pre-allocated space may not be enough, resulting in reading just part of the available data in the buffer, like illustrated bellow:

![](./imgs/buffer_example.png)

When this happens, something called "**message slicing**" may occur. In a nutshell, message slicing is when a message is not read in its entirely due to the user reading just part of the available data rather than the whole:

![](./imgs/message_slicing.png)

Because of this, the whole driver is built around the idea that the end of the buffer may be reached in the middle of parsing a message, and that after reading the stream buffer again the parsing needs to resume. How this "context preservation" is achieved is further explained in the next section. 