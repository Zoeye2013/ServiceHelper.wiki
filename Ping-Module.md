Ping Module is part of ServiceHelper application, it is integrated into ServiceHelper as an independent module.

From ETLA’s case study in the Meilahti Hospital, we learned that there are needs to apply IT technologies in the Emergency Department to improve the workflow of doctors. It requires doctors to record related information of the emergency calls they answered. However, in reality this mission is always disturbed by other tasks, for example another incoming phone call. We designed this phone call consultation application to listen to phone call ended event, and then interact with the doctor by popping up some concise questions. With the consideration of compatible issues, we integrated the Ping App into the ARM measurement system, but runs as an independent background service.

Figure 1, Figure 2 and Figure 3 describe the process of Ping module and shows the data flow between process steps.

![](https://cloud.githubusercontent.com/assets/3183689/13418196/f000ea82-df7b-11e5-9dff-eecc408c9aae.jpg)

                  Figure 1. The process and data flow of Ping module

![](https://cloud.githubusercontent.com/assets/3183689/13418198/f337d6de-df7b-11e5-9f25-81b5593e58ef.jpg)

      Figure 2. Detailed process of Process step 8 -- Listen to telephony states

![](https://cloud.githubusercontent.com/assets/3183689/13418228/4b34b32a-df7c-11e5-8d06-10f6b5a297ca.jpg)

      Figure 3. Detailed process of Process step 10 -- Generate pop-up questions