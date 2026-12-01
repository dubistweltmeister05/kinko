[[Rhygen Firmware]]

[[Password Compute and Storage on an MCU]]
The basis of the Device ID that we are using for connecting with our MQTT broker, is the 96-bit UID that lives on each ST MCU. Per the official STM Support team, these 96-bit unique IDs are created as a combination of unique fabrication parameters:

- UID[31:0]: X and Y coordinates on the wafer expressed in BCD format
- UID[63:40]: LOT_NUM[23:0] Lot number (ASCII encoded)
- UID[39:32]: WAF_NUM[7:0] Wafer number (8-bit unsigned number)
- UID[95:64]: LOT_NUM[55:24] Lot number (ASCII encoded)

The procedure we have setup for deriving the Device ID from the UID is pretty straightforward. You calculate it's CRC checksum with oxFFFFFFFF, and return the computed value. That is assigned a our instance device ID. Now, for the MQTT connection with out broker, we consider the first 8 characters of the instance device ID. That is assigned as the client ID for our device. 

When the Firmware is connecting to the broker that we have setup, we send the client ID as a part of the connection command, through the connected 4G interface. The client ID is used by the MQTT broker for connection management, and then cam be further used for device activity tracking and related management. 

The reason I find it kinda cool? I am using the wafer X and Y coordinate of the silicon in my MCU to manage it's operation on the cloud.

