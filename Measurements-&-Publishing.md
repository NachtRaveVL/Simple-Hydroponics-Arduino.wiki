# Measurements & Publishing

Measurements are the common language between Hydruino sensors and the rest of the controller.

A measurement carries both the numeric data and enough context to know when it was taken and what the value means.

## Measurement Types

The current measurement model supports:

* `HydroBinaryMeasurement`
* `HydroSingleMeasurement`
* `HydroDoubleMeasurement`
* `HydroTripleMeasurement`

All derive from `HydroMeasurement`.

## Common Measurement Metadata

Every measurement contains:

* UTC timestamp
* Polling frame number
* Measurement type

Numeric measurements also carry units for each row.

The frame value lets the controller distinguish a current measurement from an old cached value without repeatedly reading the physical sensor.

## Measurement Rows

A single sensor can return more than one related value.

Examples include a DHT sensor, which can return:

1. Temperature
2. Humidity
3. Heat index

Helpers allow a caller to request a specific row as a `HydroSingleMeasurement`.

Triggers, balancers, and attachments store the row they are interested in.

## Units

Units travel with the value.

This is important because a number such as `25` is meaningless to control logic unless it also knows whether that means Celsius, Fahrenheit, liters, gallons, watts, PPM, or another unit.

Hydruino includes conversion helpers so compatible measurements can be converted into the units required by the consuming object.

## Calibration and Measurements

Sensor calibration is normally applied before a measurement becomes the engineering value used by triggers and balancers.

The preferred control path is:

`physical signal → sensor reading → calibration → engineering units → trigger/balancer`

Do not compensate for a poorly calibrated sensor by hiding correction values inside unrelated scheduler targets.

## Logger

The system logger records controller events.

Depending on the enabled hardware and configuration, logging can be written to external storage and can also be visible through debug output.

Logs are useful for understanding **what the controller decided to do**.

Examples include state changes, warnings, process transitions, and maintenance-related events.

## Publisher

The publisher records measured system data at intervals.

Publishing can target daily CSV files on supported storage. MQTT publishing is also available when networking and MQTT support are enabled.

Data publishing is useful for understanding **what the system measured over time**.

That makes logs and published measurements complementary rather than interchangeable.

## MQTT Is Optional

MQTT requires networking and an MQTT broker.

It is not required for local sensor acquisition, balancing, scheduling, or file-based logging.

A remote grow system can therefore collect local CSV data and run its automation without any network connection.

## Reporting Intervals

The scheduler also maintains reporting intervals for environmental data.

Choosing a reporting interval is a tradeoff.

Very frequent logging gives more detail but increases file size, storage writes, network traffic, and processing.

Slow-changing environmental measurements often do not need to be stored at the same rate that the control loop polls them.

## Data Quality

Recorded data should be interpreted with the same care as live control data.

Check:

* Sensor calibration
* Units
* Sensor location
* Sampling interval
* Timestamp accuracy
* Whether a value was measured or derived
* Whether an actuator had recently changed the process

A dense CSV file does not automatically mean the underlying measurement is accurate.
