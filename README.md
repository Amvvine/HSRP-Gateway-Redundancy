#  HSRP v2 – Gateway Redundancy

A Cisco networking lab demonstrating ** High Availability and Gateway Redundancy ** using HSRP Version 2.

##  Project Overview

This project implements the **Hot Standby Router Protocol (HSRP v2)** to provide gateway redundancy and maintain network availability in case of a primary router failure.

Two routers share a virtual gateway, ensuring that end devices can continue communicating even if one router becomes unavailable.

### Router Roles

| Router | IP Address | Role | Priority |
|:--:|:---------:|:------:|:---:|
| R1 | 10.0.10.2 | Active | 110 |
| R2 | 10.0.10.3 | Standby | 100 |


##  Network Addressing

| Device | Interface |  IP Address   |
|:------:|:---------:|:-------------:|
|   R1   |    G0/0   |  10.0.10.2/24 |
|   R2   |    G0/0   |  10.0.10.3/24 |
|  HSRP  | Virtual IP|   10.0.10.1   |
|  PC1   |    NIC    | 10.0.10.10/24 |
|  PC2   |    NIC    | 10.0.10.11/24 |

Network: 10.0.10.0/24  
VLAN: 10
Default Gateway: 10.0.10.1

##  HSRP Configuration

- Protocol: HSRP Version 2
- Group: 1
- Virtual IP: 10.0.10.1
- R1 Priority: 110
- R2 Priority: 100

R1 becomes the Active Router because it has the higher priority, while R2 remains on standby.

##  Failover Testing

The failover mechanism is tested by simulating a failure of the primary router.

1. Verify R1 is Active and R2 is Standby.
2. Test connectivity using ping.
3. Shut down R1's LAN interface.
4. Verify R2 automatically becomes Active.
5. Confirm that the virtual gateway remains `10.0.10.1`.

##  Expected Results

- R1 operates as the Active Router.
- R2 operates as the Standby Router.
- Both PCs use the same virtual gateway.
- R2 takes over when R1 becomes unavailable.
- The virtual gateway IP remains unchanged.

##  Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- HSRP v2
- IPv4
- VLAN 10
- Network Redundancy

##  Learning Objectives

- Understand First Hop Redundancy Protocols (FHRP).
- Configure and verify HSRP v2.
- Understand Active and Standby router roles.
- Configure virtual IP addresses and router priorities.
- Test automatic gateway failover.



---

**Author:** Amine Belhoudi  
**Field:** Networking & Cybersecurity
