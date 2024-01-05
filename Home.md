# alarm-craft

[![Python - Version](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg?logo=python&style=flat)](https://www.python.org/downloads/)
[![PyPI - Version](https://img.shields.io/pypi/v/alarm-craft)](https://pypi.org/project/alarm-craft/)
[![PyPI - License](https://img.shields.io/pypi/l/alarm-craft)](https://pypi.org/project/alarm-craft/)
![aws](https://img.shields.io/badge/-Amazon%20Web%20Services-232F3E.svg?logo=amazon-aws&style=flat)

----

In modern architectures such as serverless and microservices, the number of cloud-managed resources tends to grow, making monitoring a challenging task. `alarm-craft` is a tool designed to address this issue.

## Features

- **Bulk Generation**: Generates the necessary monitoring alarms in bulk with a single command.
- **Declarative Config**: Provides a [declarative config](Configuration) to specify monitoring targets using resource names or tags.
- **Flexible Condition Definition**: Allows flexible definition of alarm conditions, including metrics and thresholds.
- **Integration with Your Deployment Pipeline**: A CLI tool written in Python that [integrates](Automation) seamlessly into your deployment pipeline.

## Installation

alarm-craft works with Python 3.9 or above. Install it using the following command:

```bash
pip install alarm-craft
```

## Usage
Basic usage involves a command like the following:

```bash
alarm-craft --config-file alarm-config.json
```

For detailed instructions and information on configuring the tool, refer to the following contents.


## Table Of Contents

- [Quick Start](https://github.com/ryo-murai/alarm-craft#quick-start)
- [Command Line Options](CommandOptions)
- Configuration
    - [Configuration by Examples](ConfigurationByExample)
    - [Configuration Schema Specification](Configuration)
- [Supported Features](SupportedFeatures)
- [Permission & Credentials](Permissions-&-Credentials)
- [Environment Variables](Environment-Variables)
- [Automation / Integration with Resource Deployment](Automation)
