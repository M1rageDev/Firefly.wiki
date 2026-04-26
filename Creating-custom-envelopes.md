# Creating custom part envelope meshes
Envelope meshes are separate part meshes which the mod generates effects from. If a part doesn't have a custom one, then the mod will take the normal model and scale it up.

I highly recommend doing this in a separate .mu model, and adding it to the part with an MM patch, since otherwise the envelope mesh will be treated like a normal model when the user doesn't have this mod installed. If you follow these steps exactly though, the envelopes shouldn't get displayed anyways.

- Create the actual mesh, this [article](https://wiki.spacewarp.org/wiki/Configuring_the_reentry_effects) describes a nice method really well, or you can use Blender to shrinkwrap a sphere onto the model.
- Tag the model with "Icon_Hidden" and make sure the transform name contains "atmofx_envelope".
- Make the mesh have a completely transparent shader, to make it invisible for users without Firefly.