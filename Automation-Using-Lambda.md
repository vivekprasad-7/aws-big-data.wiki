Scenario-

User has Manual Excel files.
User wants to see Business insights from these manual files in PowerBI/QuickSight.
Solution

Create a team of Data Engineer
Create a team of BI Engineer
Automation Architecture

User Submit manual feeds to Amazon S3
Event Based S3 trigger performs file name validation
Scheduled lambda function runs to validate files(validation includes header name and position, data validation, datatype validation)
On validation failure, user notified via Email using AWS SNS and excel feed is archived to maintain history
If File validation passed, data is stored in RDS and excel feed is archived to maintain history
BI Engineer use RDS as source and create business dashboards.
