> status
Mecco_EtherMark_Laser
 PLC Comms Down
 PLC Comm Link:
   Status           Link-Down
   Elapsed-Time     00:00:15
   Link-Up-Time     00:00:00
   This-Cycle-Time  00:00:00
   Cycles           0
   Performance      0.0 %
 Not connected to LEC


The term “PLC Comm Link” refers to the Profinet or EtherNet/IP communications link with the PLC.

The “Status Link-Down” message indicates that at this instant, the PLC Comm Link is not working.  When the PLC Comm Link is working, the message reads “Status Connected”.

The “Elapsed-Time” statistic shows the time elapsed since last power-on or reset.

The “Link-Up-Time” statistic shows the cumulative up-time of all PLC Comm Links since last power-on or reset.

The “This-Cycle-Time” statistic shows how long the current PLC Comm Link has been running.

The “Cycles” statistic shows how many times the PLC Comm Link has cycled (been re-established) since last power-on or reset.

The “Performance” statistic shows the percent of time since last power-on or reset, that the PLC Comm Link has been working overall.

The information that appears after this point, relates to the comm link between the EtherMark and either the MC-2000 T2 Dot Peen controller, or the LEC Laser controller.  I will skip that for now, as it does not directly relate to the PLC Comm Link.

Yesterday I connected my ProfiMark/EtherMark device to a Siemens PLC through a 100mbps ethernet switch, and powered-on all devices.  This morning I connected via telnet, and issued the “status” command…

> status
Mecco_EtherMark_DotPeen
 Connected to PLC via ProfiNet
 PLC Comm Link:
Status       
Connected
Elapsed-Time 14:23:30
Link-Up-Time 14:23:26
This-Cycle-Time 14:23:26
Cycles          1
Performance  
100.0 %
 MC-2000 state: 0  Control unit is ready to mark,  Connected
 MC-2000-T2 Comm Link:
Status       
Connected
Elapsed-Time 14:23:22
Performance  
100.0 %
 EKG: Free pool buffers = 261
