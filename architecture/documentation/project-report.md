# AWS VPC Peering – Project Documentation

## 1. Introduction
AWS VPC Peering allows two Virtual Private Clouds to communicate privately using their private IP addresses.

This project demonstrates communication between two VPCs using AWS networking services.

## 2. Objective
- Create two independent VPCs.
- Configure public and private subnets.
- Establish VPC Peering.
- Configure route tables and security groups.
- Verify connectivity between EC2 instances.

## 3. AWS Configuration

| Resource | Configuration |
|---|---|
| VPC A | 10.10.0.0/16 |
| VPC B | 10.20.0.0/16 |
| Public Subnet A | 10.10.1.0/24 |
| Private Subnet A | 10.10.2.0/24 |
| Private Subnet B | 10.20.1.0/24 |
| Region | Asia Pacific (Sydney) |

## 4. EC2 Instances

- Bastion: Public subnet in VPC A.
- App-A: Private subnet in VPC A.
- App-B: Private subnet in VPC B.

App-A and App-B do not have public IPv4 addresses.

## 5. VPC Peering
A VPC Peering connection was created between VPC A and VPC B.

The connection reached the Active state.

## 6. Routing Configuration
- VPC A public route table: Internet Gateway and VPC B peering route.
- VPC A private route table: VPC B peering route.
- VPC B private route table: VPC A peering route.

## 7. Security Configuration
Security groups were configured to allow SSH traffic on TCP port 22 from the Bastion instance's private IP address.

## 8. Testing and Results
Connectivity was tested from the Bastion instance using TCP port 22.

Results:
- Bastion to App-A: Connected.
- Bastion to App-B: Connected through VPC Peering.

The tests confirmed that the required network routes and security group rules allowed SSH-port connectivity.

## 9. Learning Outcomes
- AWS VPC creation and configuration.
- Public and private subnet management.
- Route table configuration.
- VPC Peering implementation.
- EC2 networking and security groups.
- Network connectivity testing.

## 10. Conclusion
The AWS VPC Peering project was successfully implemented. Communication between EC2 instances in two separate VPCs was verified through TCP port 22 connectivity tests.

**Internship:** EWB Courses  
**Project:** AWS VPC Peering
