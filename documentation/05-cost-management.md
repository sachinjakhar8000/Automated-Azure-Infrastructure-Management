# 05 - Azure Cost Management and Budget Alerts



## 1. Objective



The objective of this module was to configure Azure Cost Management budget alerts to monitor cloud spending and improve cost visibility.



Cloud cost management helps organizations track resource expenses, identify unexpected spending, and maintain budget awareness.



## 2. Business Scenario



In the simulated M1xchange environment, the IT team needs visibility into Azure spending.



A monthly budget was configured for the project resource group to demonstrate budget monitoring and notification thresholds.



## 3. Budget Configuration



The following budget thresholds were configured:



| Alert Type | Threshold | Budget Amount |

|---|---:|---:|

| Actual Cost | 50% | $5,000 |

| Actual Cost | 80% | $8,000 |

| Forecasted Cost | 100% | $10,000 |



The configured budget amount was $10,000.



The actual cost thresholds notify the configured recipients when spending reaches the specified percentages. The forecast threshold provides an alert when projected spending reaches the budget limit.



## 4. Notification Configuration



Email notifications were configured for the budget alerts.



An Azure Monitor Action Group was also configured separately with email, SMS, and voice notification actions.



The email notification test was successful. SMS and voice delivery were not independently verified.



## 5. Cost Monitoring



Azure Cost Management was used to review spending information.



At the time of the project review, the portal showed approximately $2 in cost.



Actual spending changes over time, so this figure represents an observation during the project rather than a permanent cost value.



## 6. Important Limitation



Azure budget alerts are notification mechanisms.



They do not automatically stop virtual machines, delete resources, or prevent additional spending when the budget threshold is reached.



Organizations need separate automation or operational controls if they want to take action when a budget is exceeded.



## 7. Business Benefits



1\. Better visibility into cloud spending.

2\. Early notification when spending approaches budget thresholds.

3\. Support for financial planning.

4\. Improved cost awareness among IT teams.

5\. A foundation for future cost optimization activities.



## 8. Learning Outcomes



Through this module, I learned:



\- How Azure Cost Management budgets work.

\- The difference between actual and forecasted cost alerts.

\- How budget thresholds are configured.

\- How notification recipients are configured.

\- Why budget alerts do not automatically stop resource consumption.

\- How cost monitoring supports cloud governance.



## 9. Conclusion



A monthly Azure budget and three notification thresholds were configured to demonstrate cost monitoring.



This module established a basic cost governance process and improved visibility into Azure spending.




