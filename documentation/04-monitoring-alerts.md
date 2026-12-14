# 04 - Azure Monitoring and Alerts



## 1. Objective



The objective of this module was to configure Azure Monitor alerts to improve visibility into virtual machine performance and availability.



Monitoring helps IT and Cloud teams identify infrastructure issues and respond before they significantly affect users.



## 2. Monitoring Architecture



The project uses:



\- Azure Monitor - collects and evaluates monitoring metrics.

\- Metric Alert Rules - evaluate selected VM metrics against configured conditions.

\- Action Group - defines notification actions when alerts are triggered.

\- Email Receiver - provides an email notification destination.



## 3. Metric Alert Rules Configured



Seven metric alert rules were configured for the virtual machine.



| No. | Alert Rule | Purpose |

|---|---|---|

| 1 | Available Memory Bytes - M1 | Monitors available memory |

| 2 | OS Disk IOPS Consumed Percentage - M1 | Monitors OS disk I/O consumption |

| 3 | Data Disk IOPS Consumed Percentage - M1 | Monitors data disk I/O consumption |

| 4 | Network Out Total - M1 | Monitors outbound network traffic |

| 5 | VM Availability - M1 | Monitors VM availability |

| 6 | Percentage CPU - M1 | Monitors CPU utilization |

| 7 | Network In Total - M1 | Monitors inbound network traffic |



## 4. Alert Configuration



The seven metric alert rules were configured with:



| Setting | Configuration |

|---|---|

| Target Resource | Virtual Machine M1 |

| Alert Type | Metric Alert |

| Severity | Sev 3 |

| Action Group | RecommendedAlertRules-AG-1 |

| Notification | Email receiver configured |



Severity 3 represents a moderate-severity alert classification in Azure Monitor.



## 5. Action Group Integration



An Azure Monitor Action Group named `RecommendedAlertRules-AG-1` was used.



The Action Group connects alert rules to notification actions.



The seven metric alert rules were verified as connected to this Action Group.



An email receiver was configured to receive alert notifications.



## 6. Verification



The alert rule configurations and Action Group associations were reviewed using Azure Portal and Azure CLI.



Example command to list metric alerts:



```powershell

az monitor metrics alert list --resource-group M1\_group -o table

```



The Action Group can be inspected using:



```powershell

az monitor action-group list --resource-group M1\_group -o table

```



## 7. Monitoring Limitations



The alert rules and their Action Group associations were verified.



However, notification delivery was not independently tested for every individual alert rule.



Configuration verification should not be treated as proof that every alert notification was successfully delivered.



## 8. Business Benefits



1\. Improved visibility into VM performance.

2\. Early identification of potential infrastructure issues.

3\. Monitoring of CPU, memory, disk, network, and availability metrics.

4\. Centralized notification configuration through an Action Group.

5\. Better support for infrastructure operations and incident response.



## 9. Learning Outcomes



Through this module, I learned:



\- How Azure Monitor works.

\- What metric alert rules are.

\- How to monitor VM performance metrics.

\- How alert severity levels are used.

\- How Action Groups connect alerts to notification channels.

\- How to inspect alert configurations using Azure CLI.



## 10. Conclusion



Seven Azure Monitor metric alert rules were configured for the virtual machine and connected to a common Action Group.



This module demonstrated how monitoring and alert configuration can improve operational visibility and support proactive infrastructure management.




