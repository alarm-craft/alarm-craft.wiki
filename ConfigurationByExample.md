## Example config files
See [config-min-sample.json](https://github.com/ryo-murai/alarm-craft/blob/main/config-min-sample.json) for minimal case or [config-sample.json](https://github.com/ryo-murai/alarm-craft/blob/main/config-sample.json) for more complex case.   

## Configuration Schema Specification
For complete configuration specification, refer [Configuration](Configuration).

## Examples

### Filter by resource name

* `target_resource_name_pattern`: give a filter string in [regular expression](https://docs.python.org/3.9/library/re.html).
```json
  "resources": {
    "lambda": {
      "target_resource_name_pattern":  "^abc-(prod|stage|dev)-",
      ... (omit)
```

### Filter by tag(s)

* `target_resource_tags`
```json
  "resources": {
    "lambda": {
      "target_resource_tags": {
        "Owner": "mydivision"
      },
      ... (omit)
```

