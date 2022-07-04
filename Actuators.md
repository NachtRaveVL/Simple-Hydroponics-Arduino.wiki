## Basics

Actuators is the name given to hydroponics equipment that can perform a function via power switch. Examples include pumps, heaters, fans, and others. Actuators primarily are concerned with engaging a device at some intensity, typically managed by the feeding Scheduler or one of its Balancers.

Actuators come in three main flavors: relay-based on/off switch, relay-based on/off pump (both water pump and peristaltic dosing pumps), and PWM-based (pulse width modulation, aka variable intensity).

### Supported Actuators

As of this writing, the following actuator types are programmed into Hydruino (specified by the `ActuatorType` enumeration):
- **Grow lights**: used to bathe the plants in artificial sunlight given their unique zone properties.
- **Water pump**: primary way of moving liquid around from one reservoir to another.
- **Peristaltic dosing pump**: Used for balancing alkalinity and proper nutrient levels during feedings.
- **Water heater**: used to warm feed water up to an acceptable temperature (for tropical zoned plants or colder climates).
- **Water aerator**: used to aerate the feed water before and during feedings.
- **Water sprayer/sprinkler**: used in the mornings, before grow lights turn on, to dose the plant's leaves in water.
- **Fan exhaust/circulation**: used for managing the CO2 and air temperature of grow tents.