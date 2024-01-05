# Supported Features

## Target Resources

|Service|Resource|[target_resource_type](Configuration#definitions%2Fresource_config)|Dimensions|
|-|-|-|-|
|Lambda|Function|`"lambda:function"`|[`FunctionName`](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics.html#monitoring-metrics-console)|
|Step Functions|StateMachine|`"states:stateMachine"`|[`StateMachineArn`](https://docs.aws.amazon.com/step-functions/latest/dg/procedure-cw-metrics.html#cloudwatch-step-functions-execution-metrics-dimensions)|
|SNS|Topic|`"sns:topic"`|[`TopicName`](https://docs.aws.amazon.com/sns/latest/dg/sns-monitoring-using-cloudwatch.html#sns-metric-dimensions)|
|SQS|Queue|`"sqs:queue"`|[`QueueName`](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html#sqs-metric-dimensions)|
|EventBridge|Rule|`"events:rule"`|[`RuleName`](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-monitoring.html#eb-metrics-dimensions)|
|API Gateway|Rest API|`"apigateway:restapi"`|[`ApiName`](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-metrics-and-dimensions.html#api-gateway-metricdimensions)|

### Target Resources planned to support 

* API Gateway HTTP API
* DynamoDB Table, Global Secondary Index
* EventBridge Scheduler Schedudle Group


### Target Resources **NOT** Planned to support
* **S3 Bucket**: [Metrics filter](https://docs.aws.amazon.com/AmazonS3/latest/userguide/metrics-configurations-filter.html) allows you to monitor  buckets with a specified prefix, tags or access points. It is a standard  feature provided by AWS and is similar in concept to `alarm-craft`.

## Alarm Type
Only [Metric Alarm](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/APIReference/API_MetricAlarm.html) is supported.  [Composite Alarm](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html) is NOT supported.
