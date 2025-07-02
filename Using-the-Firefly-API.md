The Firefly API allows modders to use the Firefly effects in their mods, eg. to create an effect for an FTL engine.

It works by being a dependency of both Firefly and the other mod, which doesn't make Firefly a hard dependency and doesn't require to use Reflection.

For an example usage with code comments, see [this](https://github.com/M1rageDev/FireflyOverrideExample/) repo. It showcases everything that the API has to offer, and is setup with KSP Build Tools, which builds the mod with Github Actions and does all the dependency work.