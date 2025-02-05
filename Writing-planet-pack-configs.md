# Writing planet pack configs

Planet pack configs are configs, which can modify multiple bodies at once. These can be useful for (as the name suggests) planet packs, where every body can have a certain strength multiplier.

Here's a template config (taken from RSS):
```
ATMOFX_PLANET_PACK:NEEDS[RealSolarSystem]
{
	name = RSS_Configs
	
	speed_multiplier = 1
	
	affected_bodies = Venus, Earth, Mars, Jupiter, Saturn, Titan, Uranus, Neptune
}
```

## Value explanations
- **name** - The name of the planet pack config, needs to be unique
- **speed_multiplier** - Overall strength multiplier for the entire planet pack
- **affected_bodies** - Specifies which celestial bodies are affected by the config. Make sure to separate the items with a comma (,) 
