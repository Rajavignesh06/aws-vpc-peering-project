# AWS VPC Peering – Private Network Communication Between Two VPCs

## Overview

AWS VPC Peering is a networking project that demonstrates private communication between two Amazon Virtual Private Clouds (VPCs) using a VPC Peering connection.

The project establishes connectivity between EC2 instances located in separate VPCs using private IP addresses. It uses route tables, security groups, and a Bastion Host to configure and verify secure network communication without routing application traffic through the public internet.

## Objectives

- Create two independent AWS VPC networks.
- Establish private connectivity using VPC Peering.
- Configure public and private subnets.
- Launch and manage EC2 instances.
- Configure route tables for inter-VPC communication.
- Implement security group rules for controlled access.
- Verify connectivity using private IP addresses and SSH.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Create isolated virtual networks |
| Amazon EC2 | Launch and manage virtual servers |
| VPC Peering | Connect two VPC networks privately |
| Route Tables | Direct network traffic between VPCs |
| Security Groups | Control inbound and outbound traffic |
| Internet Gateway | Provide internet connectivity to the public subnet |
| SSH | Establish secure remote connections |

## Network Configuration

The project uses two VPCs with non-overlapping CIDR blocks.

### VPC-A

- CIDR Block: `10.10.0.0/16`
- Bastion Host: `10.10.1.125`
- App-A: `10.10.2.60`

### VPC-B

- CIDR Block: `10.20.0.0/16`
- App-B: `10.20.210.77`

## Project Architecture

- VPC-A contains the Bastion Host and App-A.
- VPC-B contains App-B.
- A VPC Peering connection establishes private connectivity between both VPCs.
- Route tables direct traffic between the networks.
- Security groups control communication between EC2 instances.

## Implementation Steps

1. Created two AWS VPCs with non-overlapping CIDR blocks.
2. Configured public and private subnets.
3. Launched three EC2 instances: Bastion Host, App-A, and App-B.
4. Created and accepted a VPC Peering connection between both VPCs.
5. Updated route tables to enable communication between the VPC networks.
6. Configured security groups to allow the required network traffic.
7. Connected to the Bastion Host using SSH.
8. Tested private network connectivity using the ping command.

## Connectivity Test Results

| Connectivity Test | Result |
|---|---|
| Bastion Host → App-A | Successful |
| Bastion Host → App-B | Successful |
| Packet Loss | 0% for both tests |

The connectivity tests confirmed successful communication from the Bastion Host to both application instances using their private IP addresses.

## Applications

- Private communication between AWS VPC networks.
- Multi-tier cloud infrastructure.
- Connecting application environments.
- Development and testing environments.
- Secure communication between cloud resources.
- Enterprise cloud networking.

## Future Enhancements

- Configure VPC Peering between multiple AWS environments.
- Implement advanced network access controls.
- Integrate centralized network monitoring.
- Configure automated connectivity testing.
- Explore AWS Transit Gateway for connecting multiple VPCs.
- Implement infrastructure automation using Terraform.

## Project Information

**Project Name:** AWS VPC Peering – Private Network Communication

**Domain:** Cloud Computing and Cloud Networking

**Platform:** Amazon Web Services (AWS)

**Project Type:** Cloud Infrastructure Project

## Learning Outcomes

- Understanding AWS VPC architecture.
- Configuring CIDR blocks and subnets.
- Establishing VPC Peering connections.
- Managing route tables and security groups.
- Working with EC2 instances.
- Understanding Bastion Host architecture.
- Performing SSH-based remote access.
- Testing private network connectivity.

## Project Report

For screenshots of the project implementation and test results, please refer to the attached PDF report:
**`EWB-Courses-AWS-VPC-Peering-Project.pdf`**

## License

This project is developed for educational and learning purposes.





