# Writing body configs

These configs are used to define how the effects look for individual celestial bodies, like planets or moons. The reentry plasma changes color depending on the atmosphere composition and a few other factors.

For deciding the colors of your configs, **thunderchild** has made a periodic table of plasma colors, make sure to check it out [here](https://github.com/M1rageDev/Firefly/wiki/Useful-information#periodic-table-of-plasma-colors)!

**The glow colors should usually stay unchanged.**

If you want to leave a field at the default value, then you can just not write it at all (except for colors).

Firefly will use the default config (which looks the same as the one used for Kerbin) if it doesn't find a custom one.

Here's a template config, taken from Duna:
```
ATMOFX_BODY
{
	name = Duna
	config_version = 5
	
	strength_multiplier = 0.5
	
	length_multiplier = 1
	opacity_multiplier = 1
	glow_multiplier = 1
	wrap_opacity_multiplier = 1
	wrap_fresnel_modifier = 0
	
	particle_threshold = 1350
	
	streak_probability = 0.07
	streak_threshold = -0.5
	
	Color
	{
		glow = 191 80 50 1.4
		glow_hot = 191 90 65 2.5
		
		trail_primary = 76 116 191 2.5
		trail_secondary = 151 130 191 1.8
		trail_tertiary = 191 124 73 2
		trail_streak = 191 124 73 2
		
		wrap_layer = 191 124 73 2
		wrap_streak = 76 116 191 2.5
		
		shockwave = 34 41 191 3
	}
}

```

## Versioning
The config standard can change with updates, so you have to specify which config version are your configs written for.

Firefly won't load configs which are written for a version that doesn't match with the mod's install, and it will display an error message in the Error Manager window (the mod will still work normally though).

The current version is **5**.

## Value explanations
- **name** - This is the name of the celestial body that this config gets applied to
- **config_version** - The config version the config was written for. Check above for more info.
- **strength_multiplier** - Multiplier for the effect strength
- **length_multiplier** - Multiplier for the trail length
- **opacity_muliplier** - Multiplier for the trail opacity
- **glow_multiplier** - Multiplier for the glow opacity
- **wrap_opacity_multiplier** - Multiplier for the trail's wrap layer opacity
- **wrap_fresnel_modifier** - Modifier for the wrap layer's fresnel effect, bigger values make the wrap layer more opaque in front of the spacecraft
- **particle_threshold** - The airspeed threshold in m/s for particles to appear
- **streak_probability** - This gets added to the streak probability of the trail. Should be very low, look in the built-in configs for reference
- **streak_threshold** - This gets added to the streak strength threshold of the trail, which is 0.5 when this is left at 0. Overall range is 0-1, where 1 is 4000 and 0 is 0, in same units as effect strength

## Color explanations
Each color is composed of 4 values, RGB and HDR intensity. The final color is the result of `RGB * (2^intensity)`
- **glow** - The color of the glow of surfaces exposed to the airstream
- **glow_hot** - Also the glow color, but this one is more visible at higher strength.
- **trail_primary** - Used for the start of the trail
- **trail_secondary** - Used for most of the trail of the trail and randomly for the start
- **trail_tertiary** - Used for the ending of the trail
- **trail_streak** - Used for the trail streaks
- **wrap_layer** - Main color of the wrap layer
- **wrap_streak** - Streak color of the wrap layer
- **shockwave** - Color of the bowshock