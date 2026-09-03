# Objects & Data

Hydruino represents the grow system as a collection of identifiable objects connected through attachments and linkages.

The five main object families are:

* Actuators
* Sensors
* Crops
* Reservoirs
* Power rails

Balancers and triggers are normally **sub-objects**. They belong to larger system objects and share the identity and save-state relationship of their parent.

## Object Identity

Every main object has a `HydroIdentity`.

An identity records:

* The broad object family
* The object type within that family
* A position index
* A generated string key
* A hashed numeric key

The key allows the controller and serialized configuration to refer to the same logical object without depending on a raw C++ pointer.

This is important during save and restore. Pointer addresses are temporary. An object identity is stable enough to reconstruct the relationship later.

## Objects and Sub-Objects

`HydroObject` is the base used by the main registered objects.

It provides:

* Identity access
* Shared-pointer lookup
* Periodic `update()`
* Low-memory handling
* Linkage tracking
* Revision tracking
* Save-data allocation

`HydroSubObject` is used for smaller embedded control objects such as triggers and balancers. A sub-object has a parent and forwards modification state through that parent rather than being registered as a completely independent top-level system object.

## Attachments and Linkages

Most relationships in Hydruino are represented with attachment classes instead of permanent raw pointers.

Examples include:

* A sensor attached to a reservoir
* A crop attached to its feed reservoir
* A pump attached to source and destination reservoirs
* An actuator attached to a power rail
* A trigger attached to a sensor
* A balancer attached to a sensor and one or more actuators

This allows objects to be resolved by identity and reconnected after configuration loading.

Linkages also let an object know which other objects are depending on it. That becomes useful during object removal, configuration changes, and memory management.

## Revision Tracking

Each `HydroObject` carries a revision value and a modified flag.

Changing persistent configuration calls `bumpRevisionIfNeeded()`. Saving clears the modified state.

This gives autosave and configuration code a way to distinguish unchanged objects from objects whose persistent state has been edited.

## System and Object Data

Hydruino has a parallel set of `HydroData` structures used for serialization.

Examples include:

* `HydroSystemData`
* `HydroActuatorData`
* `HydroSensorData`
* `HydroCropData`
* `HydroReservoirData`
* `HydroRailData`
* `HydroCalibrationData`

The runtime object performs the work. The data object is the portable representation used to save and reconstruct it.

## JSON and Binary Storage

Configuration can be serialized as JSON or binary.

JSON is easier to inspect and edit by hand. Binary is smaller and faster to process on constrained hardware.

Supported backing stores depend on the hardware and enabled features. Common choices include EEPROM and SD card. WiFi-backed storage is optional and does not change the controller's ability to operate offline.

The system data also carries primary and fallback autosave modes plus an autosave interval.

## Data Migration

The 0.7.2.0 code contains migration hooks for data whose binary layout or meaning changed between versions.

One example is timed crop watering. Older configurations used an on/off timing pair. Current timed crops have explicit daily, weekly, or elapsed-interval cadence fields while retaining the old off-time field for compatibility.

The migration layer is there so a newer library can interpret older saved data rather than blindly treating old bytes as a new structure.

When moving between significant versions, keeping a backup of the original configuration is still recommended.

## Calibration

`HydroCalibrationData` stores a simple linear transform:

`y = A*x + B`

This is intentionally general. It can be used to convert a normalized analog reading into engineering units or map a normalized actuator output into a calibrated physical value.

Helper methods support:

* Two measured/calibrated points
* Two voltages plus an analog reference voltage
* A known minimum and maximum range
* A known scale
* Typical servo-style ranges

Sensors and actuators can each carry user calibration data.

Calibration belongs close to the physical device. Scheduler and balancer logic should work with calibrated engineering values rather than compensating for a badly scaled probe later in the control path.

## System Data

`HydroSystemData` includes the settings that affect the whole controller, such as:

* System mode
* Measurement mode
* Display and control-input mode
* System name
* Time-zone offset
* Polling interval
* Autosave configuration
* Location
* Optional network credentials
* Scheduler settings
* Logger settings
* Publisher settings

The saved WiFi password data is obfuscated for storage convenience. It should not be treated as strong credential encryption.

## Practical Rule

If a value changes how a physical or logical object behaves after a reboot, it probably belongs in that object's serialized data.

If it is only a temporary result of the current control loop, it usually belongs in runtime state instead.
