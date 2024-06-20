# alarm-craft

With modern architectures such as serverless and microservices, the number of resources managed in the cloud tends to increase, making monitoring a challenging task. `alarm-craft` is a tool designed to address this problem.

## Features

- **Bulk Generation**: Generates the necessary monitoring alarms in bulk with a single command.
- **Flexible Alarm Definition**: Allows flexible definition of alarm conditions, including metrics and thresholds.
- **Declarative Config**: Provides [declarative configurations](ConfigurationByExample) for monitoring targets using resource name or tag.
- **Integration with Your Deployment Pipeline**: A CLI tool written in Python that can be seamlessly [integrated](Automation) into the deployment pipeline.
- **DevOps**: By leveraging declarative configurations based on the tag strategy and integrating `alarm-craft` with the deployment pipeline, DevOps teams can automatically monitor newly deployed resources.

<a id="toc"></a>

## Table Of Contents

- [Quick Start](https://github.com/alarm-craft/alarm-craft#quick-start)
- [Command Line Options](CommandOptions)
- Configuration
    - [Configuration by Examples](ConfigurationByExample)
    - [Configuration Schema Specification](Configuration)
- [Supported Features](SupportedFeatures)
- [Permission & Credentials](Permissions-&-Credentials)
- [Environment Variables](Environment-Variables)
- [Automation / Integration with Resource Deployment](Automation)
