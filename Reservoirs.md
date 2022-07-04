## Basics

Reservoirs is the name given to liquid containers that hold onto a volume of liquid in a hydroponics system. Reservoirs are primarily concerned with their ability to determine their "filled" or "empty" status. Such is used when pumps are told to pump, such that when a reservoir is empty the pump will automatically shut itself off. Likewise, during feeding, the Scheduler will ensure the feed reservoir is topped off with water before it attempts to balance pH and nutrients.

Reservoirs come in three main flavors: liquid reservoirs (good for holding onto various mixing solutions), feed reservoirs (the reservoir water used for feeding a bunch of Crops), and infinite pipe reservoirs (basically your drainage pipes and water mains - can be thought of as 'infinite').

### Supported Reservoirs:

As of this writing, the following reservoir types are programmed into Hydruino (specified by the `ReservoirType` enumeration):
- **Feed water**: reservoir that will be used in the feeding of Crops
- **Drainage water**: reservoir used to dump used water into (if available/depending on system setup)
- **Nutrient premix**: premix nutrient solution that increases TDS measure (used for both A and B base types, so long as 1:1 dosing)
- **Fresh water**: water that can be used to dilute measurements to decrease them, or fill a reservoir
- **pH up solution**: solution that increases alkalinity
- **pH down solution**: solution that decreases alkalinity (pro-tip: more often to be used than pH-Up)
- **& custom additives**: custom additive solutions that can be mixed into feed water (and have a custom feeding schedule created)

### Additives & Customization

While using premix nutrients is already programmed into the system, custom additives can also be set up and used additionally, so long as a dosing pump linkage exists. As of this writing, 16 additional custom additives can be specified by the system, which then get loaded and used when the Scheduler is calculating nutrient feeding settings for a given feed reservoir's feed Balancer during feeding. Note that custom additive data is very memory intensive, however, and uses up memory very quickly - going ham can stress smaller MCUs.

As of this writing, the kinds of additive data that is available/can be customized in Hydruino include:
- Name of additive
- Weekly feed multipliers (up to 18 weeks - expected to be entered as percentages, but can be specified in mL/L or mL/gal too)

Also note that, by default, Hydruino's Scheduler also gets up to 18 custom weeks of weekly feed multipliers for base nutrient premix, which is by default initialized to a default basic feeding chart (but still customizable). Additionally, the last grow week can be set as a Flush week where only pH balanced water feeds through the system (nutrient feed multipliers for last week being zero'ed).