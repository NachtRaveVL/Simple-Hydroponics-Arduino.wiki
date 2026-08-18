# Controller Overview

Hydruino provides a common controller around the physical parts of a hydroponic grow system. It keeps track of objects, time, storage, sensor polling, automation, scheduling, logging, and optional user interfaces.

The current `develop` architecture is built around small objects with clear jobs rather than one monolithic controller routine.

## Core Control Flow

A typical closed-loop control path looks like this:

1. A **sensor** takes a measurement.
2. The measurement contains a value, units, timestamp, and polling frame.
3. A **trigger** or **balancer** consumes the relevant measurement row.
4. A trigger reports a state change, or a balancer decides whether the measured value needs to increase or decrease.
5. One or more **actuators** receive activation requests.
6. The actuator checks its parent reservoir and power rail before enabling.
7. New measurements feed back into the process until the target condition is reached.

Crop feeding adds another layer:

1. A **crop** tracks its growth week and crop phase.
2. Crop targets come from the crop library.
3. Crops are attached to a **feed reservoir**.
4. The feed reservoir acts as the environmental hub for that feeding channel.
5. The **scheduler** combines the needs of the attached crops and manages feeding, dosing, aeration, draining, lighting, and related stages.

See [[Balancers & Scheduling]] for the process details.

## Controller Responsibilities

The `Hydruino` controller owns the system-wide services used by the objects. These include:

* Object registration and lookup
* Main update processing
* RTC and system time
* Location information used for sunrise, sunset, and natural-light calculations
* EEPROM, SD card, and optional WiFi-backed storage
* Autosave and configuration loading
* Sensor polling timing
* Scheduler, logger, and publisher state
* Optional networking
* Optional local and remote UI support
* Unit and measurement-mode settings

The object classes do the hardware-specific or domain-specific work. The controller gives them a common environment in which to operate.

## Configuration and Startup

A system can start from a programmatically created configuration or load a saved configuration from supported storage.

Configuration data can be represented as human-readable JSON or compact binary data. System data includes the active measurement mode, time-zone offset, polling interval, autosave settings, location, and scheduler/logger/publisher settings.

Objects also serialize their own state. This allows a system made from crops, sensors, actuators, reservoirs, and rails to be reconstructed from saved data.

See [[Objects & Data]] for how identities, revisions, and serialization work.

## Time and Location

Hydruino uses time for far more than displaying a clock. Growth weeks, watering cadence, lighting schedules, reporting, autosave, and daily scheduler transitions all depend on it.

For a fully offline build, an RTC is the normal time source. A GPS receiver can be added, but it is not required if the installation location is known.

The project uses SolarCalculator for solar-position and twilight calculations. This allows natural-light scheduling without an Internet service.

## Networking Is Optional

WiFi, external ESP-AT WiFi, Ethernet, MQTT, and remote GUI features are compile-time or setup options.

A basic controller does not need a network connection. The local scheduler and control logic continue to depend on local time, measurements, and configured objects rather than a cloud service.

This matters for grow systems because the automation should not become dependent on an external service remaining available.

## UI Modes

The project supports different UI footprints.

* **Disabled UI** removes the GUI code for constrained devices.
* **Minimal UI** keeps the compiled system smaller and is intended for builds where the object structure is mostly established in the sketch.
* **Full UI** targets larger MCUs and includes a broader set of runtime configuration features.

The GUI is based on tcMenu and can work with a range of displays and input devices when those features are enabled.

## Host Tests

The `develop` branch includes host-side tests that can be run without an Arduino connected.

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
python3 tests/validate_source.py
```

These tests are especially useful for scheduler, balancer, source-data, serialization, and other logic that does not require real MCU peripherals.

Hardware validation is still required for electrical behavior, device timing, sensor libraries, pumps, relays, and other physical I/O.

## Source Map

The most useful source files when learning the controller are:

* `src/Hydruino.h` and `src/Hydruino.cpp` - main controller
* `src/HydroObject.*` - object model
* `src/HydroSensors.*` - sensors
* `src/HydroActuators.*` - actuators and pumps
* `src/HydroReservoirs.*` - reservoirs and feeding channels
* `src/HydroCrops.*` - crop objects
* `src/HydroCropsLibrary.*` - crop database loading
* `src/HydroBalancers.*` - closed-loop environmental control
* `src/HydroScheduler.*` - feeding and lighting process coordination
* `src/HydroMeasurements.*` - measurement representation
* `src/HydroTriggers.*` - threshold and range state detection
* `src/HydroRails.*` - power-capacity controls

The `examples` directory is the best place to see those pieces assembled into complete systems.
