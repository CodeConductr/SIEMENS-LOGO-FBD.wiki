#  Hallway Lighting Automation System

The hallway is divided into four segments. Each segment has its own switch (buttons T1, T2, T3, and T4) and its own light (L1, L2, L3, and L4). Each switch can be activated in one of three ways: a single click, a double click, or a long press.

- In the case of a single click on any switch, the corresponding light (L1 with S1, L2 with S2, etc.) turns on for 10 seconds, after which the light turns off.
- A double click is detected if the time between two clicks is less than one second. In the case of a double click, the lights turn on sequentially from the segment where the switch was pressed to the end of the hallway, as follows: the light is on for 10 seconds, after 5 seconds from the double click, the next light turns on for 10 seconds, and so on. If a double click is detected on switch T2, the sequence starts from L2 to the end of the hallway.
- A long press is detected if the switch is held for more than three seconds. In the case of a long press, all the lights in the hallway turn on for 20 seconds, after which they turn off.

##  **Timing Diagram for Sequential Control**


![Screenshot_194](https://github.com/MinercoinDEV/SIEMENS-LOGO-FBD/assets/33104596/1afef555-b48f-45ed-9cab-6476fdb31314)

