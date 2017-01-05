# 802.15.4 Beacons
The 802.15.4 beacons are useful for automatically discovering a network that is providing the services requested by a joining device. In Sparrow there is a specific format to use in the beacons to make joining devices understand what services are available.

#Basic Beacon Format
IEEE 802.15.4 specifies an optional beacon payload. This is used for meta data about the network.
The first byte in the payload describes the payload data protocol type. In order to
be compatible with existing ZigBee payload formats first data byte in the payload is, 
0xFE, for Yanzi/Sparrow defined payloads. The Data is created in a TLV / “Length, Type and Value” 
manner and there can be multiple entries in a beacon payload. 
All integers are in Network Byte Order. All strings are UTF-8 encoded.

      -------------------------------------------
      | Length   |   Type   | Value             |
      | 1-byte   | 1-byte   |                   |
      -------------------------------------------

A typical beacon payload will be like the following:

      0xfe [T L V] [T L V] 0x00

Where the last byte is a terminating zero length entry.

Specification of the types are as follows:

* Length - single byte representing the number of bytes in this TLV entry. Note that it includes
  the length of the length byte and the type byte. E.g. minimal length is 2 on valid TLVs except
  the null TLV which has the length of 1 but encodes it as zero (special case).

* Type - a single byte type representing the type of the field - defined types are:
  * 0x01 - 6LoWPAN network type - signalling a 6lowpan network. Data is always: 0x02, 0x01
  * 0x02 - OUI defined format.
  * 0x04 - Probe destination - a host that should be probed for detecting a sparrow enabled server. 6 bytes for IPv4 and 18 bytes for IPv6 (host + port).
* Value - a byte sequence that is defined by the type field.


The Probe destination address and port encoded in 18 bytes when running Sparrow over 6LoWPAN.

                   Address                                     port
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
      |             16 bytes                          |         2 bytes       |
      +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+


# OUI-based payload format
...
