![](https://github.com/archanalytics/rDataQuality/blob/master/rDQLogoSM.png)[rDQ home](https://github.com/archanalytics/rDataQuality/wiki)｜[architecture](./rDQ-architecture)｜[design](./rDQ-design)｜[project](./rDQ-project-stages)｜[documentation](./rDQ-documentation)｜[contact](./how-to-contact-the-team)
***
### DQ user stories
The three user stories below, captured in the diagrams, illustrate a process  that uses data, and also the risks that the process does something wrong because of poorly managed data quality. The process can be anything from an operational process, a decision process, a performance report, a mathematical/predictive model, etc. 

In the first story, there is no data quality monitoring, and no awareness of the quality of data. The process is therefore at risk that bad data will negatively affect the outputs. This is a very bad place to be!

The second story shows how a _quality control_ can be implemented at the point where data is about to be used in the process. This is much better because now the process owner is aware of quality issues and can take action accordingly.

Note that quality controls can be introduced anywhere in the data flow, the closer to where data is created the better. But unless the data you use comes with trustworthy guarantees, it is always a good idea to test the quality of important data before you use it.

The third story shows the addition of a _data transformation and cleaning process_, where data recognised as bad or poor quality is automatically cleaned or replaced with good data, based on certain business rules stored in the rDQ engine. This is the best place to be because now the process can work correctly and produce reliable outputs. This module can also be used to move and transform data into new datasets.

### rDQ application architecture
In project stage 1 rDQ implements a set of modules that provide the data quality configuration, monitoring, and cleaning tools necessary to support the second and third stories. In stage 2 rDQ goes further, providing sophisticated tools to a data quality manager, such as dashboards and reports that monitor quality over time, and provide intelligent alerts to situations demanding specific attention. Stage 3 implements enterprise-level features such as multi-user support and system administration.
![](https://github.com/archanalytics/rDataQuality/blob/master/rDQComponents.PNG)
> [view larger image](https://github.com/archanalytics/rDataQuality/blob/master/rDQComponents.PNG?raw=true)

### rDQ technical architecture
rDQ's architecture is very simple. The entire rDQ application can be downloaded (free) to a computer, a PC or server, and run in single-user mode. From there it can be connected to, and monitor the quality of, unlimited processes and datastores. The application is built entirely in R, using only standard open source packages. The only technical pre-requisite is to have R installed on the computer. The **R language** has rapidly grown in popularity over the last few years, certainly in the data science and analyitics fields, and it runs on Windows and Unix, and possibly on other operating systems. rDQ implementation and updates are handled within R itself. 

### rDQ configuration
rDQ's flexible paramaterisation and configurability allows it to connect to and monitor pretty much any dataset, including flat files, database files, and datasets stored in bigdata clouds or lakes. The bottom line is that you should be able to use it for all your data quality needs.

### rDQ frontend / backend
rDQ has a front-end user interface developed in the R package Shiny. This provides the user access to all the component functionality, including dashboarding and some other capabilities. However all of the data quality functions can be used directly in the R environment, allowing rDQ to be integrated with other applications jobs. Functions can also be 'wrapped' for integration into non-R environments. In other words, you can utilise the power of rDQ in pretty much any situation.

### Advanced rDQ
The second stage of rDQ implementation delivers advanced quality management and reporting. The third stage introduces  multi-user capabilities, application performance monitoring, and other features that are more likely to be of interest to larger scale deployments. Stage 3 is the rDQ Enterprise Edition. It is likely that the enterprise edition will need commercial support, and will therefore be made available on a paid basis. **But** we are 100% commited to keeping the core rQD application, delivered in stages 1 and 2, _completely free for all time_.

### rDQ Scenario 1 - Business process with no data quality management
![rDQ business process](https://github.com/archanalytics/dataquality/blob/master/Process-no-dq.JPEG?raw=true)
> [view larger image](https://github.com/archanalytics/dataquality/blob/master/Process-no-dq.JPEG?raw=true)
***

### rDQ Scenario 2 - Business process with data quality management
![rDQ process with data quality management](https://github.com/archanalytics/dataquality/blob/master/Process-dq.JPEG?raw=true)
> [view larger image](https://github.com/archanalytics/dataquality/blob/master/Process-dq.JPEG?raw=true)
***

### rDQ Scenario 3 - Business process with data quality management, transformation and cleaning
![rDQ process with data quality management, transformation and cleaning](https://github.com/archanalytics/rDataQuality/blob/master/rdq_transform.PNG?raw=true)
> [view larger image](https://github.com/archanalytics/rDataQuality/blob/master/rdq_transform.PNG?raw=true)