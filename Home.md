# Introduction
The Digital Waters Water Quality Monitor (WQM) is a device intended to monitor water quality long-term using a sensor array including a camera, on-board data storage, external communications, and a variety of power options.

Proposed communication configurations are:
- Internal WiFi + Internal antenna (device floating)
- Internal WiFi + External Antenna (antenna floating / device submerged)
- Internal WiFi (no comms until servicing)
- External WiFi modem (umbilical cable + shore / buoy tether)
- External LTE modem (umbilical cable + shore / buoy tether)
- External LoRa modem (umbilical cable + shore / buoy tether)

Proposed power configurations are:
- Internal, swappable battery
- Internal rechargeable battery + umbilical power
- External umbilical power (various sources 6-24V less cable drop)

Typical use cases are:
- The device is submerged, tethered to the shore
- The device is submerged, tethered to a buoy
- The device is floating, tethered to the shore
- The device is floating, tethered to a buoy

The ESP32 device described in this wiki is the third incarnation of the WQM (formerly WMD). The original WMD used a Raspberry Pi Zero, a single temperature sensor, and had an internal battery that required disassembly to swap. The second revision of the device used a custom analog circuitry board to support an array of common water sensors (turbidity, ORP, pH, conductivity, dissolved oxygen, and temperature) and supported both the Raspberry Pi Zero and ESP32 Freenove dev board. This third incarnation drops support for the RPi Zero in favor of a much smaller form factor, built-in battery management, power-swapover, remote communications and power options, and dedicated lighting circuitry. 
The WQM is highly configurable, supporting a number of different sensor types, communication, and power options. This uses the ESP32 Freenove camera board.

## Sensor Array and Analog Interface
The WQM is equipped with a "hat"-type board which support a number of analog sensors including: ORP, pH, dissolved oxygen, conductivity, turbidity, and two types of temperature sensors (NTC-type and PT-1000-type). The device itself is configurable in that many combinations of these sensors are supported. All analog circuits are converted to a 12-bit digital reading via a MCP3208 ADC. This, in turn, is read periodically by the microprocessor unit (MPU). 
The analog portion of the board is powered with 5V and 2 low-drift voltage regulators. The analog board can be switched off with a single GPIO line when not in use to save power. 

In addition to the external sensors, the board supports a DHT20-style temperature + humidity sensor for internal environmental monitoring.

Analog sensors give readings that must be amplified, buffered, translated to digital codes, and then corrected for a variety of factors. The analog-to-digital converter also has its own characteristics which must be accounted for in order to obtain accurate measurements. In addition, temperature itself plays a very large role in the accuracy of certain measurements. pH, for example, is very suceptible to temperature variations and so must be closely associated with the environmental temperature at the time the measurement was taken. Analog probes also vary in their accuracy due to construction materials, vendor build quality, sensor age, among other factors. For this reason sensors must be calibrated in order to obtain the most accurate measurements possible. This procedure varies from probe type to probe type but in general, the actual readings of the sensors against a known measurement are taken and saved along with the probe. When a reading is taken in the field, these calibration values are used to skew the readings towards their accurate values. For example, if a pH probe reads 7.4 in a 7.0 pH solution then that probe will be adjusted by 0.4 in any field measurments it takes (this is a simplification, in practice we will use linear or bilinear interpolation or other corrections where appropriate). 

The general process for correcting measurements is as follows:
1. Apply the ADC correction for gain and offset.
2. Take the average of several measurements.
3. Divide out any amplification factor (e.g. if an analog signal was amplified by a factor of 2, divide by 2).
4. Apply the sensor's specific linearization function along with temperature and calibration values.

As an example, we can use pH. Assuming the ADC has a gain error of 1.1 and an offset error of -1; the water temperature at the time of the reading was 18.5 °C, and we average 5 readings, and the pH calibration gives us a gain and offset of -1.05 and 0.3, respectively.

For each reading we apply the ADC correction: 

ADC_correction(x) = (x + 1) / 1.1

Then average all 5 readings:

Avg = [ADC_correction(x) + ADC_correction(x+1) + ADC_correction(x+2) + ADC_correction(x+3) + ADC_correction(x+4)] / 5

Then apply a linear interpolation function to the result using the pH calibration values:

PH_c = (Avg - 0.3) / -1.05

And finally we can apply the pH conversion equation:

pH(X) = pH(S) + ((Es-Ex)*F) / (R*T*ln(10))

Where:
- pH(s) = pH of a standard solution = 7
- Es = Electrical potential at reference
- Ex = Electric potential at pH measuring electrode
- R = 8.314510 J / (mol*K) [Universal gas constant]
- T is the temperature in kelvin
- F = 9.6485309x10^4 C/mol [Faraday constant]

Which results in the final value of 

pH = 7 + (PH_c * F) / (R*ln(10) * (18.5 + 273.15))


Supported Sensors:

| Sensor | Range   | Units |
| ---    |  ---    | ---   |
| pH     | [0,14]  |  -    |
| ORP    | -800, 800 |  mV  |
| Conductivity |  [,] |  µS |
| Dissolved Oxygen  | [0.00, 100.00] | % |
| Temperature    | [-40.0, 100.0] | C |
| Turbidity      | [0,1500 (TBC) ] | NTU |
| Internal temperature  | [-40.0, 100.0] | °C |
| Internal humidity  | [0.00, 100.00] | % |


### Sensor subtypes
Sensors can come in several varieties based on sensor type and vendor. Conductivity sensors, for example, are specified by their sensitivity in K values: K0.001, K0.01, K0.1, K1, K10, etc. They are not necessarily powers of 10. 
Temperature sensors come in various types as well. Platinum resistive types are rated by the ideal resistance at STP; for example the PT-1000 probes spec'd for our prototype unit have a resistance of 1000 Ω at 20°C. NTC and PTC thermistors are rated by their Beta value which corresponds to their logarithmic response over their operational temperatures. 

## Power
Power is available via an internal battery or an external umbilical. While there is currently no built-in battery charger, the input section of the board does support a battery pack that can charge from 12-32V and supply ~5.8+V. The umbilical power supports 12-32V (and possibly lower). The design intent is that the unit can support external power only, internal power only, or external power with an internl backup battery that charges from the extetrnal power when available. While there is no battery charger, there is a discharge shunt across the device's ground connection to be able to monitor battery discharge.

## Camera
The WQM is equipped with a 3Mpx or 5Mpx camera. The camera takes pictures of the water in a light-shrouded camera chamber. This chamber is equipped with a Secchi-style disk or a graticule for gauging the condition of the water. In addition to the camera, an LED illumiation ring provides consistent lighting to be able to consistently quantify water conditions. The shroud also ensures that illumination is provided by the known characteristics of the illumination LEDs. 

## Communications
The WQM has a generic serial communications port via RS-485. This is a 2-wire differential, half-duplex serial port intended for use with AT-style modems. Currently supported are LoRa, WiFi, and LTE modems. The WiFi modem is a native RS-485-to-WiFi bridge that requires some pre-configuration before using with the WQM (P/N Elfin EW11A). The LTE modem is a Blues Note WiFi which communicates with a 3rd-party server before forwarding the data to our own cloud instance.
The ESP32 does have built-in WiFi capability, however radio will not penetrate water and so when submerged this is not available. It may be possible to have partially submerged devices which could use this interface, or an extension coax cable to a floating antenna platform; however, at the moment, this is a TBD.

## Data
The WQM produces data records at fixed intervals (at the moment this is in 5-minute intervals, however a schedule facility is in the works). The data consists of the data specific to each of the attached sensors, a timestamp, and image data. There is also metadata pertaining to the device itself (device ID, location information, timezone, etc.). There should also be operational data available as well although this has not be spec'd yet (battery status, errors, reboot events, general status, internal temperature and humidity, brownout events, watchdog reset events, etc.)
Data is saved locally to an SD card and depending on the type of communication option attached, it may then also deliver this data directly to Digital Water's cloud server, ~a customer's server~, or cache the data locally until a phone with the Digital Water's app is brought into range of the onboard WIFi / BT modem. In this latter case, the use case is that the while the unit is removed from the water to swap the battery the data will be transferred to the phone. 


# Production / Comissioning
The WQM has a number of parameters that will need to be programmed at commisioning time. These include calibration values for the sensor suite, the URI of the cloud instance to which to dump data, serial numbers, on-board ADC calibration values, and potentially other data. The unit will be pre-programmed with the URI/IP address of a local production server where using a scanned serial number label or internal Unique ID (MAC address, chip ID, etc., TBD) it will retrieve or write its own device information to that server as well as rretrieve data pertaining to the sensor array that it is being paired with. The sensor array will have been commissioned separately and its calibration values written to the local production server along with a scannable serial number.

The calibration process will proceed something like the following general procedures although they can be combined to save time:

Provisioning a sensor
---------------------
1. Start a new sensor entry in a hypothetical technician tool (that hasn't been spec'd yet) by selecting the sensor type (ORP, pH, TempPT1000, TempNTC, Turbidity, etc.).
2. Remove an appropriate sensor from the shelf. 
3. If the sensor has a manufacturer's SN then scan or enter this into the tool.
4. If there is no manufacturer SN then take a SN sticker from our own stash and apply it to the sensor. Enter it in the tool as in 3.
5. The tool will bring up the calibration procedure for the class of sensor being entered.
6. Apply the calibration procedure by going through the steps the tool scpecifies.
7. If the calibration was successful, mark the sensor as calibrated (with a date sticker or stick it on a different shelf)
8. Press the "commit" button on the tool which will commit the calibration data along with the sensor type, SN, technician's name, date, other metadata to a production database. 

Provisioning a sensor array:
----------------------------
1. Start a new sensor array/module entry in said hypothetical production tool by selecting the SKU of the sensor array type being provisioned (we will have multiple arrangements of sensors available)
2. Remove the appropriate sensors, sensor holder, and sensor module PCB from their respective shelves.
3. Scan the sensor module PCB's Serial Number
4. Plug the sensor module PCB into the test fixture
5. Add each sensor as indicated by the tool. "Adding" will mean scanning the sensor's SN label, placing it into the holder, and then plugging it into the approriate jack on the sensor module PCB.
6. Press "test" on the tool. 
7. If the tool responds with an affirmative, press the "commit" button which will write the SN of the module's PCB, the serial number and calibration values for each sensor to the sensor array PCB EEPROM as well as send this record along with the date, technician's name, and other metadata to the production database.
8. If the tool returns a failure, then appropriate action will need to be taken. But essentially the procedure is cancelled and the process starts again.

Provisioning a WQMD (optional ?)
--------------------
1. Begin the hypothetical production tool by selecting "provision device" from the menu along with the appropriate sensor array type.
2. Select an assembled WQMD from the shelf and scan its serial number. 
3. Select the appropriate sensor array type from the shelf and scan its serial number. (The tool should be smart enough to signal if the sensor array is not the same as the one selected in 1)
4. Plug the sensor array into the device.
5. Power on the device. 
6. After a few seconds the device should have read the sensor's eeprom, self-configured, and attempted to contact the production database. This will be indicated on the produciton tool.
7. If the lights are green (none of the sensors are out of calibration, the device has passed self test, the comms worked, etc.) then proceed to 8, otherwise address the issues as they are indicated on the production tool.
8. Add customer details at this point. 
9. Press "commit", package the device and apply the label printed by the tool. 


Example calibration:
----------------------
To calibrate a pH probe, it is assumed that several calibration solutions have already been prepared. Typical solutions may be 13.1; 7.0, and 4.6. Also needed is a container of de-ionized water and a calibrated temperature probe (preferably one for each solution). Also required will be a temperature sensor in at least one of the solutions.
1. Start the calibration tool and select pH.
2. Scan the sensor's SN.
3. Place the sensor into the first solution. Swirl it around and allow the readings to settle. After 5-10 seconds the reading should be confirmed.
4. Remove the sensor from the test solution and clean it gently in the de-ionized water. 
5. Apply 3 & 4 to the other 2 solutions.
6. The calibration values for the probe will have been saved by the tool. 

In the case of pH above, the calibration values are simply the probe's actual readings in the calibration solutions versus the expected values (e.g. sensor reads 7.4 in a 7.0 solution, calibration value is 0.4@7.0). These will be applied to the raw readings from the probe in the field (e.g. linear interpolation) along with the analog circuit corrections, the device's ADC corrections, temperature compensation, and the pH correction formula.

For other types of sensors the calibration may require temperature to be taken into account (temperature sensors, for example :P ), but most will require a similar setup with pre-calibrated solutions and readings taken at a few different setpoints. 
  


The unit should have some way of recognizing that it has not been comissioned and to start that process. Sensor arrays will be calibrated separately using a TBD procedure appropriate for each type of sensor. Note that sensor arrays consist of multiple sensors. The idea is that these be released as a unit for the enterprise tier of product and can be swapped out as a whole -- other sensors being recycled or maintained by Digital Waters. However, we may also sell individual sensors for kit versions of the unit in which case these will have separate calibration values and serial numbers each. (Or maybe we don't calibrate them? Maybe we poset instructions on how to calibrate them and include a calibration routine in the unit itself?)
 

# Enclosure
The community enclosure is intended to be able to be constructed using off the shelf plumbing parts with a smattering of 3-d printed parts and a few acrylic disks of appropriate sizes. 
The general construction is as shown on the following figure:


<img width="1241" height="958" alt="PVC_Overview2 drawio" src="https://github.com/user-attachments/assets/718e9bfb-caa7-4f65-aaa9-ca951256d37e" />

# Open Questions
- This is kind of a bigger one, but can you detail how you plan to use the data the sensors give you? 
ie: Here is metric A, and we use sensor's X and Y to get it.

`ans: This will depend a lot on metrics and sensors, obviously. The end goal is to be able to have a simple, red/yellow/green light which gives an overall sense of if the water is safe to drink, swim in, etc. This will require more of the AI inferred data which will require models to be built once we start getting lots of data. Other factors are simpler like pH will tell you based on well-known metrics if the water is within certain safe regimes. Turbidity can also give you a sense of the "safeness" of the water as it is a metric used by municipal water testers. ORP and conductivity are a little more vague and can infer certain water characteristics given other information. If I can get this Raman spectrometer working then we'll be able to make some more informed decisions about what actual chemicals are in the water. Eventually these will all need to be tabulated.`

# Extensions
- Add RTC crystal and battery / capacitor.
- Add external switched power to support external modem powered from device battery.
- Add a service port for field debugging.
- Move to original design with EEPROM and sensor support circuitry on a separate sensor board associated with the sensor array itself.
- Reduce inter-board connections to 4 wires, I2C_SDA, I2C_SCL, Switched Power, and Ground.
- Move away from ESP dev kits -- use dedicated ESP module and separate camera module.
- Add isolation and conductivity circuit to sensor array.
- Additional sensor support: pressure, flow, etc.
- Raman sensor support.
