Welcome to the IntegrityPerformanceTool wiki!

## Project goal: 
To create a java application which can read the "Server Statistics" and "Server Metrics" files output by the PTC Integrity Lifecycle Manager's Intgrity Server. Once the files are read, the data is stored into a data model, and available for further data manipulation, analysis, as well as output to configurable reporting technologies. 

## Background:
The PTC Integrity Lifecycle Manager application provides the ability to output the performance of the Integrity Server. Data representing this information is obtained via the "Server Statistics" and "Server Metrics" tools, which output textual or comma-separated-value files containing the statistics and metrics ([more information](http://www.moonshotdev.com/?p=81)). However, one major source of difficulty in utilizing the statistics and metrics files is their large size which requires a lot of evaluation and reorganization before the data can be viewed in a report format. At the time of file generation, only statistics and metrics for a defined period of time are collected, and past performance is not provided for evaluation or change in performance over time. Additionally, the poor organization and variable presentation of the metrics file makes gathering and understanding changes in the metrics very difficult and time consuming. 

The java application to be created should remove these hurdles in gathering, understanding, and presenting the data provided in the statistics and metrics files by automating the data retrieval and organization process. Once organized into a basic data model, the data will then be available and manageable through an API which supports further statistics analysis within the program. Additionally, the ability to store and leverage past statistics will be available for more powerful performance analysis of the Integrity Server. Reports will be output from the application as the final result.

### Data Model:
The two most basic data model objects will be the:
* **IntegrityStatisticBean** - Object containing data about a single entry to the Server Statistics file. This object maintains the statistic state via instance variables and provides methods to access or interact with the state.
* **IntegrityMetricBean** - Object abstracting a single metric in the Server Metrics file. This object maintains the metric state via instance variables and provides methods to access or interact with the state.

Groupings of these objects can then be organized into:
* **StatisticsCollection** - Object containing one or more IntegrityStatisticBean object, with instance variables to describe the object's state and methods available for accessing, manipulating, or interacting with the collection's data. StatisticsCollection objects are capable of holding any grouping of IntegrityStatisticBean objects desired and impose no restrictions on the types of statistics that can be held together in a group. A single IntegrityStatisticBean can be added to any number of StatisticsCollection items as needed.
* **MetricsCollection** - Object fulfilling the same purpose as the StatisticsCollection object, but for IntegrityMetricBean objects.

Once data exists in the form of StatisticsCollection and MetricsCollection objects, there will exist further classes for conducting statistical analysis, saving the output for future statistical comparison, as well as comparison to any historical data saved in this manner. Ultimately, a configurable Reporting class will exist to output the data model into custom reports and presentations for easy evaluation.

