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

_ I did not understand this experiment. I reformulated it in two phases. Please describe both by discussing the goal of each phase (what is expected as an outcome from the phase) and how it was configured (do you need to change anything in the .launch file?) and executed. e.g. In phase one, we executed the three sensors (with default configuration) and the bodyhub. Here, we collected resident memory consumption and CPU usage for each process during 2 minutes of execution. The resident memory is provided in MiB, so we converted it to MB. _

We used [Stacer](https://github.com/oguzhaninan/Stacer) to collect data for performance measurement, in two phases:

1) First, we need to know how much resources the BSN consumes. To compute the BSN (the three sensors plus bodyhub) resource usage, we run the BSN ten times for 2 minutes. Then we collect five samples (every 24 seconds) for each run. The collected sample is the sum of each component's resident memory and CPU usage. The average of the ten runs is the calculated BSN consumption. _This line is very confusing.._

2) To know how expensive the runtime monitors are, we execute the BSN along with ten runtime property analyzers, 3 for properties P1-P3 and one for property P4, for 2 minutes. Getting only the monitors' usage, we collect five samples (every 24 seconds) of the sum of resident memory and CPU usage related to the property analyzer and calculate its average. The total average and standard deviation are then calculated based on ten executions of this step.

3) Using the Stacer, we could monitor each process regard to each property. However, as we do not run the BSN in a dedicated machine, we can face any concurrent events that influence our results. So, we show the impact of having runtime monitors as a percentage: each property monitor's consumption by BSN consumption. ~ _It happens that we are not executing our experiments in a dedicated machine. Concurrent programs, OS configurations, and others might affect our results. This is why we compute the performance of the BSN, then we compute the performance of the properties separate and finally present the performance of each monitor in a percentage (w.r.t the BSN as a system), please discuss this a bit in this phase 3, or in a post-experiment analysis phase._


Experiment 2

Our goal for efficiency measurement is to stress the system with the noise injection layer and show that it would fail to achieve its goal without the runtime monitors. However, the user would not notice it without a thorough analysis of the system outputs (information usually printed in the terminal, such as emergency detected and others). For this scenario, we must collect the system's outputs. To achieve this goal, we produce logs from both BSN and the property analyzer. 

To verify if the properties are being properly monitored, we execute two possible configurations:
1) We execute the BSN and collect its outputs in a log.
2) We execute the BSN with its property analyzers for 30 seconds. We use a noise injector to inject mild damage (squared curve with 30% amplitude) on all executing sensors and the bodyhub for 30 seconds more.

We then use the logs produced from both configurations to produce a graph of events in time. Differences in these graphs should be sufficient to show that one would not perceive a failure without the property analyzer in that instant.

### Results

The experiments were executed in an Intel Core I7-3520M @ 2.90GHz x 4 with 8 GB of RAM running Ubuntu 18.04.5.

Experiment 1

- Average memory usage of BSN without the runtime analyzer: 549.45 ± 0.49 (MB)
- Average CPU usage of standalone BSN without the runtime analyzer: 20.15 ± 1.51 (%)


| Property |    Mem (MB)   |   CPU (%)  |
|:--------:|:-------------:|:----------:|
| P1       |  40.85±7.95   | 2.83±0.29  |
| P2       |  38.46±2.65   | 2.76±0.1   |
| P3       |  33.71±7.93   | 2.68±0.12  |
| P4       |  11.26±2.66   | 0.88±0.09  |

The table above show the Mem and CPU individual consumption of each property analyzer. The data is shown as _Mean ± Standard Deviaion_.


### How to reproduce our results?

We have created bash scripts for reproducing Experiment 2. 

To execute these scripts, go to the base folder of this experiment and run: ``` bash exp2_pX.sh``` (Where the X value after the p ranges from 1 to 4, according to the property being monitored.)

Example (for property 1):
``` bash exp2_p1.sh```

The base folder for the log files should be available on src/diagnostics/logs/

The logs from the execution of step 2.1 will be available in sensors/noiseless and centralhub/noiseless

The logs from the execution of step 2.2 will be available in sensors/ centralhub/ and observer/


