# Sparrow Border Router
The Sparrow border router is based on the Contiki native border router but improved with many new features
and fixes.

## Features
* Full serialisation of packetbuf attributes
* Supports slave-mode for serial-radio over TCP connection (access point mode)
* CRC32 used for communication between border router and serial radio
* ...

The Sparrow border is in the directory products/sparrow-border-router and can be run using:

    >make connect-full PORT=/dev/tty<Your-Serial-Radio>
    >...


# Sparrow Serial Radio
The Sparrow serial radio is based on the Contiki serial radio or slip-radio but improved with a more advanced protocol for configuring the radio and CRC32 over the link to detect bad packets. It is also improved so that it can be reprogrammed using TLV's and the same OTA mechanism over the serial link.

## Features
* Most radio parameters configurable over serial
* Several different modes including - serial radio, sniffer and RSSI scan
* CRC32 used for communication between serial radio and border router

To program a device with the serial radio go to the directory products/sparrow-serial-radio and build images and upload to the device (or build a regular firmware and program over USB).
