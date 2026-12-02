# AWS VPC Peering Architecture

## Network Diagram

```mermaid
flowchart TD
    Internet((Internet))
    IGW[Internet Gateway]

    subgraph VPC_A["VPC A - 10.10.0.0/16"]
        Public["Public Subnet - 10.10.1.0/24"]
        Bastion["Bastion EC2"]
        PrivateA["Private Subnet - 10.10.2.0/24"]
        AppA["App-A EC2"]
    end

    subgraph VPC_B["VPC B - 10.20.0.0/16"]
        PrivateB["Private Subnet - 10.20.1.0/24"]
        AppB["App-B EC2"]
    end

    Internet --> IGW
    IGW --> Public
    Public --> Bastion
    Bastion --> AppA
    Bastion <-->|VPC Peering| AppB
```

## Communication

- Bastion connects to App-A within VPC A.
- Bastion connects to App-B through VPC Peering.
- VPC A has an Internet Gateway.
- VPC B has no Internet Gateway.

## Result

Communication between the two VPCs was verified using TCP port 22 connectivity tests.
