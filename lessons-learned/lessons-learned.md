# Lessons Learned - Azure Infrastructure Management and Governance



## 1. Project Overview



This project provided hands-on experience with Microsoft Azure infrastructure management, governance, monitoring, cost management, and security assessment.



The project was based on a simulated company environment and focused on practical cloud administration tasks.



## 2. Technical Skills Learned



### Azure Infrastructure Management



\- Learned how Azure Virtual Machines work.

\- Understood Virtual Networks, subnets, NICs, NSGs, and public IP addresses.

\- Reviewed Azure Load Balancer frontend, backend pool, and health probe configurations.

\- Learned how Azure resources are connected.



### Azure Resource Governance



\- Created a resource inventory using Azure CLI.

\- Identified resources with missing tags.

\- Applied a consistent tagging structure.

\- Understood why resource naming conventions matter.



### Azure Policy



\- Created a custom Azure Policy definition.

\- Used the Audit effect to identify non-compliant resources.

\- Assigned a policy at resource group scope.

\- Triggered a compliance scan and reviewed the results.



### Azure Monitoring



\- Configured seven VM metric alert rules.

\- Connected metric alerts to an Action Group.

\- Configured email notification settings.

\- Learned how monitoring supports proactive infrastructure operations.



### Azure Cost Management



\- Configured a monthly budget.

\- Created actual and forecasted cost thresholds.

\- Reviewed cost information.

\- Learned that budget alerts notify administrators but do not automatically stop resources.



### Azure Security



\- Reviewed Defender for Cloud recommendations.

\- Restricted RDP access to a specific source IP.

\- Enabled a system-assigned managed identity.

\- Installed the Guest Configuration extension.

\- Reviewed Guest Configuration compliance.

\- Assessed disk encryption and backup configuration.



## 3. Practical Challenges and Lessons



| Challenge | What I Learned |

|---|---|

| Existing resources had inconsistent names | Naming standards should be planned before deployment |

| Some resources had missing tags | Resource inventory and tagging improve governance |

| Policy scan showed non-compliant resources | Policy results need careful interpretation |

| Load Balancer probe was unhealthy | A backend must have a service listening on the configured probe port |

| Azure CLI commands sometimes failed | Command syntax, permissions, extensions, and CLI support matter |

| Guest Configuration showed non-compliant assignments | Successful extension installation does not guarantee configuration compliance |

| Security recommendations remained open | Security assessment is an ongoing process, not a one-time activity |



## 4. Operational Understanding



This project helped me understand that cloud administration involves more than creating virtual machines.



A Cloud Engineer must also:



\- Maintain resource inventory.

\- Apply governance standards.

\- Monitor resource health and performance.

\- Manage and review cloud costs.

\- Assess security configurations.

\- Investigate issues using logs, commands, and configuration reviews.

\- Document unresolved risks and improvement actions.



## 5. What I Would Improve in a Production Environment



If implementing this project in a production environment, I would:



1\. Establish naming and tagging standards before deployment.

2\. Use infrastructure as code for repeatable deployments.

3\. Apply least-privilege access through Azure RBAC.

4\. Review security recommendations regularly.

5\. Configure an appropriate backup and recovery strategy.

6\. Validate alert delivery through controlled tests.

7\. Review costs before enabling additional Defender plans.

8\. Use secure administrative access instead of exposing management ports publicly.

9\. Maintain architecture diagrams and operational documentation.



## 6. Career Relevance



This project helped develop practical skills relevant to Azure Cloud Engineer, Azure Administrator, and Cloud Infrastructure Engineer roles.



It demonstrates hands-on exposure to:



\- Azure infrastructure administration.

\- Azure networking.

\- Resource governance.

\- Azure Policy.

\- Azure Monitor.

\- Cost Management.

\- Defender for Cloud.

\- Azure CLI and PowerShell.

\- Technical documentation and troubleshooting.



## 7. Final Reflection



The most important learning from this project was understanding how different Azure services work together to support a company's infrastructure.



I also learned to distinguish between a configuration that has been successfully deployed and a configuration that has been fully tested and verified.



Unresolved findings were documented honestly instead of being marked as completed without evidence.




