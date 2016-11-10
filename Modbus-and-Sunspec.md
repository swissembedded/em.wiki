The EMDO supports RTU and TCP modbus (master) over RS485 and ethernet. 
Modbus is the defacto industrial serial standard since 1979 and widely used, also by manufacturer of renewable energy equipment. Each slave has a set of registers that can be accessed from the master (e.g. total energy counter, switch io on / off). When you use RS485, a common pitfall is the bus termination (only use twisted pair cables), reverse A-B cabling, correct slave address and baudrate setting.<br>
[Modbus specification](http://www.modbus.org/specs.php)

Commands:
* RS485 and Socket based commands (lowlevel commands)
* mbFuncRead, mbFuncWrite


Supported Devices:
* [Stiebel Eltron ISG Modbus](https://github.com/swissembedded/em/tree/master/basicapps/stiebeleltron_isg_modbus) Wärmepumpe (Heat Pump)
* [EGO Smart Heater](https://github.com/swissembedded/em/tree/master/basicapps/egosmartheater)
* [Phoenix EV Control](https://github.com/swissembedded/em/tree/master/basicapps/phoenixevchargelib) (electrical vehicle charger), EV Charge Control 2902802,  supports all chargers from manufacturer Wallb-e
* [Phoenix Solarcheck] (https://github.com/swissembedded/em/tree/master/basicapps/phoenixsolarchecklib) Multi string photovoltaic plant monitoring SCK-C-MODBUS 2901674, SCK-M-I-8S-20A 2903241, SCK-M-I-4S-20A 2903242, SCK-M-U-1500V 2903591  
* [Eastron SDM630](https://github.com/swissembedded/em/tree/master/basicapps/eastronlib) Energy meter
* [B-Control EM-100, EM210, EM-300](https://github.com/swissembedded/em/tree/master/basicapps/b-controlem100_em210_em300) Energy meter
* [Solarlog 200,300,500,1000,1200,2000](https://github.com/swissembedded/em/tree/master/basicapps/solarlog_modbus) solar logger
* [Wattnode WNC-3Y-208-MB, WNC-3Y-400-MB, WNC-3Y-480-MB, WNC-3Y-600-MB, WNC-3D-240-MB, WNC-3D-400-MB, WNC-3D-480-MB](https://github.com/swissembedded/em/tree/master/basicapps/Wattnode) Energy meter
* [Phoenix Energy Meter EEM-MA250 (modbus) /EEM-MA200 (digital io, no modbus)](https://github.com/swissembedded/em/tree/master/basicapps/phoenix_eem-ma2x0) 
* [Elsner Weather Station P03 / 3](https://github.com/swissembedded/em/tree/master/basicapps/elsnerp03lib)
* [Silicon craft SC2004MBS-B](https://github.com/swissembedded/em/tree/master/basicapps/display_modbus) modbus slave display
* [Sunspec](https://github.com/swissembedded/em/tree/master/basicapps/sunspeclib) compatible photovoltaic inverters (Solaredge, SMA, Fronius)
* others

Customizing:
Use Modbus library as starting point:
[EMDO Modbus Library](https://github.com/swissembedded/em/tree/master/basicapps/modbuslib)
Use Sunspec library as starting point (automatically loads modbus lib):
[EMDO Modbus Library](https://github.com/swissembedded/em/tree/master/basicapps/sunspeclib)
