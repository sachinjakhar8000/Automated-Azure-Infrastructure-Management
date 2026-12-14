# Automated Azure Infrastructure Management & Governance



## Project Overview



This project demonstrates hands-on implementation of Azure infrastructure management, resource governance, monitoring, cost management, and security assessment using Microsoft Azure and Azure CLI.



The project is based on a simulated company scenario where an IT team needs better visibility, governance, monitoring, and security controls across its Azure environment.



## Business Problems Addressed



\- Lack of consistent resource naming and tagging standards.

\- Limited visibility into Azure infrastructure.

\- Need for automated resource compliance auditing.

\- Lack of monitoring and alert notification configuration.

\- Need for cloud budget monitoring.

\- Need to identify and investigate cloud security risks.



## Technologies Used



\- Microsoft Azure

\- Azure Virtual Machines

\- Azure Virtual Network

\- Network Security Groups

\- Azure Load Balancer

\- Azure Policy

\- Azure Monitor

\- Azure Cost Management

\- Microsoft Defender for Cloud

\- Azure CLI

\- PowerShell

\- Git and GitHub

\- JSON



## Project Modules



### 1. Infrastructure Assessment

Reviewed existing Azure infrastructure, including virtual machines, virtual networks, subnets, network security groups, network interfaces, load balancers, and managed disks.



### 2. Resource Inventory and Tagging

Inspected Azure resources, identified resources without tags, and implemented a resource tagging strategy for ownership, department, environment, project, and cost centre.



### 3. Azure Policy and Compliance

Created and assigned a custom Azure Policy to audit resources based on the Environment tag. Triggered compliance scans and investigated compliant and non-compliant resources.



### 4. Monitoring and Alerts

Configured seven Azure Monitor metric alert rules covering CPU, memory, disk IOPS, network traffic, and VM availability. Connected the alert rules to an Action Group.



### 5. Cost Management

Created an Azure budget with actual cost thresholds of 50% and 80%, and a forecast threshold of 100%. Configured notification settings.



### 6. Security Assessment

Reviewed Microsoft Defender for Cloud recommendations, VM identity, Guest Configuration, disk encryption, backup availability, subscription permissions, and network security.



Restricted RDP access to a specific source IP address instead of allowing access from all IP addresses.



Some security recommendations and Guest Configuration assignments remain unresolved and are documented as improvement areas.



## Key Learning Outcomes



\- Azure resource inventory and administration.

\- Azure CLI commands and JMESPath queries.

\- Resource tagging and governance.

\- Azure Policy creation and compliance auditing.

\- Azure Monitor alert configuration.

\- Azure budget and cost monitoring.

\- Microsoft Defender for Cloud assessment.

\- Managed identities and Guest Configuration.

\- Network Security Group rule management.

\- Cloud troubleshooting and technical documentation.



## Repository Structure



```text

Automated-Azure-Infrastructure-Management/

â”‚

â”œâ”€â”€ README.md

â”œâ”€â”€ architecture/

â”œâ”€â”€ documentation/

â”œâ”€â”€ policies/

â”œâ”€â”€ screenshots/

â”œâ”€â”€ commands/

â””â”€â”€ lessons-learned/

```



## Important Notes



\- This is a hands-on learning and portfolio project.

\- The infrastructure was deployed in an Azure subscription for practical learning.

\- Some security findings remain unresolved and are documented transparently.

\- The Load Balancer backend health issue is documented as a known limitation.

\- No credentials, secrets, or sensitive subscription information should be published.



## Author



Azure Cloud Infrastructure and Governance Portfolio Project



\*\*Skills demonstrated:\*\* Azure Administration | Cloud Governance | Monitoring | Cost Management | Security Assessment | Azure CLI


