# Balancers & Scheduling

Balancers and the scheduler solve two different control problems.

**Balancers regulate a measured variable.**

**The scheduler coordinates the larger feeding and lighting process.**

Understanding that split makes the Hydruino architecture much easier to follow.

# Balancers

A `HydroBalancer` watches a sensor measurement and compares it with a target setpoint and allowed range.

It owns two actuator lists:

* Increment actuators
* Decrement actuators

The meaning depends on the variable being controlled.

For pH, a pH-up dosing pump may be an increment actuator and pH-down may be a decrement actuator.

For temperature, a heater may increment and a fan or chiller may decrement.

The balancer reports a `Hydro_BalancingState` and disables its active requests when control is no longer needed.

## Linear Edge Balancer

`HydroLinearEdgeBalancer` is intended for equipment such as fans and heaters.

It can use a sharp control edge or a linear-gradient region.

A zero-length edge behaves more like a simple switching threshold. A non-zero edge allows output to vary across a region rather than jumping immediately from one extreme to another.

That is useful for variable environmental equipment where a proportional response makes sense.

## Timed Dosing Balancer

`HydroTimedDosingBalancer` is designed for fluid dosing.

It works in discrete dosing steps and waits for a configured mixing time before deciding what to do next.

This is important for chemistry. A pH or nutrient concentrate needs time to disperse through the reservoir before another measurement should be trusted as the result of that dose.

The balancer can change its subsequent dosing amount based on how the measured value responded.

Scheduler dosing-rate settings modify the effective dose aggressiveness.

# Scheduler

`HydroScheduler` manages daily crop-support processes.

It is responsible for:

* Creating and updating feed processes
* Creating and updating lighting processes
* Setting up reservoir balancers
* Combining crop requirements into environmental setpoints
* Tracking day changes
* Calculating daily twilight
* Broadcasting important time and process changes

## Feeding Stages

A feeding process moves through:

`Init → TopOff → PreFeed → Feed → Drain → Done`

### Init

The process determines what the reservoir and attached crops need for the next feeding.

### TopOff

The system can bring the feed reservoir to the required fluid level before nutrient preparation.

### PreFeed

This is the preparation stage.

Balancers can bring the solution toward the required pH, EC, and temperature targets. Aeration can also be run before the actual feeding stage.

The scheduler has a configurable pre-feed aerator duration.

### Feed

The crop feeding process is active.

Timed or adaptive crop requests determine whether the crops actually need feeding, while the scheduler enforces the larger feeding process and any configured daily limits.

### Drain

Systems that require a drain step can perform it after feeding.

### Done

The process waits until another feed cycle is needed.

## Environmental Setpoints

For a feed reservoir, the scheduler can calculate target values for:

* pH
* EC/TDS
* Water temperature
* Air temperature
* CO2

Those values come from the crop data attached to that feeding channel.

When several crops share a feed reservoir, their requirements are combined and weighted. This is why compatible crops should be grouped together.

## Nutrient and Additive Dosing

Scheduler data includes:

* Base feed multiplier
* Weekly nutrient dosing rates
* Standard fresh-water and pH dosing rates
* Flush-week controls

The dosing balancer uses those rates when calculating how aggressively an attached dosing actuator should operate.

The library calls the legacy concentration field `tdsRange`, but the built-in crop data stores **EC in mS/cm** there.

Do not enter PPM values into that field unless the code is explicitly converted to support them.

## Lighting Stages

A lighting process moves through:

`Init → Spray → Light → NatLight → Done`

The scheduler uses the attached crop data to calculate required daily light hours.

Pre-dawn spraying can be scheduled for crops that use it.

Natural-light augmentation can also be enabled. In that mode, calculated sunrise and sunset times allow artificial grow lighting to turn off while sufficient natural daylight is expected, then resume as needed.

Networking is not required for this calculation.

## Testing Balancers

Balancer tests should change the measured condition and verify that the controller changes its balancing state and actuator requests accordingly.

Useful test cases include:

* Below setpoint
* Inside target range
* Above setpoint
* Crossing into range
* Crossing out of range
* Dosing followed by mixing delay
* Direction reversal
* Disabled balancer
* Missing or stale measurement
* Changing scheduler setpoint

For a grow controller, this behavior matters more than simply proving that a class constructor runs. The test should verify that changing environmental conditions produces the expected control response.
