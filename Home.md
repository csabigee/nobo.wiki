# Welcome to the nobo wiki!

## Reverse engineering the protocol between the thermostat and heater
* thermostat: NCU-2te
* heater: Nobo Fjord NFK4N-20 2000W

I disassambled the unit and identified the ground, power lines, and it was easy to spot the SCL, SDA text overlays.
<img height="400" src="https://github.com/csabigee/nobo/assets/96885207/61f5e8ad-8707-498e-b0ef-a67f6189c545">
<img height="400" src="https://github.com/csabigee/nobo/assets/96885207/9cf6a62d-bbd6-40ea-b075-29d38d9b5482">
<img width="600" src="https://github.com/csabigee/nobo/assets/96885207/2716f5c6-9e09-4bd9-8892-5e8298ae4c49">
<img width="600" src="https://github.com/csabigee/nobo/assets/96885207/692376b3-cde2-4a84-b550-886e98952130">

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
    * **0x03: read environment temperature**
    * **0x05: get heater state from the heater**


## Get heater state, command 0x05
![image](https://github.com/csabigee/nobo/assets/96885207/d1fe0f9c-8567-4a31-b4a8-edca4d16be01)

With this command, we can get the status of the heater. The heater is either ON or OFF. I observed thet the heater is using PWM to adjust heating power. The period of the PWM is 100 seconds.
| NCU  | Heater | |
| ------------- | ------------- | ------------- |
| start condition |   | |
| Setup write to 0x01  | ACK  | |
| CMD 0x05 | ACK  | |
| repeated start condition | | |
| Setup read from 0x01  | ACK  | |
| NACK  | STATE  | 0x00 when the heater is OFF/not heating, and 0x01 when the heater is ON and heating |
| stop condition  | | |

## Read environment temperature, command 0x03
![image](https://github.com/csabigee/nobo/assets/96885207/2aa3fc6a-56bd-42a8-9138-4190a4ca52a2)

The heater has a temperature sensor inside, at the very bottom, farthest from the heater element.

| NCU  | Heater | |
| ------------- | ------------- | ------------- |
| start condition |   | |
| Setup write to 0x01  | ACK  | |
| CMD 0x03 | ACK  | |
| repeated start condition | | |
| Setup read from 0x01  | ACK  | |
| ACK  | B0  | temperature in milidegrees °C, LSB|
| ACK  | B1  | temperature in milidegrees °C, MSB|
| ACK  | B2  | seems to be always zero |
| ACK  | B3  | seems to be always zero |
| ACK  | B4  | ??? different every time, could be CRC|
| NACK  | B5  |??? but I couldn't find what polynom |
| stop condition  |   | |

## Set target temperature, command 0x01
![image](https://github.com/csabigee/nobo/assets/96885207/6193c848-a03c-41db-92bc-d774c2cf8e71)

The heater is doing all the work to reach, and keep the target temperature. The NCU's job is to send the desired temperature.
The heater is receiving the target temperature, valid from 7°C to 30°C.  Also there is an OFF option, where the heater is letting the temperature to drop below 7°C.
| NCU  | Heater | |
| ------------- | ------------- | ------------- |
| start condition |   | |
| Setup write to 0x01  | ACK  | |
| CMD 0x01 | ACK  | |
| B0 | ACK | 0x08 when the device is set to a temperature, 0x0B when it is set to OFF |
| B1 | ACK | target temperature in milidegrees °C, LSB |
| B2 | ACK | target temperature in milidegrees °C, MSB |
| B3 | ACK | seems to be always zero |
| B4 | ACK | increases by 84 with 1°C target increase |
| B5 | ACK | decreases by 64 with 1°C target increase |
| repeated start condition | | |
| Setup read from 0x01  | ACK  | |
| NACK  | STATUS  | 0x17 when setting is valid |
| stop condition  |   | |
