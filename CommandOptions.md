# Usage

```bash
alarm-craft [options]
```

## Command Line Options

|Options|Description|
|-|-|
|`-f`, `--no-confirm-changeset`|Specify this option to update alarms without [confirming changeset](#confirm-changeset).|
|`-n`, `--notification-topic-arn` NOTIFICATION_TOPIC_ARN[,NOTIFICATION_TOPIC_ARN...] |A list of Topic ARNs to notify alarms. This list is combined with a specified Topics in [config file](#configuration-schemas)|
|`-c`, `--config-file` CONFIG_FILE|Specify this option to load a path of [config file](Configuration). Otherwise it attempts to load `alarm-config.[yaml\|yml\|json]`|
|`-u`, `--update-existing-alarms`|Specify this option to update the properties of an existing alarm. The default behavior is not to update existing alarms.|

## Console Output

<a id="confirm-changeset"></a>

## Confirming Changeset

The "Change Set" lists existing alarms and those to be created or deleted.  
The list of alarms is marked with a change indicator at the beginning of each line.
The following is a table of change indicators.

|Mark|Description|
|-|-|
|`+`|Addition|
|`-`|Deletion|
|` `(blank)|No Change (in case that `-u` or `--update-existing-alarms` are not specified)|
|`U`|Update (in case that `-u` or  `--update-existing-alarms` are specified)|

### Example changeset output


* `ApproximateNumberOfMessagesVisible` and  `ApproximateAgeOfOldestMessage` of `sqsqueue-1` are marked for deletion.  
* `ExecutionsFailed` of `sfn-1`, `5XXError` and `4XXError` of `apigateway-1` are marked for addition.
* All other alarms remain unchanged.

```
- alarm-sqsqueue-1-ApproximateNumberOfMessagesVisible
- alarm-sqsqueue-1-ApproximateAgeOfOldestMessage
  alarm-sqsqueue-2-ApproximateNumberOfMessagesVisible
  alarm-function-1-Errors
  alarm-function-1-Throttled
  alarm-function-2-Errors
+ alarm-sfn-1-ExecutionsFailed
+ alarm-apigateway-1-5XXError
+ alarm-apigateway-1-4XXError
```