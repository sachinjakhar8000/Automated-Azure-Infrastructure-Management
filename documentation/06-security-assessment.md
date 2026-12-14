# 06 - Azure Security Assessment



## 1. Objective



The objective of this module was to assess the security posture of the Azure environment, review security recommendations, identify configuration gaps, and implement selected security improvements.



The assessment was performed using Microsoft Defender for Cloud, Azure CLI, Azure Portal, and VM configuration reviews.



## 2. Security Assessment Areas



The following areas were reviewed:



\- Network Security Groups (NSGs)

\- Remote Desktop Protocol (RDP) access

\- Virtual Machine identity

\- Guest Configuration extension

\- Operating system disk encryption

\- Azure Backup availability

\- Defender for Cloud recommendations

\- Subscription security contacts and ownership



## 3. Network Security - RDP Restriction



Initially, the VM's RDP rule allowed access from a broad source range.



The NSG rule was updated to restrict TCP port 3389 to a specific trusted public IP address using a /32 source range.



This reduced exposure of remote administration access.



\*\*Security lesson:\*\* RDP should not be exposed to the entire internet. Access should be restricted to trusted sources or managed through more secure access solutions.



## 4. Managed Identity



A system-assigned managed identity was enabled for the virtual machine.



This provides the VM with an Azure identity that can be used to access supported Azure services without storing credentials directly in application configuration.



The identity assignment was completed successfully.



## 5. Guest Configuration



The Microsoft Guest Configuration extension was installed on the Windows virtual machine.



Extension details:



| Property | Value |

|---|---|

| Publisher | Microsoft.GuestConfiguration |

| Extension | ConfigurationforWindows |

| Instance Name | AzurePolicyforWindows |

| Provisioning State | Succeeded |



The extension installation succeeded, but this did not mean every Guest Configuration assignment was compliant.



### Guest Configuration Results



| Assignment | Result |

|---|---|

| WindowsDefenderExploitGuard | NonCompliant |

| AuditSecureProtocol | NonCompliant |

| AzureWindowsVMEncryptionCompliance | NonCompliant |

| AzureWindowsBaseline | Compliant |



The findings were recorded for further investigation.



## 6. Disk Encryption Assessment



The VM disk configuration was reviewed.



The OS disk showed encryption at rest using a platform-managed key.



The VM configuration did not show Encryption at Host enabled, and no Disk Encryption Set was identified for customer-managed disk encryption.



\*\*Important:\*\* Encryption at rest was enabled. The assessment did not establish that host-level encryption or customer-managed keys were configured.



## 7. Azure Backup Assessment



Azure resources were checked for Recovery Services vaults.



No Recovery Services vault was found during the assessment.



This indicates that a Recovery Services vault-based VM backup configuration was not identified. Other backup mechanisms were not independently ruled out.



Backup protection should be reviewed according to the workload's recovery requirements.



## 8. Security Contact and Notifications



The subscription security contact configuration was reviewed.



Initially, no security contact was returned by Azure CLI.



A security email address was subsequently added and alert notifications were enabled through Azure Portal.



The configuration change was made, but end-to-end delivery of all security notifications was not independently verified.



## 9. Subscription Ownership Review



A subscription-level role assignment review returned one direct Owner assignment.



This result does not rule out additional Owner access through groups or inherited permissions.



The Defender recommendation concerning subscription ownership therefore requires further verification.



## 10. Defender for Cloud Pricing Review



The Azure security pricing configuration was reviewed.



Several plans were configured at the Free tier, while CloudPosture, Discovery, and FoundationalCspm appeared at Standard.



These pricing tiers were recorded for further billing review. No additional paid plans were intentionally enabled as part of this assessment.



## 11. Other Security Findings



The assessment also identified recommendations requiring further review, including:



\- Defender for Servers

\- Defender for Storage

\- Defender for Resource Manager

\- High-severity alert notification recommendations

\- VM encryption recommendations

\- Backup recommendations

\- Guest Configuration compliance findings



Not every recommendation was remediated during this project.



## 12. Security Findings Summary



| Area | Assessment Result |

|---|---|

| RDP Access | Restricted to a specific source IP |

| Managed Identity | Enabled successfully |

| Guest Configuration Extension | Installed successfully |

| Windows Baseline | Compliant |

| Other Guest Configuration Assignments | NonCompliant |

| Disk Encryption at Rest | Platform-managed key |

| Encryption at Host | Not confirmed as enabled |

| Recovery Services Vault | Not found |

| Security Contact | Added; delivery not verified |

| Direct Subscription Owner | One returned; group/inherited access not fully checked |

| Defender Recommendations | Some remain unresolved |



## 13. Recommendations



1\. Review and remediate outstanding Guest Configuration findings.

2\. Verify security notification delivery.

3\. Review subscription Owner access, including group and inherited assignments.

4\. Evaluate backup requirements and implement an appropriate backup strategy.

5\. Review Encryption at Host and customer-managed key requirements.

6\. Review Defender for Cloud recommendations and associated plan costs before enabling additional services.

7\. Continue restricting RDP access to trusted sources.

8\. Reassess security posture periodically.



## 14. Learning Outcomes



Through this module, I learned:



\- How to review security recommendations in Defender for Cloud.

\- How to restrict VM management access through NSG rules.

\- How Azure managed identities work.

\- How Guest Configuration evaluates VM settings.

\- How to review disk encryption configuration.

\- How to investigate backup and security contact settings.

\- How to distinguish implemented security controls from unresolved recommendations.



## 15. Conclusion



The security assessment identified several security improvements and remaining configuration gaps.



Selected improvements, including RDP source restriction, managed identity enablement, and Guest Configuration extension installation, were completed.



Other findings were documented for further investigation rather than being marked as resolved without verification.



This approach provided practical experience in Azure security assessment, configuration review, and risk documentation.




