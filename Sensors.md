# Sensors

Sensors turn physical conditions into measurements the rest of Hydruino can use.

A sensor can be linked to a crop or reservoir, calibrated, polled by the controller, and connected to triggers or balancers.

## Sensor Families

The current sensor class model includes:

* `HydroBinarySensor`
* `HydroAnalogSensor`
* `HydroDigitalSensor`
* `HydroDHTTempHumiditySensor`
* `HydroDSTemperatureSensor`

The base `HydroSensor` supplies the common identity, attachment, calibration, update, and measurement-signal behavior.

## Binary Sensors

`HydroBinarySensor` reads a digital state.

Common uses include:

* Float switches
* Full or empty indicators
* Door or cover switches
* Hardware alarm contacts
* Other true/false conditions

Binary sensors can use normal polling or, when the selected MCU pin supports it, an interrupt.

The interrupt path is intentionally kept light and hands work back to the task system rather than doing large amounts of controller work directly inside the ISR.

### Debouncing and Stable Time

The sensor has a configurable state-stable time.

A new raw state must remain stable for the configured period before it is accepted. This prevents a bouncing switch, noisy contact, or splashing float sensor from rapidly toggling the logical state.

## Analog Sensors

`HydroAnalogSensor` wraps a normal analog input and converts it into a measurement with engineering units.

Typical grow-system applications include analog interfaces for:

* pH
* EC or conductivity
* Light level
* Pressure
* Flow
* Level
* Other conditioned analog probes

Analog input inversion is supported for hardware whose electrical direction is opposite the desired logical direction.

Calibration is especially important for this class. Raw ADC counts or normalized voltage are not automatically a trustworthy pH, EC, pressure, or level value.

## Digital Sensor Base

`HydroDigitalSensor` provides the shared support used by digital sensor classes, including OneWire-related addressing and resolution data where appropriate.

It stores the bus pin, optional device position index, and device address used to distinguish devices sharing the same bus.

## DHT Temperature and Humidity

`HydroDHTTempHumiditySensor` produces a three-row measurement:

1. Air temperature
2. Relative humidity
3. Heat index

The heat-index calculation can be enabled or disabled.

Because it is a multi-row measurement, attachments must select the correct measurement row for the value they intend to use.

## DS18-Series Temperature

`HydroDSTemperatureSensor` supports DS18-series OneWire temperature devices through the DallasTemperature library.

These are commonly used as submersible water-temperature probes.

The sensor supports OneWire resolution and device-address handling and can also represent a pull-up control pin where the hardware setup needs one.

## Polling Frames and Measurement Age

Measurements carry a polling-frame value.

The controller uses frame information to determine whether a cached measurement is current enough or a sensor needs to be polled again.

This avoids unnecessary repeated reads while still allowing a caller to force a new measurement when current data is required.

## Calibration

Sensors can carry `HydroCalibrationData`.

Calibration should be performed against known references in the actual installation whenever possible.

For nutrient and water probes, this is especially important for pH and conductivity. A control loop is only as good as the measurement entering it.

## Sensors, Triggers, and Balancers

A sensor itself does not decide what the system should do.

A [[Triggers|trigger]] turns a measurement into a condition such as low, high, inside range, or outside range.

A [[Balancers & Scheduling]] uses a measurement and a target setpoint to actively drive increment or decrement actuators until the environment is back in range.

Keeping those roles separate makes the same sensor reusable in several parts of the system.
