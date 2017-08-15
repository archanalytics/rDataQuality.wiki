### Design overview
There are three user stories below, captured in the three diagrams of a process that uses data. In the first story, there is no data quality monitoring, and no awareness of the quality of data. The process is therefore at risk that bad data will negatively affect the process outputs.This is a bad place to be!
The second story shows how a quality control can be implemented at the point where data is used in the process. This is much better because now the process owner is aware of quality issues and can take action accordingly.
The third story shows the addition of a data cleaning process, where bad data is automatically cleaned or replaced with good data, based on certain cleaning rules stored in the rDQ engine. 

rDQ implements a set of modules that provide the data quality configuration, monitoring, and cleaning tools necessary to support the second and third stories. rDQ goes further still, providing sophisticaed tools to a data quality manager, such as dashboards and reports that monitor quality over time, anbd provide intelligent alerts to situations demanding specific attention.

### rDQ Architecture
rDQ's technical architecture is very simple. The entire rDQ application can be downloaded (free) to a computer, a PC or server, and run in single-user mode. From there it can be connected to, and monitor the quality of, unlimited processes and datastores. The application is built entirely in R, using only standard open source packages. The only technical pre-requisite is to have R installed on the computer. rDQ implementation and updates are handled within R itself. 

rDQ can be connected to and monitor pretty much any dataset, including flat files, database files, and datasets stored in bigdata clouds or lakes.

rDQ has a front-end user interface developed in Shiny, which provides the dashboarding and some other capabilities. However most of the data quality functions can be integrated on the backend, i.e. directly into your R functions and code. This enables you to extend your own applications to include data quality monitoring and cleaning.

The second and third stages of rDQ development will introduce multi-user capabilities, application performance monitoring, and other features that are more likely to be of interest to larger scale deployments. It is likely that we will need some commercial support on these stages of the project, and so a few of these more advanced features are likely to be made available on a paid basis. **But** we are 100% commited to keeping the core rQD application _completely and utterly free for all time_.

### rDQ Scenario 1 - Business process with no data quality management
![rDQ business process](https://github.com/archanalytics/dataquality/blob/master/Process-no-dq.JPEG?raw=true)
> [view larger image](https://github.com/archanalytics/dataquality/blob/master/Process-no-dq.JPEG?raw=true)
***

### rDQ Scenario 2 - Business process with data quality management
![rDQ process with data quality management](https://github.com/archanalytics/dataquality/blob/master/Process-dq.JPEG?raw=true)
> [view larger image](https://github.com/archanalytics/dataquality/blob/master/Process-dq.JPEG?raw=true)
***

### rDQ Scenario 3 - Business process with data quality management and cleaning
![rDQ process with data quality management and cleaning](https://github.com/archanalytics/dataquality/blob/master/Process-dq-clean.JPEG?raw=true)
> [view larger image](https://github.com/archanalytics/dataquality/blob/master/Process-dq-clean.JPEG?raw=true)