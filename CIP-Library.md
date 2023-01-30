
![LLCIP](https://user-images.githubusercontent.com/122491027/215127176-84550fb7-ccd6-48de-a7f1-2dd37d32db9a.PNG)

# Overview
This collection of diagnostic instructions align to their corresponding Common Industrial Protocol object.

# Common Objects
## 0x01: Identity
Enumerated by the **ST_Sys_Identity UDT** (52 bytes):
* VendorID (UINT, attribute 1)
* DeviceType (UINT, attribute 2)
* ProductCode (UINT, attribute 3)
* MajorRevision (USINT, attribute 4)
* MinorRevision (USINT, attribute 4)
* Status (UINT, attribute 5)
* SerialNumber (UDINT, attribute 6)
* ProductName (STR_32, attribute 7)

### CIP_GetAttrAll_Identity

Unpacks the response bytes of a **GET_ATTRIBUTES_ALL** service request of the Identity Object and stores the result in a UDT instance. 

![image](https://user-images.githubusercontent.com/122491027/215532051-1404af2b-2555-41d1-be5c-891c8e64cd54.png)

## 0xF4: Port
Enumerated by the **ST_Sys_Port UDT** (240 bytes):
* Type (UINT, attribute 1)
* Number (UINT, attribute 2)
* LinkObjectPath (STR_12, attribute 3)
* Name (STR_64, attribute 4)
* TypeName (STR_64, attribute 5)
* NodeAddress (SINT[82]), attribute 7)

### CIP_GetAttrAll_Port

Unpacks the response bytes of a **GET_ATTRIBUTES_ALL** service request of the Port Object and stores the result in a UDT instance. 

![image](https://user-images.githubusercontent.com/122491027/215531845-85ad78fb-377a-49e1-9dce-4f2c46635306.png)

## 0xF5: TCP/IP Interface
Enumerated by the **ST_Sys_TCPIPInterface UDT** (156 bytes):
* Status (UDINT, attribute 1)
* Capability (UDINT, attribute 2)
* Control (UDINT, attribute 3)
* IPAddress (UDINT, attribute 5)
* IPMask (UDINT, attribute 5)
* IPGateway (UDINT, attribute 5)
* DNS1 (UDINT, attribute 5)
* DNS2 (UDINT, attribute 5)
* DomainName (STR_48, attribute 5)
* HostName (STR_64, attribute 6)

### CIP_GetAttrAll_TCPIPInterface

Unpacks the response bytes of a **GET_ATTRIBUTES_ALL** service request of the TCPIP Interface Object and stores the result in a UDT instance. 

![image](https://user-images.githubusercontent.com/122491027/215531962-04bf48c2-c469-43a3-b7c3-fa51648f4463.png)

## 0xF6: Ethernet Link
Enumerated by the **ST_Sys_EthernetLink UDT** (160 bytes):
* Speed	(UDINT, attribute 1)
* Flags	(UDINT, attribute 2)
* PhysicalAddress (USINT[6], attribute 3)
* InOctets (UDINT, attribute 4)
* InUnicastPackets (UDINT, attribute 4)
* InNonUnicastPackets (UDINT, attribute 4)
* InDiscards (UDINT, attribute 4)
* InErrors (UDINT, attribute 4)
* InUnknownProtocol (UDINT, attribute 4)
* OutOctets (UDINT, attribute 4)
* OutUnicastPackets (UDINT, attribute 4)
* OutNonUnicastPackets (UDINT, attribute 4)
* OutDiscards (UDINT, attribute 4)
* OutErrors (UDINT, attribute 4)
* AlignmentErrors (UDINT, attribute 5)
* FCSErrors (UDINT, attribute 5)
* SingleCollisions (UDINT, attribute 5)
* MultipleCollisions (UDINT, attribute 5)
* SQETestErrors (UDINT, attribute 5)
* DeferredTransmissions (UDINT, attribute 5)
* LateCollisions (UDINT, attribute 5)
* ExcessiveCollisions (UDINT, attribute 5)
* MACTransmitErrors (UDINT, attribute 5)
* CarrierSenseErrors (UDINT, attribute 5)
* FrameTooLong (UDINT, attribute 5)
* MACReceiveErrors (UDINT, attribute 5)
* ControlBits (UINT, attribute 6)
* ForcedSpeed (UINT, attribute 6)
* Type (USINT, attribute 7)
* State	(USINT, attribute 8)
* AdminState (USINT, attribute 9)
* Label	(STR_32, attribute 10)

### CIP_GetAttrAll_EthernetLink

Unpacks the response bytes of a **GET_ATTRIBUTES_ALL** service request of the Ethernet Link Object and stores the result in a UDT instance. 

![image](https://user-images.githubusercontent.com/122491027/215531770-0348a14b-b726-47f4-98da-af1b047cbdf5.png)
