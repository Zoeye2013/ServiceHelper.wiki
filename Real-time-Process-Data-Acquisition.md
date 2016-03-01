The Real-time Process Data Acquisition Module(RTDA) measures the resources of the workflow and forms the model of the workflow for the resource control of a decentralised system.

Figure 1 shows the structure of the module. A fixed station is a Bluetooth sensor locate at a specific place to representative a specific activity. A Moveable client is a patient carry with a Bluetooth sensor. The training module will train the system recognized which Bluetooth sensors are allowed, and will be used in measuring. And the Bluetooth module of the system will periodically detects nearby Bluetooth Sensors. When the measurement system get close to or leave the radio proximity of a Fixed Station or Moveable client, the Data Logger start recording related information, such as Measurement system ID, Station ID, the enter time, the leave time, the RSSI signal strength of station, and other data received from the Station. Data Logger uploads record information to Database for further process data mining and analysis.

![](https://cloud.githubusercontent.com/assets/3183689/13417990/8f0ef57c-df79-11e5-8c20-13a99bdbe25e.jpg)

                   Figure 1. The Structure of RTDA Module


Figure 2, Figure 3, Figure 4 and Figure 5 describe the process of RTDA module and shows the data flow between process steps.

![](https://cloud.githubusercontent.com/assets/3183689/13418107/0e1fc20a-df7b-11e5-98ca-099a7c661cad.jpg)

                  Figure 2. The process and data flow of RTDA module

![](https://cloud.githubusercontent.com/assets/3183689/13418156/7496330c-df7b-11e5-8fde-086671a55f6e.jpg)

                  Figure 3. Detailed process of Process step 3 -- Manage found device

![](https://cloud.githubusercontent.com/assets/3183689/13418159/7791f73a-df7b-11e5-9921-d0c050993c87.jpg)

                  Figure 4. Detailed process of Process step 4 -- Manage process records

![](https://cloud.githubusercontent.com/assets/3183689/13418160/7b09dd56-df7b-11e5-9e24-ccaeaa5aa0fa.jpg)

                  Figure 6. Detailed process of Process step 3 -- Manage file output