# Extra Goodies Supplied

The Hydruino repository contains more than the core `src` directory.

Several supplied examples and support files are useful for learning the architecture, validating changes, and preparing a real controller.

## Examples

The current `develop` branch includes:

### `examples/SimpleDWC`

A compact deep-water-culture example.

This is useful when learning the basic relationship between a feed reservoir, sensors, actuators, and a small number of crops.

### `examples/VerticalNFT`

The primary example for a more complete hydroponic system.

It is a good place to see how setup defines, object creation, storage, and controller features are assembled in one project.

### `examples/FullSystem`

A broad system build intended for larger MCUs where code size is less constrained.

This is useful when a feature-rich UI and runtime configuration are more important than minimizing Flash usage.

### `examples/DataWriter`

Exports built-in library data to supported external storage.

Use it when `HYDRO_DISABLE_BUILTIN_DATA` is used to save program Flash or when preparing an external crop-data library.

## Host-Side Tests

Logic tests can run without an Arduino:

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
python3 tests/validate_source.py
```

The host suite is the fastest way to validate source-data assumptions, scheduler logic, balancer behavior, serialization helpers, and other code that does not require MCU peripherals.

## Hardware Tests Still Matter

Host tests cannot prove:

* Actual ADC accuracy
* I2C or OneWire electrical behavior
* Relay timing
* Pump flow
* Sensor noise
* Power-supply capacity
* GPIO voltage compatibility
* Real fluid mixing
* Plant response

Use host tests for software logic and real hardware for the parts that depend on physics.

## Optional UI

Hydruino can be compiled without the GUI or with tcMenu-based UI support.

Depending on the target, supported display and input options can include LCD, OLED, TFT, touch, keypads, joysticks, encoders, and buttons.

The exact driver libraries are selected through the project configuration and compile-time options.

## Optional Networking

The library can support WiFi, external ESP-AT WiFi, or Ethernet when enabled.

MQTT and remote UI features build on those connections.

None of these are required for the base controller to schedule watering, regulate the environment, or use local storage.

## External Storage

EEPROM and SD storage can be used for:

* System configuration
* Autosave
* Logs
* Published CSV data
* Externalized library data

Keeping a copy of known-good configuration outside the controller is useful when experimenting with new firmware or data formats.

## `extra`

The repository's `extra` directory includes support material such as selected device documentation and project-related files.

Always check the exact part number and revision against the hardware actually fitted to the controller.

A PDF bundled with the project is a convenience, not proof that every module sold under a similar product name has the same electrical design.
