## Experiments

The system immunity must pay the cost of monitoring the system goals fulfillment. Therefore, we designed experiments that account for the performance of the implemented runtime monitors (Experiment 1) and such monitors' efficiency (Experiment 2). Our experiments run on top of the BSN ([Body Sensor Network]()), a system used to monitor the health status through sensors attached to a patient. Following the design process discussed in our paper, we have implemented the augmented observer's automata in the BSN [link to the code!](https://github.com/lesunb/ais_bsn/) representing four properties that must be satisfied continuously to fulfill the system goals:

- P1: *Between the sensor's battery being ON and OFF, in response to the sensor collecting data, the body hub will eventually process it.*
- P2: *Between the sensor becoming AVAILABLE and becoming UNAVAILABLE, if sensor COLLECTING data has occurred, then in response, the body hub will eventually PERSIST the data.*
- P3: *Between the sensor being READY and having SENT data, in response to COLLECTING data, the sensor will assure that DATAINRANGE is reached.*
- P4: *Between the bodyhub's battery being ON and OFF, in response to the bodyhub PROCESSING data, the body hub will eventually DETECT a new patient health status.*

̣_The properties IDs are defined w.r.t the goals/tasks from the goal model_

With the designed four observers to monitor each property, we have monitored three sensors (ECG, Oximeter, and Thermometer) and the Body Hub, which aggregates the sensors' data. Properties P1, P2, and P3 are specific to the sensor's data. The systems will then have nine runtime monitors (three properties monitors for each sensor) plus one more monitor for P4. They are totaling ten runtime monitors.

### Experimental Setup

̣_Describe here the experiments. Present the tools used, computer specifications, how the bsn was configured (first what is common between scenarios then how the bsn is configured for each of the scenarios)_

These experiments aim to evaluate the performance and efficiency of a set of runtime monitors used to analyze the BSN. The performance test will help us understand the impact of having runtime monitors running alongside the BSN. On the other hand, the efficiency test will show how worthy the implementation is in catching systems faults.

For performance, we will check how much CPU and Memory the runtime monitors use in several configurations. In comparison, for efficiency, we will show how and when the monitors catch faults that will not be seen by the user without them.

The experiments were executed in an Intel Core I7-3520M @ 2.90GHz x 4 with 8 GB of RAM running Ubuntu 18.04.5.
We used some tools to help us to run the test. They are:
- (ROS)[https://www.ros.org/] is the framework used.
- (Stacer)[https://github.com/oguzhaninan/Stacer] to capture CPU and memory consumption.

̣_Describe how to obtain the results as they will be shown in the next section_

To run our experiments, first, we have to set up the environment by installing ROS and downloading the source code as described in our ReadMe. We have several scripts to run each designed test, so follow the instructions in the later section.

̣_This is not good. Please write an appropriate introduction to this section._

Experiment 1

For performance measurement, the program Stacer collect data in the following method:

1) The BSN-related modules are executed for 2 minutes. To compute the BSN resource usage, we collect five samples (every 24 seconds) of the sum of each component's resident memory and CPU usage, and we calculate its average. The total average and standard deviation are then calculated based on ten executions of this step.
2) The BSN is executed along with ten runtime property analyzers, 3 for properties P1-P3 and one for property P4, for 2 minutes. To compute the property analyzer's resource usage, we collect five samples (every 24 seconds) of the sum of resident memory and CPU usage related to the property analyzer and calculate its average. The total average and standard deviation are then calculated based on ten executions of this step.
3) We use the numbers from 1) and 2) to measure the impact on performance.


Experiment 2

Our goal for efficiency measurement will be to stress the system with the noise injection layer and show that the system would fail to achieve its goal without the runtime monitors. However, the user would not notice it without a thorough analysis of the system outputs (information usually printed in the terminal, such as emergency detected and others). For this scenario, we must collect the system's outputs). To achieve this goal, we produce logs from both BSN and the property analyzer. 

To verify if the properties are being properly monitored, we execute two possible configurations:
1) We execute the BSN and collect its outputs in a log.
2) We execute the BSN with its property analyzers for 30 seconds. We use a noise injector to inject mild damage (squared curve with 30% amplitude) on all executing sensors and the bodyhub for 30 seconds more.

We then use the logs produced from both configurations to produce a graph of events in time. Differences in these graphs should be sufficient to show that one would not perceive a failure without the property analyzer in that instant.

### Results

Experiment 1

- Average memory usage of BSN without the runtime analyzer: 549.45 ± 0.49 (MB)
- Average CPU usage of standalone BSN without the runtime analyzer: 20.15 ± 1.51 (%)


| Property |    Mem (MB)   |   CPU (%)  |
|:--------:|:-------------:|:----------:|
| P1       | 224.47±43.66  | 2.83±0.29  |
| P2       | 211.33±14.54  | 2.76±0.1   |
| P3       | 185.21±43.59  | 2.68±0.12  |
| P4       |  61.87±14.6   | 0.88±0.09  |

The table above show the Mem and CPU individual consumption of each property analyzer. The data is shown as _Mean ± Standard Deviaion_.


### How to reproduce our results?

We have created bash scripts for the reproduction of Experiment 2. 
To execute these scripts, just go to the base folder of this experiment and run: ``` bash exp2_pX.sh``` (Where the X value after the p ranges for 1 to 4, according to the property being monitored.)
Example (for property 1):
``` bash exp2_p1.sh```

The base folder for the log files should be available on src/diagnostics/logs/

The logs from the execution of step 2.1 will be available in /sensors/noiseless and /centralhub/noiseless

The logs from the execution of step 2.2 will be available in /sensors/ /centralhub/ and /observer


