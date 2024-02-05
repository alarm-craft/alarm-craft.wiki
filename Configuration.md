# Schema definition of `alarm-craft` config file

## Properties

- **`globals`** *(object)*: global configs applied for the target resources. Cannot contain additional properties.
  - **`alarm`** *(object)*: global alarm configs. Cannot contain additional properties.
    - **`alarm_name_prefix`** *(string)*: prefix of alarms created by the alarm-craft. Default: `"alarm-craft-autogen-"`.
    - **`alarm_actions`** *(array)*: List of SNS Topic ARN to set to [OKActions](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/aws-resource-cloudwatch-alarm.html#cfn-cloudwatch-alarms-okactions), [AlarmActions](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/aws-resource-cloudwatch-alarm.html#cfn-cloudwatch-alarms-alarmactions), [InsufficientDataActions](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/aws-resource-cloudwatch-alarm.html#cfn-cloudwatch-alarms-insufficientdataactions).
      - **Items** *(string)*
    - **`default_alarm_params`**: default alarm parameters. Refer to *[#/definitions/alarm_params](#definitions/alarm_params)*.
    - **`alarm_tagging`**: tags added to alarms created by the alarm-craft. Refer to *[#/definitions/tags](#definitions/tags)*.
  - **`resource_filter`** *(object)*: Cannot contain additional properties.
    - **`target_resource_name_pattern`** *(string)*: regular expression to filter by the name of resources.
    - **`target_resource_tags`**: tag(s) to filter the resources. giving two or more tags requires having all specified tags. Refer to *[#/definitions/tags](#definitions/tags)*.
  - **`api_call_intervals_in_millis`** *(integer)*: interval to call the CloudWatch Service APIs. the maximum number of requests are restricted 9TPS for DescribeAlarms and 3TPS for PutMetricAlarm/DeleteAlarms by [Service Quota](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/cloudwatch_limits.html). Default: `"334 (ms)"`.
- **`resources`** *(object)*: configs for target resources and its alarms. Cannot contain additional properties.
  - **`^[\-0-9A-Za-z]*$`**: arbitrary key with individual config for target resources and its alarms. Refer to *[#/definitions/resource_config](#definitions/resource_config)*.
## Definitions

- <a id="definitions/resource_config"></a>**`resource_config`** *(object)*: configs for target resource. Cannot contain additional properties.
  - **`target_resource_type`**: Refer to *[#/definitions/target_resource_type](#definitions/target_resource_type)*.
  - **`target_resource_name_pattern`** *(string)*: regular expression to filter by the name of resources. global config will be overridden.
  - **`target_resource_tags`**: tag(s) to filter the resources. giving two or more tags requires having all specified tags. global config will be merged. Refer to *[#/definitions/tags](#definitions/tags)*.
  - **`alarm`** *(object, required)*: Cannot contain additional properties.
    - **`namespace`** *(string)*: namespace of the metric if you monitor a custom metric. The default is namespace of the [Metrics published by AWS Services](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/aws-services-cloudwatch-metrics.html).
    - **`metrics`** *(array, required)*: name of the metric. refer [Metrics published by AWS Services](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/aws-services-cloudwatch-metrics.html). Length must be at least 1.
      - **Items** *(string)*
    - **`alarm_param_overrides`** *(object)*: alarm params for metric. specify the metrics name as a key. Cannot contain additional properties.
      - **`^[0-9A-Za-z]*$`**: Refer to *[#/definitions/alarm_params](#definitions/alarm_params)*.
- <a id="definitions/alarm_params"></a>**`alarm_params`** *(object)*: alarm parameters. refer to [params of AWS::CloudWatch::Alarm](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cloudwatch-alarm.html#aws-resource-cloudwatch-alarm-properties). Cannot contain additional properties.
  - **`Statistic`** *(string)*
  - **`Period`** *(integer)*
  - **`EvaluationPeriods`** *(integer)*
  - **`Threshold`** *(integer)*
  - **`ComparisonOperator`** *(string)*: Must be one of: `["GreaterThanOrEqualToThreshold", "GreaterThanThreshold", "GreaterThanUpperThreshold", "LessThanLowerOrGreaterThanUpperThreshold", "LessThanLowerThreshold", "LessThanOrEqualToThreshold", "LessThanThreshold"]`.
  - **`TreatMissingData`** *(string)*
- <a id="definitions/tags"></a>**`tags`** *(object)*: Cannot contain additional properties.
  - **`^[0-9A-Za-z.:+=@_/-]*$`** *(string)*: tag key. refer [Tag naming convensions](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html#tag-conventions).
- <a id="definitions/target_resource_type"></a>**`target_resource_type`** *(string)*: type of target resource. Must be one of: `["lambda:function", "states:stateMachine", "apigateway:restapi", "apigateway:apis", "sns:topic", "sqs:queue", "events:rule", "scheduler:schedule-group"]`.
