# Creating custom part envelope meshes
Envelope meshes are separate part meshes which the mod generates effects from. If a part doesn't have a custom one, then the mod will take the normal model and scale it up.

I highly recommend doing this in a separate .mu model, and adding it to the part with an MM patch, since otherwise the envelope mesh will be treated like a normal model when the user doesn't have this mod installed.

- Create the actual mesh, I highly recommend this [article](https://wiki.spacewarp.org/wiki/Configuring_the_reentry_effects) or using Blender to shrinkwrap a sphere onto the model
- Name the model "atmofx_envelope" and tag it with "Icon_Hidden". If the name cannot be exactly that, then if the transform has the tag applied the mod will only check if the transform name contains "atmofx_envelope"
- Make the mesh have a completely transparent shader, to make it invisible