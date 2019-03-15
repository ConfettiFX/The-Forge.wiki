Overview


We have designed a descriptor management system with the following objectives in mind:
* Descriptor memory size must adapt to the loaded scene
* No descriptor memory allocations at runtime
* All allocations must happen at load time (or streaming time)
* Scalable to multiple threads


Overall, the apps themselves are now in direct control of update policies. But this also allows the application to have better control over memory footprint overhead, which is something especially important on mobile platforms.


The proposed approach is based on allocating all memory descriptor space at load time. We use shader reflection to determine the right memory size for static descriptors. However, for dynamic descriptors, the required size also depends on how often these descriptors are updated at runtime per frame. Using the new DescriptorBinder API, we can feed the system with this information (basically how many times dynamic descriptors will change per frame).


We built this on top of the descriptor update frequency concept. There are 4 descriptor update frequencies depending on the descriptor binding set / space used:
1. None: descriptors are static (they should never change)
2. Frame: descriptors can change at most once per frame
3. Batch: some descriptors may change sometimes per frame (in batches)
4. Draw: descriptors are completely dynamic (they always change)


Descriptor update frequencies

For Frame frequency (1), we only allocate room for 1 descriptor set update, since it should change only once per frame by definition.

For None frequency (0), we allocate room for 1 descriptor set to allocate the initial descriptor update. Theoretically, this should never change. However, it is common that some ‘static’ descriptors may be changed by the runtime. For example, attaching a render target to this frequency that is resized when screen resolution changes. So, in practice, the system allows to change it once per frame to support this behaviour.

In order to avoid updating None (0) and Frame (1) descriptors sets, a hash is calculated for the descriptors and compared with the updated hash. Since we only have 1 descriptor set here by definition, we don’t need to use a dictionary lookup the updated hashes, saving some CPU power for this.

For Batch (2) and Draw (3) frequencies we allocate enough room for all the dynamic updates that will happen during a frame.
For the Draw (3) frequency set, we consider that they always change, so nothing special is done for them, just always update the descriptors in a preallocated slot.
Batch (2) descriptors are considered semi-dynamic (they may change several times per frame but not always). In this case, the system checks the descriptor set hash of the input parameters and only update those descriptors that are different. We do a dictionary lookup for this.

How Batch (2) and Draw (3) frequencies compare performance wise? 

* Batch (2) descriptors would increase CPU operations (dictionary lookups) but also reduce the amount of descriptor updates. This makes sense for descriptors that do not always change per draw call minimizing descriptor updates.
* Draw (3) descriptors doesn’t perform any dictionary lookups, but will update all descriptors. This makes sense for descriptors that always change, since we avoid a dictionary lookup.

Trying to update more than the allocated room space will produce a runtime error. Notice that all this room space is triple-buffered to allow for multiple frames in-flight.

Descriptor Binder API

The user only needs to specify the max amount of updates for Batch (2) and Draw (3) frequencies, since None (0) and Frame (1) only allow 1 update per frame by definition.


In order to specify this, we use a DescriptorBinder. A DescriptorBinder object stores both the allocated descriptor sets as well as the descriptor pool used to create the descriptors. The required space per frame (multiple frames in-flight) and per set, are calculated automatically from the user-specified data. The inputs to create a DescriptorBinder are:
* RootSignature: this is used to determine the descriptor set sizes.
* MaxBatchUpdates and MaxDrawUpdates: these specify the maximum amount of updates for the Batch (2) and Draw (3) frequencies. These can be 0 if all descriptors are completely static or never change per frame.
* GpuNodeIndex: this is used to indicate the GPU that will hold the descriptor heaps in case of running on Multi GPU mode.

Functions:
* addDescriptorBinder: create a new descriptor binder using the previous parameters.
* removeDescriptorBinder: remove a descriptor binder and release all associated memory.
* cmdBindDescriptors: bind a set of parameters using a DescriptorBinder object.

Multi-threading

DescriptorBinder operations should not be considered thread safe. In the case of multiple-threads updating descriptors, one DescriptorBinder per thread must be created, just like the way CommandBuffers are used (one per thread).