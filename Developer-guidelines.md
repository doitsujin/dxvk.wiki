This page describes the behaviour of DXVK in various D3D11 workloads, and may be useful for developers targeting the Steam Deck. In general, most IHV recommendations and good practices apply to our implementation as well, but performance characteristics may differ in practice.

Note that this page is written for DXVK 2.6 and later. Older versions may behave differently.

## Shaders
**Do:**
- Compile all shaders (as in, calling `ID3D11Device::Create*Shader`) that will be used during gameplay during loading screens or in the game menu. DXVK will start creating Vulkan pipeline libraries or complete Vulkan pipelines in the background.
- Prefer `StructuredBuffer<...>` and `RWStructuredBuffer<...>` over typed buffer views when format conversion is not strictly required. Structured buffers are more efficient in our implementation, and may allow Vulkan drivers to use more efficient memory access instructions.
- Calling `ID3D11Device::Create*Shader` from one single thread is usually sufficient. DXVK will perform the time-consuming parts of shader compilation on dedicated worker threads.
- Prefer compute shaders over full-screen triangles for post-processing whenever possible. This allows commands that have no data dependencies to overlap execution on the GPU.

**Avoid:**
- Do not compile shaders "on demand", i.e. just before they are first used in a draw. Doing so **will** cause stutter that is more severe than on native D3D11 drivers.
- Do not use stream output. DXVK supports this feature, but it is significantly less efficient than compute shaders on our implementation and will lead to under-utilization of the GPU.
- Do not use class linkage. DXVK does not support this feature.
- In shader code, avoid unrolling large loops or loops with high iteration counts. Excessive unrolling increases compile times and makes it harder for Vulkan drivers to optimize.

## Constant buffers
**Do:**
- Use `*SetConstantBuffers1` to bind sub-ranges of a larger constant buffer. This is by far the fastest path on our implementation. Ideally, only map the buffer with `MAP_WRITE_DISCARD` a few times per frame and write as much data as possible at once, but if that is not viable, using `MAP_WRITE_NO_OVERWRITE` between draws is still good.
- When updating constant buffers, `MAP_WRITE_DISCARD` and `UpdateSubresource` have similar performance characteristics if the entire buffer is written in both cases.

**Avoid:**
- Do not update parts of a buffer via `UpdateSubresource` between draws if that buffer has been used in previous draws. This *will* cause unwanted GPU synchronization.

## Resources
**Do:**
- Prefer strongly typed image formats for render targets and other high-bandwidth images. Using `_TYPELESS` formats may negatively affect GPU performance, especially if `D3D11_BIND_UNORDERED_ACCESS` is set.
- Prefer initializing read-only textures during creation via `D3D11_SUBRESOURCE_DATA` rather than using `UpdateSubresource` after creation. This may avoid a redundant clear and allows us to execute the upload on a dedicated transfer or compute queue.
- Create render targets and any other high-bandwidth resources early. This makes it more likely for those resources to end up in video memory even when video memory is exhausted.
- Suballocate from large index and vertex buffers and use the `StartIndexLocation` and `BaseVertexLocation` draw parameters to avoid overhead from frequent re-binding.
- For mapped resources created with `D3D11_USAGE_DYNAMIC`, always write full cache lines for optimal CPU performance. DXVK will generally allocate these resources in host-visible video memory, especially on systems with Resizeable BAR enabled.

**Avoid:**
- Do not use large textures with `D3D11_USAGE_DYNAMIC` and non-zero bind flags. Both GPU and CPU access to these resources will be inefficient.
  - Prefer `D3D11_USAGE_DEFAULT` textures and use `UpdateSubresource` for updates.
  - Textures with no bind flags as well as `D3D11_USAGE_STAGING` resources are unaffected by this.
- Avoid mapping textures with `D3D11_USAGE_DEFAULT`.
  - We either use staging buffers or linear images to implement this, both of which have drawbacks.
  - Prefer `UpdateSubresource` for texure updates.
  - Prefer a separate `D3D11_USAGE_STAGING` resource for CPU read-back.
- Do not create textures with `DXGI_FORMAT_R32G32B32_*`. Vulkan driver support for these formats is limited.
  **Note:** This does *not* apply to using these formats for vertex buffers or buffer views.
- Avoid `MAP_WRITE` on staging resources that are still in use by the GPU. DXVK will try to avoid stalls, but this comes at the cost of both CPU performance and memory usage.
- **NEVER** perform a CPU read from a resource that was created without the `D3D11_CPU_ACCESS_READ` flag. In the worst case, these resources are allocated in VRAM and have to be read back over PCI-E, which can very quickly become a major bottleneck. This also applies to inefficient write patterns such as multiple partially written cache lines.

## Commands
**Do:**
- Use the `StartIndexLocation` and `BaseVertexLocation` parameters for draw calls instead of re-binding the same vertex or index buffers with different offsets.
- Clear or discard (using `DiscardView`) render targets when binding them for rendering for the first time within a frame, if the previous contents are no longer needed. This saves CPU work and may enable some driver optimizations compared to clearing at a different time within the frame. Prefer the following pattern:
  ```c++
  context->OMSetRenderTargets(n, rtvs, dsv);
  context->ClearDepthStencilView(dsv, ...);
  context->ClearRenderTargetView(rtvs[0], ...);
  context->ClearRenderTargetView(rtvs[1], ...);
  ...
  context->Draw(...);
  ```
- Resolve multisampled render targets immediately after the render pass, not later.
  - This opens the door for more efficient multisampling on tiling GPUs.
  - Also consider calling `DiscardView` on any render target or depth buffer whose contents are no longer needed immediately after rendering. If done correctly, tiling GPUs can skip writing out image contents to memory.
  - Custom resolves are unaffected by this, only `ResolveSubresource` can be optimized. Desktop GPUs are unaffected.
- Use `GenerateMips` rather than a custom render pass to generate mip maps if linear filtering is sufficient for your application.
- When using indirect draws with no state changes in between, keep the stride between multiple draw arguments consistent.
  This way, we can merge consecutive indirect draws into a single `vkCmdDrawIndexedIndirect` or `vkCmdDrawIndirect` call.

**Avoid:**
- Avoid binding a new set of vertex buffers on every draw call. Doing so can become the primary CPU bottleneck.

## Render State
**Do:**
- Batch draw calls that use the same set of shaders and render state. Switching Vulkan pipelines is expensive and may affect both CPU and GPU performance. The following methods can trigger a pipeline swap:
  - `Set*Shader`.
  - `IASetInputLayout`.
  - `IASetPrimitiveTopology`.
  - `OMSetBlendState` if the blend state object or the sample mask change. Changing the blend factor is cheaper.
  - `OMSetDepthStencilState` if the depth-stencil state object changes. Changing the stencil reference is cheaper.
  - `RSSetState` if depth bias enablement changes.

**Avoid:**
- For rasterizer states, **avoid** setting `FillMode` to `D3D11_FILL_WIREFRAME`. Doing so forces us to compile Vulkan pipelines at draw time, which may cause stutter.

## Deferred contexts
**Do:**
- Use Deferred Contexts for multithreaded rendering if your application is otherwise bound by its own rendering thread.
- Keep the number of `ID3D11CommandList` objects used in a frame reasonably small (~a few dozen), and record at least 50-100 draws into each command list.
  - `ExecuteCommandLists` itself is very cheap since our implementation forwards pre-processed commands to a background worker.
- Release `ID3D11CommandList` objects immediately after `ExecuteCommandList` in order to release any resources used as soon as possible.
- Set the `RestoreContextState` parameter to `FALSE` in both `ExecuteCommandList` and `FinishCommandList`.
  Fully restoring context state is expensive on the CPU and may pessimize resource lifetime tracking.

## Swap chains
**Do:**
- Use [waitable swap chains](https://learn.microsoft.com/en-us/windows/uwp/gaming/reduce-latency-with-dxgi-1-3-swap-chains) in order to control frame pacing. As of DXVK 2.3, this is expected to yield the best results on platforms that properly implement `VK_KHR_present_wait`.

## Vendor extensions (NVAPI, AMDAGS, etc)
While partially supported in Proton, it is recommended to avoid relying on vendor extensions for the following reasons:
- Only NVAPI works reliably in Proton. AMDAGS is partially supported, but the application **must not** statically link against the AGS library.
- Some features, such as shader intrinsics, are unsupported.
- Vendor extensions do not work **at all** when using DXVK on Windows, or on non-AMD/Nvidia GPUs, e.g. on ARM systems.

### UAV overlap
DXVK tracks resource access at a subresource granularity for images, and at a byte range granularity for buffers. If two dispatches have the same set of UAVs bound, or otherwise use UAVs that access overlapping memory regions, D3D11 requires us to assume a data dependency and insert a barrier.

In some cases, this can be avoided:
- For buffers, if the exact buffer region written by any given draw or dispatch is known up front, bind *only* that region as a UAV rather than using an offset into a larger view. Otherwise, DXVK cannot prove that writes will not overlap.
- If all overlapping accesses are done via *the same* atomic operation, and the shader does not use the result of said operation, then the effect of executing commands out-of-order cannot be observed, and DXVK will not insert a barrier.
  In HLSL terms, this works with `InterlockedAdd`, `And`, Max`, `Min`, `Or`, and `Xor`.

In case your algorithms requires UAV overlap to be efficient, consider using DXVK's own extension interface, [ID3D11VkExtContext](https://github.com/doitsujin/dxvk/blob/c69dbc4490b178000bad86f07999046a448a6c66/src/d3d11/d3d11_interfaces.h#L120-L163).
- This can be queried from any `ID3D11DeviceContext`.
- `BeginUAVOverlap` translates to `SetBarrierControl(D3D11_VK_BARRIER_CONTROL_IGNORE_WRITE_AFTER_WRITE)`
- `EndUAVOverlap` translates to `SetBarrierControl(0)`

Inside a UAV overlap region, DXVK will **not** insert a barrier between draws or dispatches if:
- None of the UAVs written by the current draw or dispatch were used as an SRV (or read-only UAV) since the last barrier.
- None of the SRVs (or read-only UAVs) used in the current draw or dispatch were written by any prior draw or dispatch.

Calls to `ClearUnorderedAccessView` and any other copy or clear command are always synchronized with overlapping draws and dispatches, regardless of UAV overlap.