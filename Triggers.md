# Triggers

Triggers turn measurements into state changes.

They are used anywhere the controller needs to answer a question such as:

* Is the tank empty?
* Is the water level full?
* Is moisture below the watering threshold?
* Is power usage too high?
* Is a measurement outside an acceptable range?

A trigger does not directly represent the sensor. It attaches to a sensor and watches one measurement row.

## Trigger Base

`HydroTrigger` stores:

* Sensor attachment
* Measurement row
* Measurement units
* Current trigger state
* De-trigger tolerance
* De-trigger delay
* Trigger signal

The trigger updates when new measurements arrive.

## Measurement Value Trigger

`HydroMeasurementValueTrigger` compares a measurement to one threshold.

It can trigger either below or above that value.

Typical examples include:

* Trigger below a minimum water level
* Trigger below a soil-moisture threshold
* Trigger above a maximum power reading
* Trigger below a minimum temperature

## Measurement Range Trigger

`HydroMeasurementRangeTrigger` uses a low and high limit.

It can trigger when the measurement is outside the range or when it is inside the range, depending on configuration.

This is useful for conditions that have two meaningful boundaries.

## De-Trigger Tolerance

Real sensors are noisy.

If a trigger changed state exactly at one numeric threshold, a measurement hovering around that number could rapidly switch on and off.

The de-trigger tolerance gives the value extra distance to travel before the trigger is allowed to clear.

That produces hysteresis-like behavior.

Example:

* Trigger when pH falls below `5.8`
* Do not clear until it has risen above `5.9`

The exact values depend on the sensor and process being controlled.

## De-Trigger Delay

A trigger can also require the cleared condition to remain valid for a period of time before de-triggering.

This is useful when the measured variable moves around after an actuator changes state.

Tolerance and delay can be used together.

## Measurement Rows

Some sensors produce several values in one measurement.

A DHT sensor, for example, provides temperature, humidity, and heat index.

The trigger stores the row it should watch so a humidity trigger does not accidentally compare the temperature value.

## Units

Triggers can work in explicit measurement units.

This keeps the threshold meaningful even when the system's measurement mode changes or the attached sensor reports a convertible unit.

## Triggers Versus Balancers

A trigger answers a state question.

A [[Balancers & Scheduling]] actively drives equipment toward a setpoint.

Use a trigger for things like "tank empty" or "too windy".

Use a balancer when the system needs to decide between increasing, decreasing, or holding a continuously measured environmental variable.
