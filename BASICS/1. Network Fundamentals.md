# NETWORK FUNDAMENTALS

## IP ADDRESS: 
It is the unique identifier using which we can track them or identify the device. IPV4 format os used to genenrate these unique identifiers in the fomat 0.0.0.0 .Each digit is from range 0-255. Totally 4 bytes(each 8 bits => 4bytes * 8 bits = 32 bits, SO sum of these is 255)

## SUBNET:
In the entire wifi network, for example, in a company, if you have seperate secured access to some teams or like some mallicious website or not accesible, then such a networkwork is known as **Subnet**. Advantages: Security, isolation, privacy. We can create subnets in our home wifi as well.

## TYPES OF SUBNET
1. Private Subnet: Private subnet will not have access to internet.
2. Public Subnet: Will have access to internet.

### CIDR RANGE:
- Whenever we create a subnet, we will be asked to provide a CIDR Range. 
- This CIDR range is then one that decides that IP address that has access to the subnet. For Eg: 172.16.0.0/24 -> This is a CIDR Range.
- Here the /24 means the firs 24 bits(172.16.0) remains same and only last digit or 8 bits(0-225) will chnage for this subnet. 
- More precicly, IP 's from 172.16.0.0 to 172.16.0.225 will have access to my subnet. If I need only 2 addresses the I will give 172.16.0.0/31, only 1 bit change is needed(32-31=1, 2^1=2 address).
- In most of the private subnet/ip address the range will always start with 192 or 172 or 10.

## PORTS:
Posts are the numbers that is required to identify the application that is running on the device of the ip address that is provided. Eg: 192.168.12.198:8080 ==> This means the device is "192.168.12.198" and "8080" is the application(omniapp) running on that device.


### NETWORK PROTOCOLS

The network Protocols define the rules of how the systems communicate with each other. If the both knows the same lag, then only the systems can communicate.

#### 7 Layers of Network
1. Application layer
2. Presentation Layer
3. Session Layer
4. Transport Layer
5. Network Layer
6. Data Link Layer
7. Physical Layer

