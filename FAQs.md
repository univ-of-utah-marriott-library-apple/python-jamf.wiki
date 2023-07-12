Here, we aim to compile a list of frequently asked questions (FAQs) regarding `python-jamf`. This section will provide answers and information to address some of the common queries you may have about this tool.

## How do I find which version of `python-jamf` I am using?

To obtain the version of `python-jamf` installed, execute the following command:

`jctl --version
`
The output will be similar to the following:

```
jctl --version
jctl 1.1.19
python_jamf 0.8.3 (0.8.3 required)
```

This command will display the version of `python-jamf` along with any relevant information, such as the required version for proper functionality.

## How do I find out all the `python-jamf` available options?

Since `python-jamf` is a Python library and doesn't have a dedicated man page or help documentation, you can refer to its project's official website or GitHub repository for information on the available options and functionality. The documentation should provide detailed explanations, usage examples, and descriptions of the various features and methods provided by the `python-jamf` library.

## Where are the logs?

`python-jamf` is a Python library and can support 

`python-jamf` is a specific Python library that provides a set of tools and functions for interacting with Jamf Pro, a popular device management platform for Apple devices. With` python-jamf`, MacAdmins (or developers) can automate and streamline administrative tasks related to managing Apple devices, such as macOS and iOS devices, within an organization.

By default, `python-jamf` logs information to the console. However, MacAdmins (or developers) have the flexibility to configure the logging output to different destinations, such as files or external log management systems, by utilizing the logging configuration options provided by the Python logging module. Python includes a logging module in its standard library, which offers a versatile framework for generating log messages within Python programs. However, due to prioritization and constraints in terms of time and resources, we have not dedicated efforts to support logging with `python-jamf` so far.

If you consider this feature to be crucial, please submit an issue on the GitHub repository. We will make an attempt to address this functionality in the future.