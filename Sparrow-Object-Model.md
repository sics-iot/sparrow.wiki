#The Sparrow Object Model
...

# Sparrow ID range
Sparrow make use of EUI-64 ID for all the object types and also image types. This means that
anyone that owns a OUI ID range can create their own non-overlapping object IDs.
SICS have a ID range defined ``70-B3-D5-70-5`` and using this EUI-64 can be defined like:

``70-B3-D5-70-5X-<24-bit ID>``

Where X is defining the type of the object 

1. Image type - for firmware images 
2. Object type - ...
3. Product type - ...

## 