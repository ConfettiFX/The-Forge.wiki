# Descriptor Management
In The Forge, we let the user mark a descriptor in shader code as static or dynamic
* (DESCRIPTOR_UPDATE_FREQ_NONE) space0 / set=0 - Descriptors static
* (DESCRIPTOR_UPDATE_FREQ_LOW) space1 / set=1 - Descriptors updated every frame (camera matrix, frame resources(dt), ...)
* (DESCRIPTOR_UPDATE_FREQ_MEDIUM) space2 / set=2 - Descriptors updated every batch (material id, ...)
* (DESCRIPTOR_UPDATE_FREQ_HIGH) space3 / set=3 - Descriptors updated every draw  (draw id, model matrix, ...) (Avoid this scenario if possible. Put the per draw resources in an array and index them using root constants)


All bindless resources are static descriptors. So irrespective of their space, bindless resources are placed in the static descriptor set. Static descriptors are marked with space0 or set = 0.
These are transferred into the slowest update frequency descriptor table in the root signature

-> in other words, this update frequency level is considered static and the descriptor entries will not change until there is a window resize event e.g. the underlying texture SRV changes because we re-create the resource or the CBV on windows size changes

These sets are a recommendation. I.e. you can put all your parameters into set 0, and it will change every frame. It will work, but require a little more cpu overhead.

You don't need to specify the descriptor set in cmdBindDescriptors manually.

