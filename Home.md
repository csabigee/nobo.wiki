# Welcome to the nobo wiki!

## Reverse engineering the protocol between the thermostat and heater
* thermostat: NCU-2te
* heater: Nobo Fjord NFK4N-20 2000W

I disassambled the unit and identified the ground, power lines, and it was easy to spot the SCL, SDA text overlays.
<img height="400" src="https://github.com/csabigee/nobo/assets/96885207/61f5e8ad-8707-498e-b0ef-a67f6189c545">
<img height="400" src="https://github.com/csabigee/nobo/assets/96885207/9cf6a62d-bbd6-40ea-b075-29d38d9b5482">
<img height="300" src="https://github.com/csabigee/nobo/assets/96885207/2716f5c6-9e09-4bd9-8892-5e8298ae4c49">
<img height="300" src="https://github.com/csabigee/nobo/assets/96885207/692376b3-cde2-4a84-b550-886e98952130">

The NCU and heater are communicating via I2C. I recorded the communication with Saleae logic analyzer.
The NCU is always the master. There is only one master on the bus. There are two slave devices on the bus:
* The realtime clock placed on the NCU PCB
  * NXP PCF8523 realtime clock and calendar.
  * address 0x68
  * The NCU initializes the realtime clock, sets the date and time, weekday, etc.
  * it is irrelevant to me.
* The heater itself
  * address 0x01
  * I identified 3 different commands:
    * **0x01: set target temperature**
    * **0x03: read environmentz temperature**
    * **0x05: get heater state from the heater**
