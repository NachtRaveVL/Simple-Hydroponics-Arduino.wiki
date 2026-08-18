# Crops Data & Library

Hydruino includes a built-in crop database so the scheduler can start with reasonable growth-stage and environmental targets.

The current `develop` branch contains **77 built-in crop profiles**.

The database is intended as a useful starting point, not a substitute for cultivar-specific grow data or measurements from the real installation.

## Crop Data Fields

Each `HydroCropsLibData` record contains:

* Crop type
* Crop name
* Total grow duration
* Growth-phase durations
* Daily light hours by phase
* pH range
* EC range
* Night feeding multiplier
* Water-temperature range
* Air-temperature range
* CO2 targets
* Crop behavior flags

## Canonical Units

The built-in data uses these units:

| Field | Unit |
| --- | --- |
| `totalGrowWeeks` | weeks |
| `phaseDurationWeeks` | weeks |
| `dailyLightHours` | hours per day |
| `phRange` | pH |
| `tdsRange` | **EC in mS/cm** |
| `nightlyFeedRate` | unitless multiplier |
| `waterTempRange` | °C |
| `airTempRange` | °C |
| `co2Levels` | PPM |

### About `tdsRange`

The field name is historical.

In the current crop database it stores **electrical conductivity in mS/cm**, not TDS PPM.

That distinction matters because EC and TDS values are not numerically interchangeable without choosing a conversion convention.

The scheduler and tests should treat the built-in values according to the stored unit, not according to the legacy member name.

## Growth Phases

The phase-duration and daily-light arrays use the main crop phases defined by the library.

A crop object calculates its current grow week from the sow date, then resolves the current crop phase.

The scheduler uses that phase to choose the appropriate lighting and environmental targets.

## Crop Flags

Crop records can mark characteristics including:

* Invasive
* Vining
* Large growth habit
* Perennial
* Toxic to common household pets
* Benefits from pruning
* Benefits from morning spraying

These flags let the rest of the controller make maintenance or scheduling decisions without hard-coding plant names.

They should still be treated as general guidance.

## Why the Library Uses Checkout and Return

Loading every crop profile into SRAM at once would waste scarce memory on many microcontrollers.

`HydroCropsLibrary` therefore uses a checkout model.

When a crop needs its data:

1. The crop checks out the record.
2. The library loads it if it is not already resident.
3. A reference count records how many crops are using it.
4. A crop returns the record when it is no longer needed.
5. Unused data can be released.

Several crops of the same type can therefore share one loaded crop-data record.

## Built-In Flash Data

Unless `HYDRO_DISABLE_BUILTIN_DATA` is defined, the built-in crop records are stored as JSON strings in program Flash/PROGMEM.

This keeps the source data readable while avoiding permanent SRAM use.

## External Crop Data

The crop library can instead be pointed at:

* SD-card crop data
* EEPROM crop data

The records can be JSON or binary depending on the selected storage mode.

The `DataWriter` example is the reference for exporting library data to external storage.

External data can save program Flash on constrained MCUs.

## Custom Crop Data

`setUserCropData()` can add or replace a crop record at runtime.

`dropUserCropData()` removes user-supplied data.

When user crop data changes, crops of that type are forced to check out the updated information and recalculate their growth parameters.

This is useful for:

* A known cultivar
* A local nutrient program
* A different lighting strategy
* A custom plant not represented well by the defaults
* Controlled experiments

## Custom Additives

Hydruino also supports custom additive data with weekly dosing-rate arrays.

That is separate from crop data.

The crop describes what the plant needs. Additive data describes how a custom concentrate is dosed into the nutrient system.

## Treat the Database as an Engineering Baseline

Environmental targets published for plants often vary between sources because the correct value depends on the whole grow method.

Before relying on a profile, consider:

* Cultivar
* Growth phase
* Substrate
* Root-zone aeration
* Light intensity and spectrum
* Nutrient formulation
* Water source
* Temperature
* Humidity and airflow
* CO2 strategy
* Sensor calibration

The database gives Hydruino a coherent default model. The final grow recipe still needs validation in the actual system.
