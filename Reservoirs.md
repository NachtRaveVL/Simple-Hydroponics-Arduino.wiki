## Basics

A `Reservoir` is a controller object that can manage a contained volume of fluid/liquid, and gives an attachment point for related crops and sensors. Reservoirs are primarily concerned with their ability to determine their "filled" or "empty" statuses. Such is used when pumps are told to pump, such that when a reservoir is empty the pump will automatically shut itself off. Likewise, during feeding, the Scheduler will ensure the feed reservoir is topped off with water before it attempts to balance pH and nutrients.

Reservoirs come in a variety of types: fluid reservoirs (good for holding onto various mixing solutions), feed reservoirs (the reservoir water used for feeding a bunch of Crops), and infinite pipe reservoirs (basically your drainage pipes and water mains - can be thought of as 'infinite').

### Supported Reservoirs:

- **Feed water**: reservoir that will be used in the feeding of Crops
- **Drainage water**: reservoir used to dump used water into (if available/depending on system setup)
- **Nutrient premix**: premix nutrient solution that increases TDS measure (used for both A and B base types, so long as 1:1 dosing)
- **Fresh water**: water that can be used to dilute measurements to decrease them, or fill a reservoir
- **pH up solution**: basic solution that increases alkalinity
- **pH down solution**: acidic solution that decreases alkalinity (pro-tip: more often to be used than pH-Up)
- & up to 16 custom additives

### Additives & Customization

While using premix nutrients is already programmed into the system, custom additives can also be set up and used additionally, so long as a dosing pump linkage exists. As of this writing, 16 additional custom additives can be specified by the system, which then get loaded and used when the Scheduler is calculating nutrient feeding settings for a given feed reservoir's feed Balancer during feeding. Note that custom additive data is very memory intensive, however, and uses up memory very quickly - going ham can stress smaller MCUs.

As of this writing, the kinds of additive data that is available/can be customized in Hydruino include:
- Name of additive
- Weekly dosing multiplier (up to 16 weeks, used during feed water balancing)

Also note that, by default, Hydruino's Scheduler also gets up to 16 custom weeks of weekly feed multipliers for the base nutrient premix, which is by default initialized to a default basic feeding chart (but still customizable). Additionally, the last grow week can be set as a Flush week where only fresh water feeds through any feed channels (nutrient feed multipliers for last week being zero'ed).