# Sparrow over-the-air reprogramming (OTA)
Sparrow defines a way to do over-the-air reprogramming of devices. The basic
principle is that each device split its flash into two separate images and
that the currently running image is used to flash the other image. The upload
of a new image use the Array TLV's described in the Encap and TLV page on the
wiki.

In the Sparrow repository there is also a set of tools needed for creating
OTA images and to upload these images.

# Creating and uploading and image
To create an image for a device do the following:

    >make images TARGET=felicia BOARD=iot-u10
    ....
    >make upload DST=fd00::1234:1234:1234:1234
    ....

The newly built image will be uploaded to the device with that
specific address (this require you to have a border-router running
using the prefix fd00::/64).
