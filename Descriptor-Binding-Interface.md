### Overview
Descriptor binding is handled through the **DescriptorSet** interface.
Descriptor set represents a bunch of VkDescriptorSet (Vulkan), D3D12_GPU_DESCRIPTOR_HANDLE (D3D12) or MTLArgumentBuffer (Metal)
There are three ways to bind descriptors:
- Descriptor sets
- Push constants
  - In order to specify a shader resource as a push constant, the word "rootconstant" (case insensitive) should be somewhere in the shader resource name
  - Example:
    - ConstantBuffer<> uniformBlock - Won't be interpreted as root constant
    - ConstantBuffer<> rootConstantBlock - Will be interpreted as root constant
  - Push constants are useful for specifying per draw data such as a draw id and are very fast to access from the shader
  - To bind push constants, use the cmdBindPushConstants function
- Root descriptors / Dynamic uniform buffers
  - In order to specify a shader resource as a root descriptor / dynamic uniform buffer, the word "rootcbv" (case insensitive) should be somewhere in the shader resource name
  - Root descriptors enable us to bind different offsets of the same constant buffer / uniform buffer to the shader without having to call vkUpdateDescriptorSet / CopyDescriptorsSimple
  - They are also faster than regular uniform buffers since they get user data placement
  - To update root descriptor offsets, call updateDescriptorSet with the new offset and size. This will not call vkUpdateDescriptorSet but instead just store the offset and use it in the next call to cmdBindDescriptorSet

### Specifying Update Frequencies for descriptors in the shader
- One of the most important ways for the user to optimize performance for graphics is grouping the descriptors based on 
 the frequency at which they are updated. In Forge, there are 4 update frequencies
  - **UPDATE_FREQ_NONE** - Descriptor gets hardly updated in the lifetime of the application
  - **UPDATE_FREQ_PER_FRAME** - Descriptor gets updated roughly once per frame
  - **UPDATE_FREQ_PER_BATCH** - Descriptor gets updated per arbitrary batch (batch is application dependent. commonly this is per material)
  - **UPDATE_FREQ_PER_DRAW** - Descriptor gets updated per draw call. (information which changes per draw call, ... usually with modern APIs, it is better to avoid this update frequency by using the bindless model and using push constants instead)
- To specify the update frequency of a descriptor inside the shader code, use one of the values from above point (UPDATE_FREQ_NONE, UPDATE_FREQ_PER_FRAME, ...) as the register space in HLSL or the set layout modifier in GLSL or the argument buffer index in MSL.
- HLSL Example

```
ConstantBuffer<MaterialUniforms> gMaterialCBuffer : register(b0, UPDATE_FREQ_PER_BATCH);
Texture2D gEnvironmentMap : register(t0, UPDATE_FREQ_NONE);
ByteAddressBuffer gLightingTiles : register(t0, UPDATE_FREQ_PER_FRAME);
```
  - GLSL Example
```
layout(UPDATE_FREQ_PER_BATCH, binding = 0) uniform gMaterialCBuffer
{
    uniform MaterialUniforms gMaterialCBufferData;
};
layout(UPDATE_FREQ_NONE, binding = 0) uniform texture2D gEnvironmentMap;
layout(UPDATE_FREQ_PER_FRAME, binding = 0) buffer gLightingTiles
{
    uint gLightingTilesData[];
};
```

- MSL Example
```
struct ArgDataPerBatch
{
    constant MaterialUniforms& mMaterialCBuffer [[id(0)]];
    // Add more per batch data here
};

struct ArgDataStatic
{
    texture2d<float> mEnvironmentMap; // Id is optional
    // Add more static data here
};

struct ArgDataPerFrame
{
    device uint* mLightingTiles;
};

fragment stageMain(
    constant ArgDataStatic& gArgBufferStatic [[buffer(UPDATE_FREQ_NONE)]];
    constant ArgDataPerFrame& gArgBufferPerFrame [[buffer(UPDATE_FREQ_PER_FRAME)]],
    constant ArgDataPerBatch& gArgBufferPerBatch [[buffer(UPDATE_FREQ_PER_BATCH)]],
    // Root constants bound directly without the need of an argument buffer
    constant uint& gDrawIdRootConstant [[buffer(UPDATE_FREQ_USER)]]
)
```

### Interface

**void addDescriptorSet(Renderer\* pRenderer, const DescriptorSetDesc\* pDesc, DescriptorSet\*\* ppDescriptorSet)**
- Allocates a descriptor set with the given description
- Sets all the descriptor handles to their default values (default texture, default buffer, ...)

**void removeDescriptorSet(Renderer\* pRenderer, DescriptorSet\* pDescriptorSet)**
- Frees the descriptor set

**void updateDescriptorSet(Renderer\* pRenderer, uint32_t index, DescriptorSet\* pDescriptorSet, uint32_t paramCount, DescriptorData\* pParams)**
- Updates the descriptor set at index with the provided array of descriptor data
- Safe to call from any thread as long as the the threads are accessing different index

**void cmdBindDescriptorSet(Cmd\* pCmd, uint32_t index, DescriptorSet\* pDescriptorSet)**
- Binds the descriptor set at index to the command buffer
- Safe to call from any thread

**void cmdBindPushConstants(Cmd\* pCmd, RootSignature\* pRootSignature, const char\* pName, void\* pData)**
- Binds a push constant / root constant with the input name to the command buffer using the input root signature
- Safe to call from any thread

**void cmdBindPushConstantsByIndex(Cmd\* pCmd, RootSignature\* pRootSignature, uint32_t paramIndex, void\* pData)**
- Optimized version of cmdBindPushConstants which avoids the string lookup by directly providing the index of the descriptor in the root signature
- Safe to call from any thread

**Structs**

**DescriptorSetDesc**
- RootSignature*             pRootSignature
  - Root signature to use to create the descriptor set
- DescriptorUpdateFrequency  mUpdateFrequency;
  - Update frequency of the descriptor set (set index in Vulkan GLSL, space in HLSL, argument buffer index in MSL)
- uint32_t                   mMaxSets
  - Number of descriptor sets to allocate
- uint32_t                   mNodeIndex
  - The GPU node index to use to allocate the descriptor sets (only applicable in multi GPU scenarios. leave it as 0 for default GPU)

**DescriptorData**
- const char* pName
  - Name of the descriptor. Can be left NULL if mIndex is valid
- uint64_t* pOffsets
  - Applies to buffers. Specifies the offset at which to bind the buffer
- uint64_t* pSizes
  - Applies to buffers. Spefifies the range of the buffer to bind
- uint32_t mUavMipSlice
  - Applies to RW Textures. Specifies which mip slice of the RW Texture to bind
- bool mBindStencilResource
  - Applies to Textures with stencil. Specifies whether to bind the stencil descriptor
- Texture** ppTextures
  - Array of texture descriptors (srv and uav textures)
- Sampler** ppSamplers
  - Array of sampler descriptors
- Buffer** ppBuffers
  - Array of buffer descriptors (srv, uav and cbv buffers)
- AccelerationStructure** ppAccelerationStructures
  - Array of acceleration structure descriptors (raytracing)
- uint32_t mCount
  - Size of the array of textures / samplers / buffers / acceleration structures
- uint32_t mIndex
  - Index of the descriptor in the root signature descriptor array. Can be used if the string lookup for pName becomes a bottleneck