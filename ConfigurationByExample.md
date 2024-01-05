# Configuration By Examples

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

