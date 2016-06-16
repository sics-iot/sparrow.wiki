# Sparrow Border Router
The Sparrow border router is based on the Contiki native border router but improved with many new features
and fixes.

## Features
* Full serialisation of packetbuf attributes
* Supports slave-mode for serial-radio over TCP connection (access point mode)
* ...

# Sparrow Serial Radio
The Sparrow serial radio is based on the Contiki serial radio but improved with a more advanced protocol for configuring the radio and CRC32 over the link to detect bad packets. It is also improved so that it can be reprogrammed using TLV's and the same OTA mechanism over the serial link.

## Features
* Most radio parameters configurable over serial
* ...
