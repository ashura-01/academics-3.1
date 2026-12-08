---
Title: Networking
tags:
  - IP
  - IP_classes
  - CIDR
Date: 2026-12-08
---
### IPv4 addressing

- 32 bit binary address
- Two types 
	1. classful
	2. classless
### Classful IP addressing

there are five classes: A, B, C, D, E

| name        | property                                | range     |
| ----------- | --------------------------------------- | --------- |
| **Class A** | First byte in binary starts with `0`    | `0-127`   |
| **Class B** | First byte in binary starts with `10`   | `128-91`  |
| **Class C** | First byte in binary starts with `110`  | `192-223` |
| **Class D** | First byte in binary starts with `1110` | `224-239` |
| **Class E** | First byte in binary starts with `1111` | `240-255` |

**Unicast Address:** One source to one destination (A,B & C)
**Multicast Address:** One source to a group of destination (D)

![[Drawing 2026-12-08 23.54.27.excalidraw]]
### Network Prefix

**Class A:** 8 bits long
**Class B**: 16 bits long
**Class C**: 32 bits long

>[!important] Network address
>The first address in the blcok is the one assigned to the organix

![[Pasted image 20261209000701.png]]

#### NetID & HostID

- **Class A:** `0.`0.0.0 -> `127.`255.255.255
- **Class B:** `128.0.`0.0 -> `191.255.`255.255
- **Class C:** `192.0.0`.0  -> `223.255.255`.255

**Class A:** 128 blocks -> each block has ->  **$2^{24}$** addresses
**Class B**: 16384 blocks -> each block has  -> $2^{16}$ addresses 
**Class C**: 2097152 blocks -> each block has -> $2^8$ addresses

>
>the outside world recognizes a network via **network address**. the **network address** is the beginning address of each block. it can be found by applying the default mask to any of the IP addresses in the block.
>

>
>**Default mask** retains the netid of the block & sets the hostID to zero. mask is 32-bit binary number that gives the 1st address in the block when bitwise ANDED with an address in the block
>











