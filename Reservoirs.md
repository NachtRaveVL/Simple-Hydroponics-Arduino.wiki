# Reservoirs

Reservoirs are more than containers in Hydruino. They define fluid sources, destinations, feeding channels, volume state, and the environmental control points used by the scheduler.

## Reservoir Classes

The current model contains three main classes:

* `HydroFluidReservoir`
* `HydroFeedReservoir`
* `HydroInfiniteReservoir`

All derive from `HydroReservoir`.

## Base Reservoir

A reservoir has:

* Reservoir type and index
* Volume units
* Filled state
* Empty state
* Signals for filled and empty transitions

Reservoirs can participate in actuator authorization. This gives the physical fluid system a chance to reject an activation that is not valid for the current reservoir state.

## Fluid Reservoir

`HydroFluidReservoir` represents a finite liquid container.

It adds:

* Maximum volume
* Water-volume sensor attachment
* Filled trigger
* Empty trigger

The filled and empty conditions come from triggers rather than hard-coded assumptions about a particular sensor.

That means the same reservoir model can work with a float switch, analog level sensor, pressure-based estimate, or other supported measurement arrangement.

## Feed Reservoir

`HydroFeedReservoir` is the environmental hub of a feeding channel.

This is one of the most important objects in the entire Hydruino architecture.

A feed reservoir can attach to:

* Water pH sensor
* Water EC/TDS sensor
* Water-temperature sensor
* Air-temperature sensor
* Air CO2 sensor

It can also attach to balancers for:

* Water pH
* Water EC/TDS
* Water temperature
* Air temperature
* Air CO2

The scheduler uses those relationships when it prepares a feed solution and regulates the grow environment.

### Why Crop Grouping Matters

The source recommends keeping crop types and sow dates reasonably similar inside one feed reservoir.

Hydruino calculates feeding parameters per feed reservoir and combines the needs of attached crops, including their feeding weights.

One physical nutrient solution cannot simultaneously be pH 5.6 for one plant and pH 6.8 for another. The software therefore has to resolve a shared setpoint.

Group plants by compatible environmental requirements whenever practical.

## Maintenance Tracking

A feed reservoir records several useful dates and counters:

* Last water change
* Last pruning
* Last feeding
* Number of feedings today

The daily feeding count resets on a date change.

These values are used by scheduling and maintenance logic and are also useful for reporting.

## Infinite Reservoir

`HydroInfiniteReservoir` represents a source or sink that should be treated as effectively unlimited.

Examples include:

* A water main that is considered always filled
* A drain or waste line that is considered available as a destination

The class can be configured as always filled or not filled depending on the role being represented.

This avoids pretending that a pipe has the same finite volume behavior as a tank.

## Pumps and Reservoirs

A relay pump can have both a source reservoir and destination reservoir.

This lets Hydruino reason about the direction of fluid movement rather than treating a pump as an isolated relay.

Examples include:

* Fresh-water tank → feed reservoir
* Nutrient concentrate → feed reservoir
* pH up/down concentrate → feed reservoir
* Feed reservoir → grow channel
* Grow channel return → feed reservoir
* Feed reservoir → drain

## Reservoirs and the Scheduler

During a feeding process the scheduler can move through:

`Init → TopOff → PreFeed → Feed → Drain → Done`

The reservoir is the shared point where crop requirements, sensors, pumps, balancers, and process state come together.

See [[Balancers & Scheduling]] for the full control sequence.
