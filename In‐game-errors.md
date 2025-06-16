## In-game errors

The mod has an error manager, which can inform the user about problems that it can potentially encounter, like bad configs or a bad install. They mostly come from the asset/config loader.

These problems will get logged as errors, and be displayed to the user in flight, as a separate window.

The errors can be either **serious** or **not serious**, the serious ones completely stop the mod from functioning, and the non-serious will still allow the mod to work, but something might look wrong.

The mod will try to guess what caused an error, here are the possible causes it can choose from:
- Incorrect install - the mod was probably installed wrong
- Config version mismatch - a config was written for an older/newer version of Firefly configs
- Bad config - a config is not properly written
- Other