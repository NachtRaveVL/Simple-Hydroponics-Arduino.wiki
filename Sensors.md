## Basics

Sensors is the name given to the various scientific sensors that are fairly ubiquitous in many an Arduino starter kit. Sensors are typically analog and/or digital in nature, and most come already calibrated and ready for use. Digital sensors typically use the OneWire communication protocol to digitally transmit its Measurements. Analog devices have a variable voltage signal that can be read, refined, and then turned into usable Measurements. Both systems, at their core, utilize an ADC (analog-to-digital-conversion), some with the ability to have their analog resolution increased from 8-bits to up to 12-bits, giving more accurate measurements. Sensors are primary concerned with making measurements, on interval, and then broadcasting those measurements out for various Objects to utilize, as well as the Publisher to forward to data monitoring and logging systems.

Sensors come in a variety of main flavors: binary sensors (useful for level indicators and can exploit ISR capability), analog sensor (useful for basic analog measurements of any and all kinds), digital DHT* air temperature/humidity sensor (very common sensor), digital DS18* water temperature sensor (again, very common sensor), and digital TMP* soil moisture sensor (TODO).

### Supported Sensors

As of this writing, the following sensor types are programmed into Hydruino (specified by the `SensorType` enumeration):
- **Air temperature/humidity** (analog/digital DHT*)
- **Air CO2** (analog)
- **Water pH** (analog)
- **Water TDS/EC** (analog)
- **Water temperature** (analog/digital DS18*)
- **Soil moisture** (analog/digital TMP*)
- **Water pump flow** (analog/PWM)
- **Water level indicator** (binary)
- **Water height meter** (analog - includes ultrasonic distance sensors)
- **Power usage meter** (analog)
