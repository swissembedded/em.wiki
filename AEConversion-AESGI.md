AEConversion have interesting microinverter products, which can be controlled externally over RS485. The AESGI protocol can be requested from the manufacturer. The EMDO's AESGI library supports the protocol V1.7. Some older devices might not support it. The microinverters come in different flavours, pls make sure that you have a RS485 interface. If you use the inverter as a battery inverter, make sure that you configure it to mode 2 and that the battery voltage is monitored and the inverter is disconnected from battery if it gets empty. There are protection relay available, e.g. from Studer. 

Commands:
*  AECRS485Com, RS485Write, RS485ReadLn (low level)
*  AECProbe, AECGetType, AECGetStatus, AECGetOutputPower, AECSetOutputPower, AECSetOutputPowerBroadcast, AECGetAutotest (not working for me), AECGetOffGridParams, AECGetErrorLog, AECGetCurrentLimit, AECSetCurrentLimit, AECGetOperationMode, AECSetOperationMode (high level commands in AESGI library)


Supported Devices:
* INV500, INV350, INV250 devices with RS485

Customizing:
Use AESGI library as starting point.
[EMDO ESGI Library](https://github.com/swissembedded/em/tree/master/basicapps/aeconversion_aesgi)
