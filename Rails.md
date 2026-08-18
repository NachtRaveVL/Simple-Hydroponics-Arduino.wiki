# Rails

Power rails give Hydruino a way to model electrical capacity before an actuator is allowed to turn on.

They are not a replacement for fuses, breakers, current limiting, or other hardware protection. They are an automation-level resource and interlock mechanism.

## Why Rails Exist

A grow controller may have many actuators that are individually valid but cannot all run at once.

Examples include:

* Several large pumps on one supply
* Heaters and grow lights sharing a limited circuit
* A DC supply with a known current limit
* A battery-powered installation with a strict load budget

An actuator can attach to a rail. Before enabling, the actuator asks the rail whether activation is allowed.

## Simple Rail

`HydroSimpleRail` limits the number of simultaneously active devices.

The rail tracks:

* Current active count
* Maximum active count

This is intentionally simple.

It works well when the connected loads are similar enough that "two devices at once" is a useful approximation.

For example, if three identical pumps share a supply that can safely run two, a simple rail can prevent the third from starting until capacity becomes available.

## Regulated Rail

`HydroRegulatedRail` models an actual power limit.

It adds:

* Maximum configured power
* Power-usage sensor attachment
* Limit trigger

The rail can use the measured load to decide whether another actuator may start.

This is better suited to systems where connected devices have very different power consumption.

## Continuous Power Usage

Actuators can store a continuous power-usage measurement.

That gives the rail and other controller logic information about the expected load of a device.

Measured rail power and per-actuator expected power can be used together to make better activation decisions than a simple count alone.

## Capacity Signals

Rails expose a capacity signal so other parts of the controller can react when usable capacity changes.

The important design idea is that high-level processes do not need to know the electrical details of every load. They request an actuator, and the rail decides whether the shared power resource can support it.

## Hardware Protection Still Comes First

A software rail can stop a requested activation. It cannot protect against:

* A welded relay
* Shorted wiring
* Failed insulation
* Incorrect conductor sizing
* Ground faults
* Water ingress
* A controller crash that leaves external hardware energized

Use appropriately rated hardware protection for the actual voltage, current, environment, and applicable electrical requirements.
