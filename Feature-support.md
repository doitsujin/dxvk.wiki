## Feature support
DXVK supports D3D11 up to Feature Level **12_1**.

### Optional feature support
DXVK supports the following optional features, provided that the Vulkan driver and GPU support the corresponding features:
- **Tiled Resources**: Up to **Tier 3**.
  - Multisampled tiled resources are **not** supported on all Vulkan drivers.
  - Sharing tiled resources or tile pools between multiple D3D devices is not supported.
  - Shader feedback on raw or structured buffer loads may be inaccurate if a single load straddles 64k pages.
- **Conservative Rasterization**: Up to **Tier 3**.
  - The corresponding Vulkan functionality is provided by `VK_EXT_conservative_rasterization`.
  - Some Vulkan drivers do not support `SV_InnerCoverage` and will be limited to Tier 2.
- **Rasterizer Ordered Views**.
  - The corresponding Vulkan functionality is provided by `VK_EXT_fragment_shader_interlock`.
  - Some Vulkan drivers do not implement this functionality even if the hardware can support it.
- Exporting Viewport Index and Render Target Array Index from vertex shaders or domain shaders.
  - This is expressed by the **VPAndRTArrayIndexFromAnyShaderFeedingRasterizer** feature in D3D11.
  - The corresponding Vulkan features are `shaderOutputViewportIndex` and `shaderOutputLayer`.
- Exporting the Stencil Reference from pixel shaders.
  - This is expressed by the **PSSpecifiedStencilRefSupported** feature in D3D11.
  - The corresponding Vulkan functionality is provided by `VK_EXT_shader_stencil_export`.
  - Not all hardware can support this.
- Double-precision shader instructions
  - This is expressed by the **DoublePrecisionFloatShaderOps** and **ExtendedDoublesShaderInstructions** features in D3D11.

### Features with limited support
- **Target-independent rasterization**:
  - `ForceSampleCount` is fully supported when performing UAV rendering, i.e. rendering **without** any render targets.
  - `ForceSampleCount == 1` with multisampled render targets requires a driver with support for `VK_EXT_sample_locations`. Otherwise, it will be ignored and behave like normal multisampled rendering.
  - `ForceSampleCount > 1` with single-sampled render targets is only honored if the Vulkan driver supports `VK_NV_framebuffer_mixed_samples`. Otherwise, it will be ignored.
  - Some Vulkan drivers do not support rasterization with 16 samples, despite this being a D3D11.1 requirement. DXVK will fall back to the highest supported sample count, which may be problematic when relying on `SV_Coverage`.

### Unsupported features:
The following core API features are unsupported:
- **Predication**. Calls to SetPredication are ignored.
  - Support for predicated draws and dispatches may be implemented in the future, other operations will remain unsupported.
  - Prefer using indirect draws or dispatches instead.
- **Video APIs**. These are generally not supported.
  - There is rudimentary support for `ID3D11VideoContext::VideoProcessorBlt`, and related functionality required for setup.

The code that determines D3D11 feature support can be found [here](https://github.com/doitsujin/dxvk/blob/master/src/d3d11/d3d11_features.cpp).

### Shared resources
Shared Resources are partially supported, with the following restrictions:
- Proton patches are required.
- Not all formats that are guaranteed to be shareable by D3D11 are supported by all drivers.
- This does not and will never work **at all** on Windows.

If at all possible, please avoid sharing resources between different APIs, or different devices of the same API.