# Writing planet pack configs

Planet pack configs are configs, which can modify multiple bodies at once. These can be useful for (as the name suggests) planet packs, where every body can have a certain strength multiplier.

Here's a template config (taken from RSS):
```
ATMOFX_PLANET_PACK:NEEDS[RealSolarSystem|SolSystem]
{
	name = RSS_Configs
	
	strength_multiplier = 1
	transition_offset = 0.2
	
	affected_bodies = Venus, Earth, Mars, Jupiter, Saturn, Titan, Uranus, Neptune
}
```

## Value explanations
- **name** - The name of the planet pack config, needs to be unique
- **strength_multiplier** - Overall strength multiplier for the entire planet pack
- **transition_offset** - Offsets the aeroFX strength by this value (0-1). **Should be left at 0 in most cases.**
- **affected_bodies** - Specifies which celestial bodies are affected by the config. Make sure to separate the items with a comma (,) 
