# Crops

Crops tell Hydruino what is being grown, where it is in its growth cycle, and when it needs feeding.

A crop is attached to a feed reservoir. The scheduler uses the crop's library data and current growth stage to help calculate environmental targets for that reservoir.

## Crop Base

`HydroCrop` stores:

* Crop type
* Crop index
* Substrate type
* Sow time
* Feed reservoir attachment
* Current grow week
* Total grow weeks
* Current crop phase
* Feeding weight
* A checked-out copy of the crop's library data

The crop recalculates its growth parameters when the date changes.

## Growth Week and Crop Phase

The built-in crop data defines a total grow duration and the number of weeks spent in each main phase.

The current crop object compares the sow date to the current date to determine its grow week and phase.

Those values matter because crop data can change lighting and environmental targets by growth stage.

See [[Crops Data & Library]] for the units and data layout.

## Feeding Weight

Several crops can share one feed reservoir.

The feed reservoir and scheduler therefore need a way to combine the needs of those crops. `feedingWeight` lets one crop contribute more or less strongly than another when combined targets are calculated.

This does not magically make incompatible crops compatible.

The source specifically recommends keeping crop types and sow times reasonably similar within the same feed reservoir because the environment is regulated per feeding channel, not independently for every plant.

If two crops require substantially different EC, pH, temperature, or lighting conditions, separate feeding channels are usually the cleaner design.

## Timed Crops

`HydroTimedCrop` feeds for a configured **on duration** and has three supported cadence styles:

* A number of feedings per day
* A number of feedings per week
* An elapsed interval

The public setters are:

```cpp
setFeedingsPerDay(...)
setFeedingsPerWeek(...)
setFeedInterval(...)
```

The feeding duration is configured separately with `setFeedTimeOn()`.

This separation is important. "Run the pump for 15 minutes" answers a different question from "how often should this crop be watered?"

### Daily Cadence

A daily cadence distributes a configured number of feeding opportunities through the day.

This is useful for systems that naturally think in events per day.

### Weekly Cadence

A weekly cadence is useful for crops or substrates that need much less frequent watering.

### Elapsed Interval

An interval cadence waits a configured amount of elapsed time since the previous feeding.

This is the closest equivalent to the older on/off cycle style.

The serialized data retains a legacy off-time field so older configuration data can be migrated, but new code should use the explicit cadence APIs.

## Adaptive Crops

`HydroAdaptiveCrop` decides whether feeding is needed from a soil-moisture sensor and feeding trigger.

It carries:

* Soil-moisture sensor attachment
* Feeding trigger attachment
* Water-concentration units

This is intended for media or grow styles where a local moisture measurement is more useful than a fixed clock schedule.

The trigger handles the threshold behavior. The crop asks the trigger whether feeding is currently needed.

## Feeding Notifications

Crops receive notifications when feeding begins and ends.

This lets the crop update its own timing state and emit feeding-related signals without requiring the pump or scheduler to know the internal details of every crop class.

## Crop Data Is a Starting Point

The library values provide default targets, not a guarantee for every cultivar and system.

Root volume, substrate, nutrient formulation, lighting intensity, airflow, water chemistry, plant age, and local climate all matter.

Use the built-in data to get into the correct operating region, then validate the actual grow system with measurements and plant response.
