# Secure-Multi-Tier-Enterprise-Infrastructure
Securing Multi-Tier Enterprise Infrastructure

# Business Background Information: NaijaTech Solutions is moving an internal business application to Azure. The web tier
must receive approved internet traffic, while application and database tiers must remain isolated. Administrators need
controlled management access.

# Architecture diagram

Internet
|
Public Load Balancer
|
+---------------- VNet ----------------+
| |
| WebSubnet AppSubnet DBSubnet
| | | |
| Web VM(s) App VM DB VM
| |
+--------------------------------------+
^
Bastion
(management access)

# Business Problem: 

NaijaTech Solutions needed to migrate a multi-tier business application to Azure while preventing unnecessary exposure of internal workloads and maintaining controlled communication between application components.

# Action: 

I designed and deployed a segmented Azure Virtual Network with dedicated web, application and database subnets. I configured NSGs to control traffic between tiers, deployed virtual machines, implemented load balancing for the web tier, and validated network connectivity and security controls.

# Result:

I established a secure, segmented Azure environment where public traffic could reach the web tier while application and database workloads remained isolated from direct internet access. The architecture provides a scalable foundation for future application growth.

# Core Azure services/features
• VNet and subnet design
• Public IP
• Network Security Groups (NSGs)
• VMs and managed disks
• Azure Load Balancer
• Azure Bastion if available in the lab
• Connectivity testing / Network Watcher where available
