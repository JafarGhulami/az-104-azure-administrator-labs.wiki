Status: Completed ✅
📌 Lab Objective

Design and deploy an Azure environment where a Private DNS Zone resolves hostnames between internal subnets and virtual networks, without using public DNS.

This lab focuses on internal name resolution, which is a critical AZ-104 networking concept.

🏗 Architecture Summary

The lab deploys the following resources:

2 × Virtual Machines (Ubuntu Linux)

2 × Virtual Networks (separate regions)

Subnets within each VNet

Network Security Groups (NSGs)

Public IPs (for management access)

Private DNS Zone

Virtual Network Links to Private DNS

A Records and SOA Record

All resources are deployed using a single ARM template.

🔗 Connectivity Design

Each VM is placed inside its own subnet

VNets are linked to the same Private DNS Zone

DNS auto-registration is enabled

VMs can resolve each other using private DNS names

No dependency on public DNS for internal communication

🧠 AZ-104 Concepts Covered

Azure Virtual Networks & Subnets

Network Security Groups (NSG rules)

Private DNS Zones

DNS A & SOA records

VNet to Private DNS linking

ARM template structure & dependencies

Cross-region Azure resources

📁 Source Code

ARM Template: [Lab1-privateDNS-BetweenTwoSubnet.JASON](https://github.com/JafarGhulami/az-104-azure-administrator-labs/blob/main/Lab1-privateDNS-BetweenTwoSubnet.JASON)