## Experiments

The system immunity must pay the cost of monitoring the system goals fulfillment. Therefore, we designed experiments that account for the performance of the implemented runtime monitors (Experiment 1) and such monitors' efficiency (Experiment 2). Our experiments run on top of the BSN ([Body Sensor Network](https://github.com/lesunb/ais_bsn/)), a system used to monitor the health status through sensors attached to a patient. Following the design process discussed in our paper, we have implemented the augmented observer's automata in the BSN representing four properties that must be satisfied continuously to fulfill the system goals:

- P1: *Between the sensor's battery being ON and OFF, in response to the sensor collecting data, the body hub will eventually process it.*
- P2: *Between the sensor becoming AVAILABLE and becoming UNAVAILABLE, if sensor COLLECTING data has occurred, then in response, the body hub will eventually PERSIST the data.*
- P3: *Between the sensor being READY and having SENT data, in response to COLLECTING data, the sensor will assure that DATAINRANGE is reached.*
- P4: *Between the bodyhub's battery being ON and OFF, in response to the bodyhub PROCESSING data, the body hub will eventually DETECT a new patient health status.*

With the designed four observers to monitor each property, we have monitored three sensors (ECG, Oximeter, and Thermometer) and the Body Hub, which aggregates the sensors' data. Properties P1, P2, and P3 are specific to the sensor's data. The systems will then have nine runtime monitors (three properties monitors for each sensor) plus one more monitor for P4. They are totaling ten runtime monitors.

### Experimental Setup

These experiments aim to evaluate the performance and efficiency of a set of runtime monitors used to analyze the BSN. The performance tests shed light on the impact of runtime monitoring applied to the BSN and the efficiency tests validate the importance of our augmented observers in a safety-critical system as the BSN.

Experiment 1

We used [Stacer](https://github.com/oguzhaninan/Stacer) to collect data for performance measurement, in three phases:

1) First, we need to know how much resources the BSN consumes. To compute the BSN (the three sensors plus bodyhub) resource usage, we run the BSN ten times for 2 minutes. Then we collect five samples (every 24 seconds) for each run. The collected sample is the sum of each component's resident memory and CPU usage. The average of the ten runs is the calculated BSN consumption.

2) To know how expensive the runtime monitors are, we execute the BSN along with ten runtime property analyzers, 3 for properties P1-P3 and one for property P4, for 2 minutes. Getting only the monitors' usage, we collect five samples (every 24 seconds) of the sum of resident memory and CPU usage related to the property analyzer and calculate its average. The total average and standard deviation are then calculated based on ten executions of this step.

3) Using the Stacer, we could monitor each process regard to each property. However, as we do not run the BSN in a dedicated machine, we can face any concurrent events that influence our results. So, we show the impact of having runtime monitors as a percentage: each property monitor's consumption by BSN consumption.

Experiment 2

Our goal for efficiency measurement is to stress the system with the noise injection layer and show that it would fail to achieve its goal without the runtime monitors. However, the user would not notice it without a thorough analysis of the system outputs (information usually printed in the terminal, such as emergency detected and others). For this scenario, we must collect the system's outputs. To achieve this goal, we produce logs from both BSN and the property analyzer. 

In order to test the implementation, we propose two questions:
 
- Are the monitors detecting the errors we want to detect?

- By how much the monitors are helping the system errors to be detected? 

We consider different scenarios since the BSN already has some protections in terms of data collection and battery usage. The following list contains the scenarios for each property:

1) For properties P1 and P2, we execute the BSN along with the monitors for each property and use a noise injector to inject mild damage into the sensor (square curve with an amplitude of 0.3, frequency of 0.25 Hz) for 5 minutes. In order for the monitors to detect the errors, we use the already implemented sensors from the BSN. These sensors are able to detect data out of range and then proceed to collect again, without sending the wrong value.

2) For property P3, we execute the BSN, along with the monitor for property P3 and the noise injector with the same specification as 1 for 5 minutes. Note that, if the sensors being executed remained the same as in the first two properties, we wouldn't be able to test the monitor, because all out-of-range data would be discarded before being sent by the sensor. In order to change that, we configure the sensors to send the wrongly collected data anyway. This can be seen as a simulation of sensors that don't have such a feature being used in the BSN since the data verification part of the sensor can vary from manufacturer to manufacturer.

3) For property P4, we execute the BSN, along with the monitor for property P4 for 5 minutes. Since the apply_noise method is not yet implemented, in order to test the monitor properly, we modify the value of the bodyhub's battery consumption so that the bodyhub can now turn off between the stages of processing the data and detecting the user's health status. This can be seen as a scenario in which the battery is degraded to the point of losing more power than usual.

For each of these properties, we collect log files in order to determine if the monitors are being useful in detecting errors that are present in the system, however, were not detected before. In order to calculate the usefulness of the monitors, we collect the number of errors collected by each monitor, as well as the number of errors collected by the sensors or bodyhub without the help of external modules and divide it for the number of executions (e.g. for P1: times that the data was collected and processed). We then subtract both values and compare them in order to get how much are the monitors helping with the error detection.

Note that the use of the term "errors" in the description is loosely used, and the meaning will be better explored in the results.

### Results

The experiments were executed in an Intel Core I7-3520M @ 2.90GHz x 4 with 8 GB of RAM running Ubuntu 18.04.5.

Experiment 1

- Average memory usage of BSN without the runtime analyzer: 549.45 ± 0.49 (%)
- Average CPU usage of standalone BSN without the runtime analyzer: 20.15 ± 1.51 (%)


| Property |    Mem (%)    |   CPU (%)  |
|:--------:|:-------------:|:----------:|
| P1       |  40.85±7.95   | 2.83±0.29  |
| P2       |  38.46±2.65   | 2.76±0.1   |
| P3       |  33.71±7.93   | 2.68±0.12  |
| P4       |  11.26±2.66   | 0.88±0.09  |

The table above shows the Mem and CPU individual consumption of each property analyzer. The data is shown as _Mean ± Standard Deviaion_.

Experiment 2

For properties P1 to P3, we used the results from the oximeter and its monitor in order to compute the values such as the errors. We were able to produce the following results:

1) For property P1:

  - 1.1) Difference between monitor-detected errors and sensor-detected errors: 18

  - 1.2) 1.1 divided by the number of executions: 0.15

2) For property P2:

  - 2.1) Difference between monitor-detected errors and sensor-detected errors: 18

  - 2.2) 2.1 divided by the number of executions: 0.15

3) For property P3:

  - 3.1) Difference between monitor-detected errors and sensor-detected errors: 50

  - 3.2) 3.1 divided by the number of executions: 0.4425

(For P3, we consider the number of sensor-detected errors to be 0, as the system in the scenario described do not detect faults in the measurement of collected data, but still propagate it to other modules. The result of this propagation will be a system failure, as the bodyhub may not be able to properly achieve its goals).

4) For property P4:

  - 4.1) Difference between monitor-detected errors and bodyhub-detected errors: 4

  - 4.2) 4.1 divided by the number of executions: 0.078

(Note that the bodyhub, unlike the sensor, is not able to detect its own failures, resulting in an outside monitor being crucial to detect if the module is functioning as expected).

With these results, we can determine that these runtime monitors are indeed being useful in the detection of system failures. For properties P1 and P2, the increase in errors detected was 15%. For property P3, the increase was 44.25%. For property P4, the increase was 7.85%.


### How to reproduce our results?

We have created bash scripts for reproducing Experiment 2. 

To execute these scripts, go to the base folder of this experiment and run: ``` bash exp2_pX.sh``` (Where the X value after the p ranges from 1 to 4, according to the property being monitored.)

Example (for property 1):
``` bash exp2_p1.sh```

The base folder for the log files should be available on src/diagnostics/logs/sensors and src/diagnostics/logs/observer

