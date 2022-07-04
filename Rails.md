## Basics

Rails is the name given to the power systems involved in hydroponics systems. Rails primarily concern themselves with a power management strategy that allows Actuators to activate and stay activated, while providing an attachment point for such. When too many devices on the same power supply are active, power can be drained from and affect other devices operating unless some sort of strategy is used to mitigate such - this is where Rails come in.

Power rails come in two main flavors: simple counting-based (where there is a set # of maximum devices that can activate at once), and regulated (attached to a power meter that measures power usage).

### Supported Rails

As of this writing, the following rail types are programmed into Hydruino (specified by the `RailType` enumeration):
- **AC 110V**: high-power AC power, main type used in US and others - used for powering water pumps, grow lights, etc.
- **AC 220V**: higher-powered AC power, more typical as main AC in EU and others but also used in US - similar in use to AC 110V
- **DC 5V**: standard DC power, used for powering basic componentry
- **DC 12V**: motor-level DC power, used for powering peristaltic pumps and other more powerful components
