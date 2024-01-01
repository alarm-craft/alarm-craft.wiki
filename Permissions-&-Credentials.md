# Permission

The `alarm-craft` needs permission to execute the below actions.

```json
"Action": [
  "resourcegroupstaggingapi:GetResources",
  "apigateway:Get",
  "cloudwatch:DescribeAlarms",
  "cloudwatch:PutMetricAlarm",
  "cloudwatch:DeleteAlarms",
  "tag:GetResources"
]
```

For running on a computing resource like EC2 Instance, CodeBuild or others, attach an IAM Policy allowing above actions.  
For running on your local computer etc, you must have those permission. See [Credentials](#Credentials) to setup.

# Credentials

The `alarm-craft` runs with [boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html).  
There are several ways to setup your credential. See [Credentials](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html).
