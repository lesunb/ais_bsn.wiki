## Experiments

_Describe here the goal of the performance experiments. Some help: "Our goal here is to understand the impact of executing the runtime monitors alongside the BSN."_

The general goal -> the desing goal -> each experiment goal

These experiments aim to evaluate the performance and efficiency of our implementation. So, we designed two experiments for each point. The performance test will help us understand the impact of having runtime monitors running alongside the BSN. On the other hand, the efficiency test will show how worthy(trustworthy) the implementation is in catching systems faults.

For performance, we will check how much CPU and Memory the runtime monitors use in several configurations. In comparison, for efficiency, we will show how and when the monitors catch faults that will not be seen by the user without them.

Four properties were selected to monitor to design these tests. Any failure in the properties will have an impact on the system's output. They are:
- P7: Whenever a sensor node has collected data, the bodyhub will eventually process it.
- P8: Whether the sensor node has collected some data, eventually the badyhub will persist it.
- P9: Whenever a sensor node has sent data, the bodyhub will eventually process low, moderate, or high data.
- P10: Whether the bodyhub has process some data, it eventually will detect a new patient's health status.

We designed four observers to monitor each property. 

### Experimental Setup

̣_Describe here the experiments. Present the tools used, computer specifications, how the bsn was configured (first what is common between scenarios then how the bsn is configured for each of the scenarios)_

̣_Describe how to obtain the results as they will be shown in the next section_

### Results

̣_Describe here how much memory and CPU does the BSN consume (without monitors!!!!)_

_Describe here how much memory and CPU each property consume, it can be the table from the .xls_

_Describe here how much memory and CPU all of the properties together consume_

### How to reproduce our results?

_Step by step on how to execute the bsn or point to the readme and discuss it here._
