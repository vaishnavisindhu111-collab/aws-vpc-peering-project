# aws-vpc-peering-project
AWS VPC Peering project demonstrating secure communication between two VPCs using route tables, private subnets and EC2 instances.
# AWS VPC Peering Project

## Project Overview
This project demonstrates communication between two Virtual Private Clouds (VPCs) using AWS VPC Peering.

The project uses Amazon EC2 instances, public and private subnets, route tables, and security groups to establish secure communication between resources in separate VPCs.

## AWS Services Used
- Amazon VPC
- Amazon EC2
- VPC Peering
- Route Tables
- Internet Gateway
- Security Groups

---

## Project Resources

- [Project Architecture](architecture/architecture.md)
- [Detailed Project Documentation](documentation/project-report.md)
- [AWS Screenshots](screenshots/)

## Project Verification

The VPC Peering connection was verified as Active. TCP port 22 connectivity from the Bastion instance to App-A and App-B was successfully tested.

## Author

BCA Student | AWS Cloud & DevOps Learner

**Internship Project – EWB Courses | December 2026**
## Network Architecture

**VPC A**
- CIDR: `10.10.0.0/16`
- Public subnet: `10.10.1.0/24`
- Private subnet: `10.10.2.0/24`
- EC2 instances: Bastion and App-A

**VPC B**
- CIDR: `10.20.0.0/16`
- Private subnet: `10.20.1.0/24`
- EC2 instance: App-B

## Implementation
1. Created two separate VPCs.
2. Created public and private subnets.
3. Attached an Internet Gateway to VPC A.
4. Configured route tables.
5. Established VPC Peering between VPC A and VPC B.
6. Configured security groups to allow SSH connectivity.
7. Tested TCP port 22 connectivity from the Bastion instance to App-A and App-B.

## Testing Results
- Bastion to App-A: TCP port 22 reachable.
- Bastion to App-B: TCP port 22 reachable through VPC Peering.
- VPC Peering connection status: Active.

## Learning Outcomes
- Understanding AWS VPC networking.
- Configuring public and private subnets.
- Understanding route tables and routing.
- Establishing VPC Peering.
- Configuring security groups.
- Testing connectivity between EC2 instances.

## Conclusion
Successfully implemented and verified communication between two AWS VPCs using VPC Peering.

**Internship Project – EWB Courses**
