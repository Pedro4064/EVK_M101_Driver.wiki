# EVK M101 Driver Wiki

## Introduction

This wiki is the home of a more detailed explanation of the implemented uBlox EVK-M101 GNSS module driver. 

It will focus on the driver's architecture and serve as a base to anyone that wishes to contribute and/or expand the current implementation.

First we will go into detail on how the EVK-M101 interfaces through I2C, to give a rationale behind some design and implementation choices.

## Links of interest

Bellow there is a list of data sheets and development guides from uBlox that were used as base for the development of this driver:

- [User Guide](https://github.com/Pedro4064/EVK_M101_Driver.wiki.git)
- [Data Sheet](https://content.u-blox.com/sites/default/files/documents/MIA-M10Q_DataSheet_UBX-22015849.pdf)
- [Interface Description](https://content.u-blox.com/sites/default/files/u-blox-M10-SPG-5.10_InterfaceDescription_UBX-21035062.pdf)
- [Integration Manual](https://content.u-blox.com/sites/default/files/documents/MIA-M10Q_IntegrationManual_UBX-21028173.pdf)
- [Ublox EVK-M101 website](https://www.u-blox.com/en/product/evk-m10#Setup-steps)