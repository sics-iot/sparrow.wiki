# 802.15.4 Beacons
The 802.15.4 beacons are useful for automatically discovering a network that is providing the services requested by a joining device. In Sparrow there is a specific format to use in the beacons to make joining devices understand what services are available.

#Basic Beacon Format
IEEE 802.15.4 specifies an optional beacon payload. This is used for meta data about the network.
The first byte in the payload describes the payload data protocol type. In order to
be compatible with existing ZigBee payload formats first data byte in the payload is, 
0xFE, for Yanzi/Sparrow defined payloads. The Data is created in a “Length, Type and Value” 
manner and there can be multiple entries in a beacon payload. 
All integers are in Network Byte Order. All strings are UTF-8 encoded.

