Kostal inverters support RS485 and Ethernet based communication. The protocol is proprietary and available only from Kostal (NDA required). The following code reads the total energy from the inverted over ethernet.

Commands:
* KostalTransfer (lowlevel)
* KostalVoltageCurrentPower, KostalTotalEnergy, KostalStatus, KostalName, KostalSerialOld, KostalSerial, KostalDailyEnergy, KostalPropertiesOld, KostalProperties, KostalAnalog, KostalFeedin

Customizing:
Use this example code as a starting point.
[Kostal total energy reader](https://github.com/swissembedded/em/tree/master/basicapps/kostal_inverter)
