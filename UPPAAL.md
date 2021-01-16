In this page, we detail the UPPAAL observer automata for the corresponding property of interest. We also refer to the original property that was conceived before considering the contexts unveiled by the machine learning algorithms to unveil contextual uncertainties. 

## Property P1
*Between the sensor’s battery being ON and OFF, in response to the sensor collecting data, the body hub will eventually persist it.* 
 (Originally, it was: Whether the sensor node has collected some data, eventually the bodyhub will persist it.)

DUNNO! (Originally, it was: Whenever a sensor node has collected data, the bodyhub will eventually process it.)

We applied the *Response* pattern to this requirement with the *Between* scope.
We modified the sensor's *battery* model, the *sensornode* itself and the *bodyhub* to make the states mentioned in the requirement observable.
The adjusted models can be found below, alongside the instantiated observer automaton:

**Battery**

![Battery](img/UPPAAL/BSN_battery_battery.png)

**Sensornode**

![Sensornode](img/UPPAAL/BSN_battery_sensornode.png)

**Bodyhub**

![Bodyhub](img/UPPAAL/BSN_battery_bodyhub.png)

**Observer**

![Observer](img/UPPAAL/BSN_battery_observer.png)

## Property P2
*Between the sensor being READY and having SENT data, in response to COLLECTING data the sensor will assure that DATAINRANGE is reached.* 

We applied the *Response* pattern to this requirement with the *Between* scope.
We used the *sensornode's* states *READY* and *SENT* to observe if the scope is open. Additionally, we encoded a sanity check of the data into states such that we can observe them with our approach.
The adjusted model of the *sensornode* can be found below, alongside the instantiated observer automaton:

**Sensornode**

![Sensornode](img/UPPAAL/BSN_data_sensornode.png)

**Observer**

![Observer](img/UPPAAL/BSN_data_observer.png)

## Property P3
*Between the sensor becoming AVAILABLE and becoming UNAVAILABLE, if sensor COLLECTING data has occurred then in response the body hub will eventually PERSIST the data.* (Originally, it was: Whenever a sensor node has sent data, the bodyhub will eventually process low, moderate, or high data.)

We applied the *Response* pattern to this requirement with the *Between* scope.
We made a very simple sketch as an automaton to model the sensor's availability. Additionally, we used the *bodyhub* and the *sensornode* models respectively.
The adjusted models can be found below, alongside the instantiated observer automaton:

**Sensor's Availability**

![Availability](img/UPPAAL/BSN_avail_availability.png)

**Sensornode**

![Sensornode](img/UPPAAL/BSN_avail_sensornode.png)

**Bodyhub**

![Bodyhub](img/UPPAAL/BSN_avail_bodyhub.png)

**Observer**

![Observer](img/UPPAAL/BSN_avail_observer.png)

## Property P4
*Between the bodyhub's battery being ON and OFF, in response to the bodyhub PROCESSING data, the body hub will eventually DETECT a new patient health status.* (Originally, it was: Whether the bodyhub has process some data, it eventually will detect a new patient's health status.)

We applied the *Response* pattern to this requirement with the *Between* scope.
We modified the bodyhub's *battery* model, and the *bodyhub* itself to make the states mentioned in the requirement observable.
The adjusted models can be found below, alongside the instantiated observer automaton:

**Battery**

![Battery](img/UPPAAL/BSN_battery_battery.png)

**Bodyhub**

![Bodyhub](img/UPPAAL/BSN_hub_bodyhub.png)

**Observer**

![Observer](img/UPPAAL/BSN_hub_observer.png)
