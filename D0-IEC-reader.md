The EMDO101 has a build in IEC62056-21 D0 reader. It has been tested with Landis & Gyr Energy Meter. Landis & Gyr is a major Energy Manufacturer worldwide, the IEC62056-21 is very common.<br>
The so called OBIS code, an example:<br>
F.F(00)<br>
0.0(          120664)<br>
C.1.0(13643214)<br>
C.1.1(        )<br>
1.8.1(008533.368*kWh)<br>
1.8.2(009080.227*kWh)<br>
2.8.1(000011.266*kWh)<br>
2.8.2(000046.988*kWh)<br>
1.8.0(017613.595*kWh)<br>
2.8.0(000058.254*kWh)<br>
15.8.0(017671.850*kWh)<br>
C.7.0(0004)<br>
32.7(233*V)<br>
52.7(235*V)<br>
72.7(236*V)<br>
31.7(012.47*A)<br>
51.7(006.30*A)<br>
71.7(006.02*A)<br>
82.8.1(0000)<br>
82.8.2(0000)<br>
0.2.0(M26)<br>
C.5.0(0421)<br>
The fields 1.8.0 (energy import) and 2.8.0 (energy export) contain the relevant information in the round brackets. Some manufacturer use different codes for the energy import and export, or run the IEC interface in another mode (example uses mode C). This can be configured. With the energy import and export information a [simple control loop](https://github.com/swissembedded/em/wiki/Self-consumption-quote) can be established which switches loads on and off.<br>
The EMDO has three BASIC commands which enables to communicate with the energy meter without the IEC protocol overhead.<br>
Commands:
* D0Start, D0End, D0ReadLn$

Customizing:
[Example code for Landis & Gyr](https://github.com/swissembedded/em/tree/master/basicapps/d0_reader_iec62056-21)
[Example code 2 for Easymeter](https://github.com/swissembedded/em/tree/master/basicapps/d0_easymeter)
