# Hydruino Wiki

Hydruino is a configurable automation controller for hydroponic grow systems built around Arduino-compatible microcontrollers. The current `develop` branch is **Simple-Hydroponics-Arduino v0.7.0.0**.

The project is designed so the controller can run completely offline. An RTC plus a known location is enough for normal time-based operation. GPS can provide location and time when fitted. WiFi, Ethernet, MQTT, remote UI access, and other network features are optional additions rather than requirements.

Hydruino is easiest to understand as a group of cooperating objects:

**Sensors → Measurements → Triggers / Balancers → Actuators**

At the same time:

**Crop data → Crops → Feed Reservoir → Scheduler → Feeding and Lighting**

Power rails sit beside those paths and decide whether an actuator is allowed to start based on the available electrical capacity.

## Where to Start

If this is the first time working with Hydruino, read these pages in order:

1. [[Controller Overview]]
2. [[Objects & Data]]
3. [[Sensors]]
4. [[Actuators]]
5. [[Reservoirs]]
6. [[Crops]]
7. [[Balancers & Scheduling]]

The remaining pages cover the supporting systems in more detail.

## Main Pages

* [[Controller Overview]] - How the controller fits together and what runs during normal operation
* [[Objects & Data]] - Object identity, attachments, linkages, serialization, autosave, and calibration
* [[Actuators]] - Relays, pumps, variable outputs, activation handles, and actuator safety
* [[Sensors]] - Binary, analog, DHT, and DS18-series sensors, polling, interrupts, and calibration
* [[Crops]] - Timed and adaptive crops, growth stages, feeding weights, and watering cadence
* [[Reservoirs]] - Fluid, feed, and infinite reservoirs, including environmental sensor and balancer attachments
* [[Rails]] - Simple and regulated power rails and actuator capacity limiting
* [[Triggers]] - Measurement value and range triggers with de-trigger tolerance and delay
* [[Balancers & Scheduling]] - Environmental regulation, dosing, feeding stages, and lighting stages
* [[Measurements & Publishing]] - Measurement objects, units, timestamps, logging, CSV publishing, and MQTT
* [[Crops Data & Library]] - The built-in crop database, units, crop flags, external storage, and custom crop data
* [[Extra Goodies Supplied]] - Examples, host tests, data writer tools, optional UI, and useful support files

## A Useful Mental Model

Hydruino does not treat a hydroponic system as one giant state machine. Physical equipment is represented as reusable objects and linked together.

A pH probe is a sensor. A pH dosing pump is an actuator. A feed reservoir owns the relationship to the pH sensor and its pH balancer. The balancer decides whether the measured pH is outside the target range and requests the appropriate dosing actuator. The scheduler changes the target setpoints as crop requirements change and coordinates when a feeding process is allowed to advance.

That separation is important. Sensors measure. Triggers detect conditions. Balancers regulate a measured variable. Actuators perform physical work. Reservoirs and crops describe the grow system. The scheduler coordinates the larger process.

## Offline First

Networking is not part of the core control loop. A system can be built without WiFi or Ethernet and still retain scheduling, sensor polling, control, storage, display, and local logging features appropriate to the hardware that is installed.

When networking is enabled, it can add MQTT publishing, remote GUI access, network-backed storage, and other integrations. Loss of a network connection should not be treated as loss of the basic hydroponic controller.

## A Note on Real Grow Systems

The crop database and default environmental values are starting points. Cultivar, root-zone design, substrate, nutrient chemistry, lighting, airflow, water quality, sensor placement, and calibration can all change the correct operating targets.

Hydruino provides the control framework. The person building the system is still responsible for validating the physical setup and the biological targets being used.
