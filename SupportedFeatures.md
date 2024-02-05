# Supported Features

## Target Resources 

### Resources and Alarm Dimensions

|Service|Resource|[target_resource_type](Configuration#definitions%2Fresource_config)|Namespace|Dimensions|
|-|-|-|-|-|
|Lambda|Function|`"lambda:function"`|AWS/Lambda|[`FunctionName`](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics.html#monitoring-metrics-console)|
|API Gateway|Rest API|`"apigateway:restapi"`|AWS/ApiGateway|[`ApiName`](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-metrics-and-dimensions.html#api-gateway-metricdimensions)|
|API Gateway|Http API|`"apigateway:apis"`|AWS/ApiGateway|[`ApiId`](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-metrics.html)|
|Step Functions|StateMachine|`"states:stateMachine"`|AWS/States|[`StateMachineArn`](https://docs.aws.amazon.com/step-functions/latest/dg/procedure-cw-metrics.html#cloudwatch-step-functions-execution-metrics-dimensions)|
|SNS|Topic|`"sns:topic"`|AWS/SNS|[`TopicName`](https://docs.aws.amazon.com/sns/latest/dg/sns-monitoring-using-cloudwatch.html#sns-metric-dimensions)|
|SQS|Queue|`"sqs:queue"`|AWS/SQS|[`QueueName`](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html#sqs-metric-dimensions)|
|EventBridge|Rule|`"events:rule"`|AWS/Events|[`RuleName`](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-monitoring.html#eb-metrics-dimensions)|
|EventBridge Scheduler|Schedule Group|`"scheduler:schedule-group"`|AWS/Scheduler|[`ScheduleGroup`](https://docs.aws.amazon.com/scheduler/latest/UserGuide/monitoring-cloudwatch.html#monitoring-cloudwatch-dimensions)|


### Limitations
#### Common
* As a monitoring target, the resource without any tags are not supported. The `alarm-craft` retrieve monitoring targets through the [resourcegroupstaggingapi:GetResources](https://docs.aws.amazon.com/resourcegroupstagging/latest/APIReference/API_GetResources.html) API, which returns only tagged resources.

#### API Gateway **Http** API
* `target_resource_name_pattern` effects to the `ApiId`, not to the `ApiName`.

#### API Gateway **Rest** API
* `ApiName` containing non-ASCII characters is not supported. The `alarm-craft` does not support [the way API Gateway handles it](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-metrics-and-dimensions.html#api-gateway-metricdimensions). 
    > API Gateway removes non-ASCII characters from the ApiName dimension before sending metrics to CloudWatch. If the APIName contains no ASCII characters, the API ID is used as the ApiName.



### Target Resources **NOT** Planned to support
* **S3 Bucket**: [Metrics filter](https://docs.aws.amazon.com/AmazonS3/latest/userguide/metrics-configurations-filter.html) allows you to monitor  buckets with a specified prefix, tags or access points. It is a standard  feature provided by AWS and is similar in concept to `alarm-craft`.

## Alarm Type
Only [Metric Alarm](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/APIReference/API_MetricAlarm.html) is supported.  [Composite Alarm](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html) is NOT supported.
