Serverless Platform need to calculate your optimization.
But, It's not easy because logs in AWS CloudWatch do not provide readability.
So you can search a log your-self using query in AWS CloudWatch Insight.
```
fields @billedDuration, @memorySize, @message, isempty(@initDuration) as coldStart, isempty(@billedDuration) as billing
| filter coldStart = 1
| filter billing = 0
| sort @timestamp desc
| limit 100
```