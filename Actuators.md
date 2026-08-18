# Actuators

Actuators are the parts of Hydruino that make something physical happen.

Typical examples include:

* Pumps
* Solenoid valves
* Grow-light relays
* Fans
* Heaters
* Aerators
* Dosing pumps
* Variable-output devices

Hydruino separates the request to run an actuator from the low-level output pin that actually drives the equipment.

## Base Actuator

`HydroActuator` tracks:

* Actuator identity and type
* Parent power rail
* Parent reservoir
* Continuous power usage
* Calibration data
* Current activation state
* Active activation handles
* Enablement mode

Before enabling, an actuator can ask its attached reservoir and power rail whether activation is currently allowed.

This creates a common safety and resource-control layer instead of requiring every scheduler or balancer to duplicate those checks.

## Activation Handles

An actuator is enabled through `HydroActivationHandle`.

The handle represents an active request for a direction, intensity, and optional duration. The handle must remain alive for the request to remain active.

This is useful because several parts of the controller may have a reason to request the same physical device.

For example, a fan might be requested by temperature regulation while another process is also keeping it on. Activation handling provides a place to arbitrate those overlapping requests.

The actuator's enable mode determines whether handles are processed in a serial or parallel style and how the final requested output is resolved.

## Relay Actuators

`HydroRelayActuator` is the standard binary on/off output.

It is appropriate for equipment that is either fully energized or fully off, such as a relay-controlled grow light, heater, valve, fan, or aerator.

The output pin is represented by `HydroDigitalPin`, so the rest of the controller does not need to know the pin-level details.

## Relay Pump Actuators

`HydroRelayPumpActuator` extends the relay actuator with pump behavior.

A pump can be attached to:

* A source reservoir
* A destination reservoir
* An optional flow-rate sensor

The controller can request pumping by time or by volume.

If a reliable flow-rate measurement or calibrated continuous flow rate is available, volume-based pumping can be more meaningful than a fixed time alone. The physical system still needs validation because tubing head, pump wear, fluid viscosity, restrictions, and supply voltage can all change real flow.

## Variable Actuators

`HydroVariableActuator` drives a normalized analog output.

This is used for devices that can accept a variable control level instead of simple on/off control.

User calibration can map the normalized drive intensity to a physical quantity when needed.

## Variable Pumps

The class slot for a variable or throttled pump exists in the actuator type model, but the concrete `HydroVariablePumpActuator` remains a TODO in the current `develop` source.

Do not design a system around that class as though it is already implemented.

A variable output and a separate flow-control design may still be possible in custom code, but that is different from the library providing a finished variable-pump object.

## Parent Reservoirs

An actuator may be associated with a reservoir so the reservoir can reject an operation that does not make sense or is unsafe for its current state.

Pump source and destination relationships are more specific and are part of the pump actuator itself.

This is one of the reasons Hydruino models reservoirs as real objects rather than only numeric tank IDs.

## Parent Power Rails

An actuator can also belong to a [[Rails]].

A rail can refuse activation when too many devices are already running or when measured power usage has reached a configured limit.

This lets high-level automation request equipment without assuming unlimited electrical capacity.

## Calibration

Actuator calibration uses the same linear `Ax + B` model described in [[Objects & Data]].

The base actuator can convert between normalized drive intensity and calibrated output units.

A good example is a variable device where `0.0` to `1.0` does not map perfectly to the physical effect expected by the rest of the system.

## Designing Real Hardware

Software arbitration is useful, but it does not replace hardware protection.

For mains-powered pumps, heaters, or lights, use properly rated switching devices, fusing, grounding, isolation, enclosure practices, and fail-safe hardware appropriate to the installation.

Hydroponics adds water to the same environment. Design the electrical system with that in mind.
