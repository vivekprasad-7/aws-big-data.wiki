## Scenario

User has Manual Excel files and
User wants to see Business insights from these manual files in PowerBI/QuickSight.

##### Solution

1. Create a team of Data Engineer
2. Create a team of BI Engineer

##### Automation Architecture

1. User Submit manual feeds to Amazon S3
2. Event Based S3 trigger performs file name validation
3. Scheduled lambda function runs to validate files(validation includes header name and position, data validation, datatype validation)
4. On validation failure, user notified via Email using AWS SNS and excel feed is archived to maintain history
5. If File validation passed, data is stored in RDS and excel feed is archived to maintain history
6. BI Engineer use RDS as source and create business dashboards, refresh interval twice for 1 week in a month 

##### Challenge
1. Logic to develop- (multiple excel feeds has 1 target) and (1 excel has 1 target)  
 