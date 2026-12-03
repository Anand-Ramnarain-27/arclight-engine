# Changelog

All notable changes to Arclight are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/). While the version is 0.x, each minor version is one roadmap phase.

## [Unreleased]

## [0.6.0] - 2026-12-03

Phase 5: compute, threading and profiling.

### Added

#### Profiling
- [Tracy](https://github.com/wolfpld/tracy) 0.14.1, built into the engine on demand and listening on localhost only (`ARCLIGHT_TRACY`, on by default): nothing is collected until a Tracy profiler of the same version connects.
- `Core/Profiler.h`: `ARC_PROFILE_SCOPE`, `ARC_PROFILE_FUNCTION` and `ARC_PROFILE_SCOPE_NAMED` zones, frame marks, plots and thread names, without Tracy's headers in the engine's public headers. Every log message also goes to Tracy's message list, with its severity.
- The main thread's zones are also kept per frame for the editor, so the frame can be broken down without Tracy (`profiler::lastCpuFrame()`).
- Zones around the main loop (events, each module's update, pre-render, render and post-render, waiting for the GPU and the swapchain, submit and present, the frame limiter) and the costly engine work: culling, render list sorting, draw recording, glTF import, LOD and tangent generation, texture encoding, asset cooking and loading, scene reading and writing, environment baking and raycasts.
- GPU timestamps for every render pass of a frame, named by its debug name (`RHI/GpuTiming`, `Device::gpuTimings()`): a timestamp query heap resolved into a readback buffer on Direct3D 12; a counter sample buffer sampled at the start and end of each pass's vertex and fragment stages on Metal, whose tick is measured against the CPU clock. Results arrive two frames later, when the frame's slot comes round again. In Tracy they are zones of a GPU context, resynchronised with the CPU clock whenever a profiler connects.
- Editor: a *Profiler* panel with CPU and GPU frame-time graphs, the main thread's zones as a tree (average, maximum and calls per frame, share of the frame), each render pass's GPU time, a timeline of the newest GPU frame, a GPU timing switch and Tracy's connection state. *System Info* shows whether the GPU supports timestamps.
- Unit tests for the zone recorder, GPU timestamp conversion and the pass timing bookkeeping.

#### Compute
- Compute shaders in the RHI on both backends: `ShaderStage::Compute` (`<Name>.cs.dxil` / `.metallib`, `arclight_compile_shader(... COMPUTE <entry>)`), `ComputePipelineDesc` with the thread group size (Metal takes it with each dispatch), `Device::createComputePipeline()`, `groupCount()`.
- Compute passes: `CommandList::beginComputePass()` / `endComputePass()`, `setComputePipeline()`, `dispatch()`, and `storageBarrier()` between dependent dispatches (a D3D12 unordered-access barrier; Metal's serial compute encoders need none). Textures, structured buffers, samplers and constants bind in compute passes as in render passes. Compute passes are timed on the GPU like render passes.
- Storage resources: `BufferUsage::Storage` (`RWStructuredBuffer`) and `TextureUsage::Storage` (`RWTexture2D`, one mip level at a time), the `UnorderedAccess` state, and storage slots u0 to u7: a UAV table in the shared D3D12 root signature, and buffer and texture slots 16 and up on Metal (`-fvk-u-shift 16` in the shader build).
- `AdapterInfo::waveLaneCountMin/Max`: the wave (SIMD group) width, shown in *System Info*.
- Auto exposure (`Renderer/AutoExposure`): a 256-bin luminance histogram counted per thread group in group-shared memory (`LuminanceHistogram.hlsl`), reduced with wave intrinsics and a group-shared tree to the average log luminance, and adapted over time on the GPU (`ExposureAverage.hlsl`); the tone-mapping pass reads the result from the buffer. Editor: *Lighting > Auto exposure* with compensation, limits, adaptation speeds, key value and the histogram, read back from the GPU.
- Debug builds run a compute self-test on the GPU at start-up (`ComputeSelfTest.hlsl`): storage buffer and texture writes, constants, group-shared memory and wave intrinsics.
- Unit tests for compute pipelines, compute passes and storage bindings on the Null backend.

#### Job system
- `Core/JobSystem`: worker threads (one per hardware thread but the main one by default, `ApplicationDesc::workerThreads`) running jobs from one queue under a mutex, with condition variables to sleep and wake. `JobCounter` groups jobs; `wait()` runs queued jobs on the waiting thread until its group is done, so jobs can wait on jobs they start. `parallelFor(count, batchSize, body)` hands out batches through an atomic index to a few helper jobs and the calling thread. Workers are named in Tracy and each job is a zone.
- The Application owns the job system and makes it the active one (`activeJobSystem()`); the free `parallelFor()` runs inline when there is none.
- On the job system: BC texture encoding (rows of blocks, replacing its own threads), a model's images (each with its mips and encoding, nested in the per-image jobs), level-of-detail simplification (one primitive per job, joined in primitive order so cooked files do not depend on the thread count), the per-mesh frustum tests, level-of-detail choices and render items of culling (batches of 64 objects, each into its own `RenderList`, joined with `RenderList::append()` in batch order) and the opaque sort keys of large render lists.
- Editor: *System Info* and the *Profiler* panel show the worker count and the jobs run in the last frame.
- The unit tests run with a three-worker job system, so the parallel paths are tested; new tests for the job system (every index once, batch limits, nested waits with more waiting jobs than workers, jobs queued at shutdown) and for appended render lists.

#### Asynchronous asset loading
- Background jobs (`JobSystem::runBackground()`): only workers run them, never a thread waiting in `wait()`, so a frame is not held up by a long job it picked up while waiting on its own; at most every worker but one runs them at once, and foreground jobs go first.
- `ResourceManager::requestModel()` returns a shared `ModelRequest`: a background job reads or cooks the model into CPU data, and `ResourceManager::update()` (run by the `AssetModule` each frame) uploads finished loads in request order within a time budget (`AssetModule::uploadBudgetMilliseconds`, 4 ms). Requests for the same asset share one load; a synchronous `loadModel()` of an asset loading in the background finishes that load instead of starting another; a load nobody waits for any more is not uploaded.
- `AssetDatabase::loadModel()` / `loadTexture()` overloads that cook a copy of an asset's record on any thread, and `finishLoad()` to take its import state back on the main thread, so the database's records stay main-thread only.
- Scenes, play-mode snapshots and prefabs load their models in the background (`ComponentLoadContext::loadModelsInBackground`): objects appear at once and each `MeshComponent` holds its request, drawing nothing until the model arrives, and is saved the same meanwhile. `updateModelLoads()` hands finished models to the components, run by the `SceneModule` only in frames where a load finished.
- Editor: models imported from the File menu, the Files panel or by dropping a file are placed and selected once loaded; the sample model no longer blocks start-up while it is cooked. The menu bar shows how many models are loading, with their paths in its tooltip. Reimporting and changing import settings first finish the loads in flight, so the main thread never cooks an asset a worker is cooking.
- `JobSystem` takes a function that runs on each worker as it exits; the Application frees SDL's per-thread error buffer with it, which file system queries on workers allocate.
- Unit tests for background jobs (never on the waiting thread, the concurrency limit, foreground work while workers are busy, shutdown), shared and dropped background model loads, a synchronous load during a background one, destruction with loads in flight, and scenes whose meshes load in the background, inactive objects included.

#### Game/render thread split
- A render thread (`Renderer/RenderThread`) records and submits each frame while the main thread updates the next, so a frame costs the longer of the two rather than their sum. `ApplicationDesc::renderThread` (on by default) and `Renderer::setRenderThreadEnabled()` switch it at run time, between frames; off, the same steps run one after the other on the main thread.
- The frame runs in new module phases: `Module::extract()` on the main thread copies what the frame will draw, while the render thread may still be drawing the previous one; `Module::syncRender()` hands it over while the render thread is idle, the only point where main-thread state reaches it; `render()` and `postRender()` run on the render thread. `Renderer::waitForRenderThread()` lets main-thread code replace what frames draw with outside that point (scene and selection mask resizes, sky loads, the texture demo's textures and samplers, GPU captures, vsync).
- The scene module culls, chooses levels of detail, sorts and collects lights in `extract()`, into one of two frame buffers swapped in `syncRender()`, which also hold the models and toon ramp textures drawn, so deleting an object never frees what the render thread is drawing. `RenderList` keeps copies of the material styles it was given (`RenderItem::style` is an index, `RenderList::style()`), one per material of each mesh.
- ImGui ends its frame in `extract()` with a copy of the draw data in draw lists of the module's own, reused from frame to frame; texture uploads (`ImGuiRenderBackend::updateTexture()`) and texture IDs are resolved in `syncRender()`, so the render thread never touches ImGui's state. The Direct3D 12 ImGui backend keeps one frame more in flight, since the main thread runs a frame ahead.
- Settings the editor changes every frame keep a copy for the frame being recorded, made in `syncRender()`: the scene camera (`Renderer::frameCamera()`), tone mapping, auto exposure (and its measurements, the other way), the sky's visibility, intensity and rotation, the grid and the selection outline. GPU timings and render stats reach the editor the same way (`Renderer::gpuTimings()`).
- The RHI's threading rules (`rhi::Device`): creating and destroying resources, pipelines and shaders, `find()`, `resourceCounts()` and `submitImmediate()` are safe from any thread; frame functions belong to one thread at a time. The resource registry, the Direct3D 12 deferred-release queue and fence value, its persistent descriptor heaps and the geometry pool are locked; frame numbers and the GPU timing switch are atomic; geometry pool blocks are published once and never move, so drawing reads their buffers without a lock (at most 64 blocks, the sort key's limit). Direct3D 12 fence waits block in `SetEventOnCompletion` without a shared event. `Device::setBeforeImmediateSubmit()` lets the Renderer wait for its render thread before immediate work, which changes the state of resources frames use.
- Tracy: the render thread is named and marks its own "Render" frames. Editor: *Profiler* has a *Render thread* switch and shows the time spent recording and submitting the frame on its thread; the main thread's tree shows *Extract*, *Wait for render thread* and *Sync render*. *System Info* shows whether the render thread is on.
- Unit tests for the render thread (work runs on it, each side sees the other's writes across the hand-over, destruction waits) and for resources, buffers and geometry pool blocks created and destroyed on one thread while another records frames and reads them; checked with ThreadSanitizer, along with the headless editor under a stress run that switches the render thread, deletes and reimports models, changes styles, reloads the sky and resizes the scene every few frames.

## [0.5.0] - 2026-11-05

Phase 4: lighting and PBR.

### Added

#### HDR and tone mapping
- The scene renders into an `RGBA16_FLOAT` target in linear light, then a tone-mapping pass (`Renderer/ToneMapper`, `ToneMap.hlsl`) applies exposure, a tone curve (none, Reinhard, Stephen Hill's ACES fit or Khronos PBR Neutral, the default) and sRGB encoding into the `RGBA8` target the Scene panel shows.
- `Renderer::beginOverlayPass()`: editor visuals (the grid and the selection outline) are drawn after tone mapping, into the display target with the scene depth, so their colours are exact.
- `Math/Color.h`: `srgbToLinear()` and `linearToSrgb()`, now shared by image decoding, the procedural sky and the editor's colour pickers.

#### Lights
- `Scene/LightComponent`: directional, point and spot lights in `KHR_lights_punctual` units (lux, candela, metres), shining along the object's -Z, saved in scene files. `createLight()` and `collectLights()`.
- `Renderer/Lighting`: `GpuLight` (64 bytes, mirrored by `Lighting.hlsli`), `LightingSettings` and the per-frame `LightingConstants` (b3). Range windowing and spot cones as in `KHR_lights_punctual`.
- `Renderer/LightBuffer`: up to 256 lights a frame in a structured buffer per frame in flight, read by `Mesh.hlsl` at t8.
- `Mesh.hlsl` lights every surface: Lambert diffuse plus Phong or Blinn-Phong specular, with optional energy-conserving normalisation and Schlick Fresnel, using the glTF roughness factor (Blinn-Phong exponent 2/α² − 2 with α = roughness²) and a hemisphere ambient. New debug views: diffuse light, specular light and lighting only.
- When a scene has no lights, a default sun lights it (switchable), so older scenes are not left dark. New scenes and the start-up sample get a directional light.
- `Quat::fromForward()`: the rotation that turns -Z to a direction, without roll.
- Editor: *GameObject > Light* and the Hierarchy's *+ Create* menu add lights at the camera's focus point; the Inspector edits them (type, colour, intensity, range, cone angles); light icons in the Scene view select a light when clicked, and the selected light shows its direction, range or cone.
- Editor: the Scene panel's *Lighting* menu: reflectance model, energy conservation, Fresnel, a roughness override, ambient colours and intensity, exposure and the tone curve.
- Unit tests for light conversion, spot cones, light collection, light component files, `Quat::fromForward()`, sRGB conversion, HDR render targets and structured buffers.

#### Physically based shading
- Cook-Torrance specular, the new default lighting model: the GGX distribution, Smith's height-correlated masking-shadowing and Schlick's Fresnel, as glTF's metallic-roughness model defines; roughness clamped at 0.045 so point-light highlights don't alias.
- Metallic: F0 = mix(0.04, base colour, metallic) and diffuse = base colour × (1 − metallic), from the factor times the metallic-roughness texture (blue = metallic, green = roughness).
- The hemisphere ambient now also lights specular reflections, through Karis' analytic fit of the split-sum environment BRDF, so metals aren't black away from the lights.
- Material texture slots (`MeshRenderer::MaterialTextureSlot`): t0 base colour, t1 metallic-roughness, white when absent; the material's textures share the base colour texture's sampler.
- Importer: metallic-roughness textures, with each image marked sRGB or linear by the slot that uses it (`ModelData::imageColorSpaces`); mips are averaged in that space and linear images get a UNORM format. Cooked model format 2 and model importer version 2, so existing cooked models are rebuilt once.
- `Renderer/Brdf.h`: CPU copies of the shader's BRDF functions, and unit tests that integrate them: Lambert and normalised Phong conserve energy, GGX's distribution integrates to 1, Cook-Torrance never reflects more than it receives (and keeps 1 − ln 2 at roughness 1), and the analytic environment BRDF stays close to the integrated one.
- Editor: *Cook-Torrance (GGX)* in the Lighting menu, a metallic override, *Metallic* and *Roughness* debug views, and each material's metallic and roughness in the Inspector.

#### Normal maps, occlusion and emissive
- `MeshVertex::tangent` (xyz and a ±1 handedness, 48-byte vertices): read from glTF's TANGENT, re-orthogonalised against the normal, or generated with [MikkTSpace](https://github.com/mmikk/MikkTSpace) for normal-mapped primitives without tangents (`Renderer/TangentGenerator`). Corners are unwelded for MikkTSpace and welded again with meshoptimizer, so vertices split only where a UV seam or mirror needs two tangents.
- `Mesh.hlsl`: tangent-space normal maps with the glTF normal scale, Gram-Schmidt after interpolation, the bitangent's sign flipped for mirrored instances (`DrawConstants::handedness`) and the whole frame flipped on back faces; ambient occlusion (with its strength) on the ambient light only; emission (with `KHR_materials_emissive_strength`) added to the lit colour.
- Material slots t2 normal (flat stand-in), t3 occlusion and t4 emissive (white stand-ins); normal and occlusion images linear, emissive sRGB.
- Cooked model format 3 and model importer version 3: cooked models are rebuilt once.
- Editor: *Normal maps*, *Occlusion* and *Emissive* switches in the Lighting menu; *Occlusion*, *Emissive* and *Tangents* debug views; normal, occlusion and emissive textures listed in the Inspector.
- Unit tests for MikkTSpace tangents (direction, handedness, mirrored UVs, seam splitting), TANGENT import and the new material fields in files and cooked models.
- MikkTSpace's licence notice ships in `ThirdPartyLicenses/`.

#### Image-based lighting
- `Renderer/EnvironmentMaps`: bakes the sky on the GPU into a radiance cube (RGBA16F, full mips), a 32 px irradiance cube (cosine-weighted hemisphere sums), a 128 px prefiltered cube with five roughness levels (GGX importance sampling with Hammersley points and filtered importance sampling) and, once at start-up, a 128 × 128 split-sum BRDF table (`Ibl*.hlsl`).
- `Lighting.hlsli`: the environment lights the diffuse colour through the irradiance cube and Cook-Torrance reflections through the prefiltered cube and the BRDF table (f0 · A + B), darkened by ambient occlusion. Shared BRDF functions moved to `Brdf.hlsli`.
- Skies load from equirectangular Radiance `.hdr` files (`Renderer/HdrImage`: decoding, float mips, half-float conversion that clamps to 65504) as well as six-face folders; face images now get full mip chains. The sky is drawn from the baked radiance cube, and turns with its lighting (`Skybox::rotation`); its intensity scales both.
- `LightingSettings::ambientSource`: the environment (default) or the hemisphere. `EnvironmentLighting` carries the cubes to `MeshRenderer::setLighting()`, which binds them at t5 to t7 and s1, with black stand-ins when there are none.
- Editor: *HDR...* and *Faces...* in the View menu's sky section, a rotation slider and a wider intensity range; an ambient *Source* in the Lighting menu; *Use as Sky* on `.hdr` files in the Files panel.
- `Brdf.h`: CPU copies of `hammersley()`, `importanceSampleGgx()` and the BRDF table's integral, with tests that the importance-sampled table matches the BRDF integrated over the hemisphere. Tests for half floats, `.hdr` decoding, HDR mips, the environment flag and rendering into cube faces.

#### Toon shading and outlines
- `Renderer/MaterialStyle`: a second shading model next to the physical one, chosen per material for each object (`ShadingModel::Toon`, `ToonStyle`, `OutlineStyle`). `MeshComponent` keeps one style per material of its model, so objects sharing a model can look different, and saves the styles that differ from the default in scene and prefab files.
- `Toon.hlsli`: diffuse light in bands (one band is two-tone) with soft edges, or looked up in a ramp texture by cos(normal, light); a hard-edged highlight sized by the material's roughness and tinted for metals; a rim of light on the lit side of the silhouette; the scene's ambient light on the shadow side. Lights keep their physical units, so toon and physical materials share a scene, exposure and tone curve.
- Inverted-hull outlines (`ToonOutline.hlsl`, `MeshRenderer::drawOutlines()`): the mesh drawn again with its front faces culled, pushed out along its normals in clip space so the outline is the same number of pixels wide at any distance; drawn after the opaque queue.
- `RenderItem::style` and `RenderList::addMesh(..., styles)`; material constants grow to 80 bytes; the ramp is bound at t9; a clamped sampler stands in at s1 when there is no environment. `Lighting.hlsli` gains `AmbientIrradiance()`, shared by both models.
- Editor: a **Style** section under the Mesh component in the Inspector, per material: shading model, bands, softness, highlight, rim size and strength, ramp texture path, and outline on/off, width and colour; *All Physical* and *All Toon* buttons, and *Use for Everything Below* to copy one material's style to the whole subtree. `SceneModule::loadTexture()`.
- Whole hierarchies at once: **Shading** in the Hierarchy's context menu, in **GameObject**, and under *Shading (with children)* in the Inspector switches every material below the selected object (or in the whole scene) to Toon, Toon with Outlines or Physical, or turns outlines on or off, keeping each material's tuning (`changeStyles()`, `copyStyleToHierarchy()`).
- The toon highlight fades with roughness, as (1 − roughness)², so plaster and wood no longer get a broad white patch.
- Scene shaders write `SceneRadiance()`: finite, at most 60000 (half floats end at 65504), with NaN as 0, and the tone-mapping pass clamps what it reads. A value above the half-float range was stored as infinity, which the tone curves turned into NaN and the display showed as black: mirror-smooth surfaces reflecting the sun, or roughness-0 highlights.
- The glTF importer warns about a material whose roughness texture is multiplied by a roughness factor of 0, which makes it mirror-smooth everywhere (glTFast writes this from Unity's smoothness).
- Unit tests for the bands (`toonBandLight()`, a CPU copy of the shader's), styles on render items, styles in scene files, ramps kept across style changes, and hierarchy-wide changes.

#### Block-compressed textures
- Model and texture assets are cooked to block-compressed formats with [bc7enc_rdo](https://github.com/richgel999/bc7enc_rdo) (`Renderer/TextureEncoding`): base colour and emission BC7 sRGB, metallic-roughness BC7, normal maps BC5 and occlusion BC4, so the Lantern's textures take 21.3 MB of GPU memory instead of 85.3 MB. Images that are not a whole number of 4×4 blocks stay RGBA8, and an image shared by several kinds of slot keeps every channel.
- Import settings: *Texture compression* for models and *Compression* for textures, *Quality* (BC7) by default, *Small* (BC1, or BC3 with alpha; half a byte a pixel) or *None* (RGBA8), saved in `.meta` files.
- Blocks are encoded on every hardware thread; the encoder is built optimised even in Debug builds.
- `Mesh.hlsl` reads only x and y of a normal map and rebuilds z, as two-channel BC5 needs.
- Devices without block compression get the texture decoded to RGBA8 at load.
- Cooked format 4, model importer version 4 and texture importer version 2: cooked assets are rebuilt once. Images are stored in their GPU format with each level's bytes checked against its size.
- Editor: the Inspector shows each material texture's format and the model's texture memory.
- Unit tests for block sizes and copy layouts, format choice, round-trip quality of every format, partial blocks, BC uploads, compression settings in `.meta` files and slot sharing.
- bc7enc_rdo's licence ships in `ThirdPartyLicenses/`.

#### RHI
- `Format::BC1_UNORM` to `BC7_UNORM_SRGB` (BC1, BC3, BC4, BC5, BC7, with sRGB variants of BC1, BC3 and BC7), `formatName()`, `isBlockCompressed()`, `isSrgbFormat()`, `blockDimension()`, `bytesPerBlock()`, `rowBytes()`, `rowCount()`, `imageBytes()`. Copies count rows of blocks; D3D12 footprints round up to whole blocks. `AdapterInfo::blockCompression`.
- Render passes can target one mip level of one array layer (`ColorAttachment::mipLevel` and `arrayLayer`): an RTV per subresource on Direct3D 12, `level` and `slice` on Metal. Cube textures may be render targets.
- `Format::RGBA16_FLOAT`.
- Structured buffers: `BufferUsage::Structured` with `BufferDesc::stride`, bound with `CommandList::setBuffer()` to a t slot (an SRV in the texture table on Direct3D 12, `[[buffer(n)]]` on Metal).
- 16 texture slots (t0 to t15) instead of 8, and a fourth constant slot (b3).

### Changed
- Scene shaders (meshes, sky, texture demo) write linear colour; only the tone-mapping pass encodes sRGB. `Renderer::sceneTexture()` is now `displayTexture()`.
- CI runs on pushes to `phase-4` instead of `phase-3`.

## [0.4.0] - 2026-10-23

Phase 3: engine architecture.

### Added

#### Scene
- `Scene/Scene`, `GameObject`, `Transform` and `Component`: objects with a name, a 64-bit `Uuid`, an active flag, a transform and owned components, in an ordered hierarchy under a hidden root. World matrices are cached and invalidated down the hierarchy when a local value or the parent changes.
- `GameObject::setParent()` with an optional sibling index, keeping the world transform by default and refusing cycles. `Transform::setWorldMatrix()`.
- Objects are referred to across frames by `GameObjectHandle` (a generational handle; `Scene::find()` returns nullptr once the object is gone). `Scene::destroy()` is deferred to `flushDestroyed()`, so nothing is removed while the hierarchy is being walked.
- `Scene::duplicate()`: a deep copy with new UUIDs, cloning every component through `Component::clone()`.
- Components declare `ARC_COMPONENT(Class, "Name")` for their type and clone(); `GameObject::addComponent<T>()`, `getComponent<T>()` and `removeComponent()`. Types are compared by address, without RTTI.
- `MeshComponent`: one mesh of a shared `Model`. `hierarchyBounds()` for the world bounds of an object and its children.
- `Scene/SceneModule`: owns the scene, updates components, and draws every active mesh in one scene pass. Models are cached by path and shared while in use.
- `instantiateModel()`: a model's glTF node hierarchy becomes GameObjects under an object named after the model.
- `ModelData::nodes` and `Model::nodes()`: the importer now also keeps the node hierarchy with local translation, rotation and scale (node matrices are decomposed). `Model::meshBounds()` and `meshTriangleCount()`.
- `MeshRenderer::draw()` takes a list of `MeshDrawItem`s (model, mesh, world matrix) from any number of models.
- Math: `decompose()` (matrix to translation, rotation and scale, with mirrors as negative X scale) and `Quat::fromRotationMatrix()`.
- Editor: *Hierarchy* panel (selection, drag and drop to reparent or reorder, context menu, double-click to frame), *Inspector* panel (name, active flag, transform with Euler angles in degrees, component editors, Add Component), *GameObject* menu, *File > Import Model*, Delete and Ctrl+D (Cmd+D) shortcuts, and F to frame the selection in the Scene view. Imported models are selected and framed.
- Editor: the default layout is rebuilt once when `imgui.ini` predates a window, so new panels dock instead of floating.
- Unit tests for UUIDs, decomposition, the transform hierarchy, reparenting and sibling order, deferred destruction, duplication, component updates and model instantiation.
- Continuous integration (`.github/workflows/ci.yml`): pushes to the development branches and pull requests configure, build, test and package both platforms.
- The RenderDoc in-app API licence notice ships in `ThirdPartyLicenses/` of the Windows release zip.
- `docs/ROADMAP.md`: the milestones after this one, including stylized rendering alongside PBR.

#### Picking, gizmos and the selection outline
- `Math/Ray`: rays, `intersectRayAabb()` (slab method) and `intersectRayTriangle()` (Möller–Trumbore, both faces). `Camera::viewportRay()` turns a point of the image into a world-space ray.
- `Scene/Raycast`: `raycast(scene, ray)` returns the nearest triangle of any enabled mesh of an active object, testing mesh bounds, then primitive bounds, then triangles in object space.
- `Model::positions()` and `indices()`: a CPU copy of the geometry for queries such as picking.
- Editor: click in the Scene view to select what is under the pointer, or empty space to clear the selection; the Hierarchy expands to show it.
- Editor: move, rotate and scale gizmos ([ImGuizmo](https://github.com/CedricGuillemet/ImGuizmo), pinned to a commit) with W / E / R, world or local axes, and snapping (a toolbar toggle, inverted while Ctrl is held; steps in *View > Gizmo*).
- Editor: an outline around the selected object and its children (`SelectionOutline`, `SelectionMask.hlsl`, `Outline.hlsl`): silhouettes into a mask, then a full-screen pass marks pixels just outside it. Colour and thickness in *View > Selection outline*.
- ImGuizmo's licence notice ships in `ThirdPartyLicenses/`.
- Unit tests for ray-box and ray-triangle intersection, viewport rays and scene raycasts.

#### Render list and geometry pool
- `Core/RangeAllocator`: first-fit suballocation from a list of free ranges, merging freed neighbours.
- `Renderer/GeometryPool`, owned by the Renderer: every model's vertices and indices in shared blocks of a vertex buffer and a 16-bit and a 32-bit index buffer. A model that fits in no block gets a new one, at least its size. Freed ranges are reused only after the frames in flight that may read them have finished.
- Models store a primitive's indices as 16-bit when every index fits, and 32-bit otherwise.
- `Renderer/RenderList`: the frame's draws as a flat list built from the scene. Opaque and masked primitives are sorted by a 64-bit key (pipeline state, geometry block, model, material, then view depth front to back); blended primitives are sorted back to front.
- `MeshRenderer::draw()` draws a render list in *Opaque* and *Blended* debug groups, changes pipeline, buffers, textures and constants only when they differ from the previous draw, and returns `RenderStats`.
- Editor: draw, triangle and state-change counts and a *Sort draws* toggle in the Scene panel's *View* menu; geometry pool usage in System Info.
- Unit tests for the range allocator, the geometry pool's blocks and deferred reuse, 16-bit index selection and render list ordering.

#### Visibility, levels of detail and the skybox
- `Math/Frustum`: planes from the camera's position, axes, field of view and clip distances, and `classify()` for an `Aabb` or an oriented `Obb` (outside, intersecting or inside). With reversed-Z the far plane is at infinity and is left out.
- `Camera::frustum()`.
- Hierarchical frustum culling in `SceneModule`: each frame the active hierarchy becomes a flat depth-first list of nodes with the bounds of their subtree. A subtree outside the frustum is skipped whole, one inside it is drawn without further tests, and only meshes of intersecting nodes are tested, as oriented boxes.
- Discrete levels of detail: `generateLods()` (`Renderer/LodGenerator`, using [meshoptimizer](https://github.com/zeux/meshoptimizer)) adds up to three simplified index ranges per primitive when a model is imported, each with its geometric error. `LodPolicy` picks the coarsest level whose error, projected at the object's distance, stays under a pixel threshold.
- `Model::primitiveLods()`: every level of a primitive as a draw into the geometry pool.
- Cube textures in the RHI: `TextureType::Cube` with six array layers, and `subresourceIndex()` and `arrayLayerCount()` helpers. Cube views on Direct3D 12 and Metal.
- `Renderer/CubeMap`: the face and texel direction convention, and `worldToCube()` from Arclight's right-handed space to the left-handed cube space.
- `Renderer/Skybox` and `Skybox.hlsl`: a full-screen triangle at the far depth, drawn after opaque geometry and before blended geometry, from six face images (`px`, `nx`, `py`, `ny`, `pz`, `nz`) or a procedural sky whose sun matches the scene's light.
- Editor: *Visibility* (culling toggle, freeze culling to inspect it from another viewpoint, culling counts), *Level of detail* (error threshold, forced level, draws per level) and *Sky* (show, intensity, load a folder of faces or use the procedural sky) in the Scene panel's *View* menu.
- meshoptimizer's licence notice ships in `ThirdPartyLicenses/`.
- Unit tests for frustum classification, oriented box culling, cube face directions, cube texture upload and readback, level-of-detail generation and level selection.

#### File system and file dialogs
- `Platform/VirtualFileSystem`: named mounts addressed as `mount://folder/file`. Several sources can share a name as layers: the most recently mounted is searched first, listings merge every layer, and writes go to the first writable one. Paths are normalised, and a `..` that would leave the mount is rejected. Safe to use from any thread.
- `Platform/FileSource`: `DirectorySource` (a native folder; writes go to a temporary file renamed over the target) and `MemorySource` (for tests and built-in data).
- The Application mounts `engine://` (the executable's folder), `assets://` (`Assets/` next to the executable, overlaid by `Assets/` in the working directory) and `user://` (the per-user settings folder, named by the new `ApplicationDesc::organization` and `name`), and installs its file system as the active one.
- `readFile()`, `fileExists()` and `fileSize()` take virtual or native paths. Shaders load from `engine://Shaders/`, and images through `readFile()`.
- `VirtualFileSystem::nativePath()` and `virtualPath()` convert between the two, so a file chosen in a dialog inside a mounted folder is stored by its virtual path.
- `Platform/FileDialog`: the system's open-file, save-file and folder dialogs through SDL3. Results are queued from whichever thread the platform calls back on and delivered on the main thread at the start of the next frame.
- Editor: *File > Import Model* opens the system file dialog, with *Import Model by Path* as the fallback when no dialog is available; *File > Recent Models*, kept in `user://RecentModels.txt`; a *Browse* button for the sky folder.
- Editor: *Files* panel, a tree of every mount showing which layer each file comes from. Double-click or drag a model into the Scene view to import it; right-click to use a folder as the sky, copy a path, or show it in Explorer or Finder.
- Unit tests for path parsing and normalisation, layer order and merged listings, writes and removal, a native folder with UTF-8 names, routing through `readFile()`, and mounting while other threads read.

#### Asset pipeline
- `Assets/AssetDatabase`: every model (`.gltf`, `.glb`) and image (`.png`, `.jpg`, `.tga`, `.bmp`) under `assets://` has an id and import settings, kept in a `.meta` file (JSON) next to it. A missing `.meta` file is written, with a new id, to the first writable layer; an asset in a read-only folder, or outside every mount, gets an id derived from its path. A copied `.meta` file is detected and the copy given a new id; `.meta` files without a source are reported.
- Assets are cooked into Arclight's own binary formats in `library://` (`.arcmodel`, `.arctex`), named by id: a cooked model is ready to upload, with its levels of detail and every texture's mip chain already built. Loading the sample model from its cooked copy takes about a tenth of the time of importing it.
- A cooked file's header records the source's content hash, the settings, the importer version and the source's size and modification time. While the size and time match, the source is not read; when they differ the content hash decides, so a file only touched (by a git checkout, for example) is not imported again. Cooked files are validated as strictly as glTF files, and a damaged one is rebuilt.
- Import settings: models have a scale and level-of-detail count and reduction; textures have a colour space, mip maps on or off and a maximum size.
- `Assets/ResourceManager`: loads each asset once and shares it. Owners hold a `shared_ptr`, which is the reference count; the cache holds resources weakly, so the last owner to let go releases them. `Assets/AssetModule` owns both and scans the assets at start-up.
- `Core/BinaryStream` (bounds-checked reader and writer) and `Core/Hash` (FNV-1a).
- `VirtualFileSystem::readPrefix()` and `isWritable()`; `FileSource::readPrefix()`.
- `LodSettings::maxLevels`.
- Editor: selecting an asset in the *Files* panel shows its id, whether its cooked copy is current, and its import settings, with *Apply*, *Revert* and *Reimport*. *Import Changed* cooks everything out of date, *Loaded* lists the loaded resources with their owner counts, and *Refresh* rescans the assets. `.meta` files are not listed.
- `.meta` files for the sample model and the UV grid texture, so their ids are the same on every machine.
- Unit tests for hashing, binary streams, `.meta` files, cooked models and textures (including truncated and inconsistent files), the importers' settings, ids that last, re-imports after changes, path ids, copied `.meta` files, registration of files outside `assets://` and reference counting.

#### Scenes and prefabs
- `Scene/SceneSerializer`: scenes (`.scene`) and prefabs (`.prefab`) as JSON. Objects are listed parents first, with their UUID, name, active flag, local transform and components; floats are written with the fewest digits that read back exactly, so files diff cleanly. The whole file is checked before the scene changes, and a damaged object (a missing or repeated id, an unknown parent, an invalid rotation) is repaired and logged rather than failing the load. Files from a newer format version are refused.
- Components save and load themselves through `Component::save()` and `load()` and `ComponentData`, which keeps the JSON library out of the headers. `ComponentRegistry` creates components from their stored type name; a component of an unknown type becomes a `MissingComponent` that writes its fields back unchanged.
- `MeshComponent` is saved as its model's asset id and mesh index, loaded through the `ResourceManager`, and keeps the id when the model cannot be loaded (`modelAsset()`).
- Prefabs: `writePrefab()` saves an object and its subtree; `instantiatePrefab()` places a copy with new UUIDs, any number of times.
- `SceneModule::newScene()`, `openScene()`, `saveScene()`, `snapshot()`, `restore()`, `savePrefab()` and `instantiatePrefab()`. Models still in use are kept loaded while one scene replaces another.
- `Scene::create()` with a given UUID, and `Scene::clear()`.
- `writeFile()` for virtual and native paths, writing through a temporary file.
- `Application::setQuitRequestHandler()`: the window's close button can be answered later, for example after asking about unsaved changes.
- Editor: *File > New Scene*, *Open Scene*, *Save Scene* and *Save Scene As* (Ctrl/Cmd+N, O, S, Shift+S), with an offer to save unsaved changes before a new scene, another scene or quitting. The window title shows the scene and a `*` for unsaved changes, found by comparing a hash of the scene with the last saved one. The scene open when the editor closed is opened again at start-up.
- Editor: Play mode restores the scene on Stop to how it was before Play, with the same selection; saving is disabled while playing.
- Editor: *Save as Prefab* in the Hierarchy panel's context menu. The Files panel opens scenes and places prefabs on double-click, and prefabs can be dragged into the Scene view like models.
- Unit tests for component data, scene round trips (saving a loaded scene gives the same file), refused and repaired files, unknown components, mesh references with and without the resource manager, prefabs and `writeFile()`.

### Changed
- `Model::create()` takes the `GeometryPool` to upload into; models no longer own vertex and index buffers.
- Models and the texture demo's UV grid load through the `ResourceManager`; `SceneModule` and `TextureDemoModule` take the `AssetModule`, and `EditorModule` takes it too. `Model::create()` takes the id of the asset it comes from (`Model::asset()`), and uploads `ModelData::imageMips` as they are when present.
- The working directory's `Assets/` (`Game/Assets`) is mounted writable, for `.meta` files, and cooked assets go to `library://`: `Library/` in the working directory when it has `Assets/` (`Game/Library`, ignored by git), otherwise in the per-user folder.
- `Model::primitiveDraws()` is replaced by `primitiveLods()`, and `RenderList::addMesh()` takes an optional `LodPolicy`.
- `MeshRenderer::draw()` draws one queue (`Opaque` or `Blended`) per call, so the skybox can be drawn between them.
- `CommandList::copyBufferToTexture()` and `copyTextureToBuffer()` take an array layer, and `uploadTexture()` takes data for every mip level of every layer.
- `MeshDrawItem` and the per-model `MeshRenderer::draw()` overloads are replaced by `RenderList`.
- The *Model* panel and `ModelViewerModule` are replaced by the scene: models are imported into it at their real size and framed by the camera, instead of being scaled to fit. The shading debug view moved to the Scene panel's *View* menu.
- `EditorCamera::update()` no longer handles F; the Scene panel frames the selection with `EditorCamera::frame()`, or calls `focusOnOrigin()` when nothing is selected.
- README rewritten: highlights, platform status, architecture, build steps, editor controls and credits.

### Removed
- `findAssetPath()`: assets are opened through `assets://` instead.
- `Source/`, the original Windows-only starter code that was kept for reference and was not part of the build.
- `Game/WinPixEventRuntime.dll`, which nothing loaded: PIX captures use `WinPixGpuCapturer.dll` from the PIX installation.

## [0.3.0] - 2026-10-16

Phase 2: textures, resource lifetimes, constants, scene viewport, editor camera, glTF models.

### Added

#### Textures and samplers
- Textures: `rhi::Texture` with mip levels and Sampled / RenderTarget usage, `Device::createTexture()`, the `RGBA8_UNORM_SRGB` format, texture barriers, and `copyBufferToTexture` / `copyTextureToBuffer` with one copy layout for both backends (`kTextureCopyRowAlignment`, `kTextureCopyOffsetAlignment`).
- Samplers: `rhi::Sampler` and `Device::createSampler()` with min/mag/mip filters, repeat / mirrored repeat / clamp / border addressing, border colours, anisotropic filtering and LOD clamps.
- Resource binding: `CommandList::setTexture()` and `setSampler()` bind to slots t0–t7 and s0–s3 of both shader stages.
- D3D12: a shared root signature with an SRV table and a sampler table; descriptor heaps with persistent (free-list) and per-frame transient parts; descriptor tables built per draw by copying from CPU-only heaps; a null SRV and default sampler for unbound slots.
- `RHI/TextureUtils`: `computeTextureCopyLayout`, `uploadTexture`, `readbackTexture`, and a texture round-trip self-test that Debug builds run at start-up.
- `Renderer/Image`: PNG, JPEG, TGA and BMP decoding (stb_image), box-filtered downsampling that averages sRGB images in linear space, and full mip chain generation. `Renderer/TextureLoader` creates and uploads textures from images or files.
- `findAssetPath()` looks for `Assets/` in the working directory, then next to the executable; the release zip now includes `Assets/`.
- Texture demo (`Editor/Source/Scene/TextureDemoModule`): a perspective ground plane and an address-mode quad, with a *Texture Demo* panel for the texture (UV grid, checker, colour-per-mip-level) and sampler settings.
- `Engine/Shaders/Common.hlsli` with `LinearToSrgb()`, and `Textured.hlsl`.
- stb_image's licence notice ships in `ThirdPartyLicenses/` of the release zip.
- Unit tests for mip sizes, the copy layout, texture round trips, samplers, downsampling and PNG decoding.

#### Resource lifetimes
- `Core/Handle.h`: generational handles (`Handle<Tag>`), `HandleAllocator` and `HandlePool`. A freed slot bumps its generation, so stale handles are detected instead of reaching whatever reuses the slot.
- Buffers, textures and samplers get handles (`BufferHandle`, `TextureHandle`, `SamplerHandle`); `Device::find()` returns the resource, or nullptr once it has been destroyed. Systems that do not own a resource keep its handle instead of a pointer.
- Deferred release: a buffer, texture or pipeline may be destroyed while frames in flight still use it. On D3D12 the device keeps the GPU object until the fence value of the last submission that could use it has passed (`RHI/DeferredRelease.h`); objects destroyed while a frame is being recorded wait for that frame's own fence value. Metal needs no queue, because command buffers retain the resources they use.
- `Device::resourceCounts()`: live buffers, textures and samplers, and objects awaiting release; shown live in the System Info panel.
- The device logs every buffer, texture and sampler still alive when it is destroyed, by name.
- D3D12 persistent descriptors carry a handle, so a double free or a stale copy is caught.
- Texture demo: *Recreate textures* button, which replaces every texture while frames in flight still use the old ones.
- Unit tests for handles, the deferred release queue and the resource registry.

#### Constants
- `RHI/UploadRing`: per-frame scratch memory in one Upload buffer, one region per frame in flight plus one for immediate submissions, reset when the frame slot comes round again. Starts with 64 KB of zeros that unset constant slots read.
- `CommandList::setConstants(slot, data)` (and a typed overload) for cbuffer slots b0–b2 in both shader stages: copies the data into the ring and binds it. D3D12 uses root constant buffer views; Metal binds the buffer at `[[buffer(n)]]`.
- `Engine/Shaders/Constants.hlsli` (`ViewConstants` at b0) mirrored by `Renderer/ShaderConstants.h`, with `static_assert`s on every offset against HLSL's 16-byte-row packing.
- Texture demo: the ground plane is a unit quad in world space with a camera in b0 and a per-draw transform, texture-coordinate scale/offset and mip bias in b1. New *Mip bias*, *Field of view* and *Height* controls.
- Unit tests for the upload ring.

#### Scene viewport
- Scene target: the renderer owns a RenderTarget + Sampled texture (`Renderer::sceneTexture()`, `sceneFormat()`), and `beginScenePass()` / `endScenePass()` draw into it. `Renderer::finishScene()`, called by the Application after every module's `render()`, clears it if nothing drew and moves it to ShaderRead for the UI.
- *Scene* panel (`Editor/Source/Panels/ScenePanel`): shows the scene target with `ImGui::Image`, resizes it to the panel's size in pixels (full resolution on Retina), shows the resolution and graphics API, and reports whether the mouse is over it. Docked in the centre by the default layout.
- `ImGuiModule::textureId(texture)`: an ImTextureID for any device texture. On D3D12 the texture's SRV is copied into the shader-visible heap once, cached by `TextureHandle`, and freed when the texture is gone and the last frame that drew it has finished. On Metal the ID is the `MTLTexture`.

#### Editor camera
- Depth buffers: the `D32_FLOAT` format, `TextureUsage::DepthStencil`, the `DepthWrite` resource state, and `RenderPassDesc::depth` (load/store and clear depth). D3D12 creates depth-stencil views in a DSV heap; Metal sets the pass's depth attachment.
- Pipeline depth and blend state: `PipelineDesc::depthFormat`, `depth` (test, write, `CompareOp`) and `blend` (`Opaque` or straight `AlphaBlend`). On Metal the depth test is a separate `MTLDepthStencilState`, set with the pipeline.
- Pipelines with no vertex attributes, which draw without a vertex buffer (e.g. a full-screen triangle from `SV_VertexID`).
- Shared render pass checks: a depth target must match the colour target's size, and a pipeline's colour and depth formats must match the pass it is used in.
- `Renderer/Camera`: position, yaw and pitch, field of view and near plane, view and projection matrices, and a `reversedZ` switch (on by default) with the matching `clearDepth()` and `depthCompare()`.
- The scene target gets a depth target of the same size (`Renderer::sceneDepthFormat()`); scene passes clear it with the scene camera's clear depth. `Renderer::setSceneCamera()` and `sceneViewConstants()`.
- `ViewConstants` gains `inverseViewProjection` and `cameraPosition`.
- Editor camera (`Editor/Source/Scene/EditorCamera`): fly (right drag + WASD/QE), orbit (Alt + left drag), pan (middle drag, or Alt + Shift + left drag), dolly (wheel), F to focus on the origin.
- The Scene panel takes the mouse and keyboard from the UI while the pointer is over it or a drag that started there is held. It adds an axis gizmo that turns the view to look along an axis when an end is clicked, and a *Camera* menu with field of view, near and far plane, Reversed-Z, fly speed and grid settings.
- Infinite editor grid (`Engine/Shaders/Grid.hlsl`, `Editor/Source/Scene/EditorGrid`): one full-screen triangle, a ray-plane intersection per pixel, screen-space anti-aliased lines with major lines, red X and blue Z axes, fading with distance. Depth-tested against the scene with the hit point's depth, alpha-blended, never writing depth. Drawn by `EditorOverlayModule`, the last module.
- Texture demo: a z-fighting test, two walls a small distance apart far down -Z, with distance and separation controls.
- Unit tests for the camera (orientation, view, both depth conventions, and reversed-Z separating surfaces that standard depth cannot) and for depth render passes.

#### glTF models
- `Renderer/GltfImporter`: imports `.gltf` (separate or embedded buffers and images) and `.glb` with tinygltf into `ModelData`, a GPU-free description that unit tests can check. Reads POSITION, NORMAL and TEXCOORD_0 from any component type (normalized integers included, so KHR_mesh_quantization is supported), any byte stride, and sparse accessors; 8/16/32-bit indices widened to 32 bits; triangle strips and fans converted to lists; flat normals generated when a primitive has none. The default scene's node hierarchy is flattened into instances with complete transforms. Materials (base colour factor and texture, metallic/roughness factors, alpha mode and cutoff, double-sided) and samplers are imported; only images a drawn material uses are decoded. Every accessor and index is bounds-checked, and broken parts are skipped with a warning. Files are read through SDL, so UTF-8 paths work on Windows.
- `Renderer/Model`: a model on the GPU, with one vertex buffer and one index buffer for all primitives, sRGB base colour textures with CPU-generated mips, and samplers shared between textures with equal settings.
- `Renderer/MeshRenderer` and `Engine/Shaders/Mesh.hlsl`: base colour (factor × texture) under a fixed directional light and sky/ground ambient; alpha mask and blend (blended primitives after opaque ones, unsorted); double-sided materials; mirrored instances (negative determinant) drawn with clockwise front faces. A white stand-in for materials without a texture, a magenta checker for textures that could not be loaded, and debug views of base colour, normals and texture coordinates.
- `Math/Aabb.h`: axis-aligned bounding boxes, with a transformed() that encloses the eight transformed corners.
- `Platform/FileSystem`: `readFile()`, `fileExists()` and `fileSize()`.
- Editor: a *Model* panel (`Editor/Source/Scene/ModelViewerModule`) that opens the sample model at start-up, opens others by path or by dropping a `.gltf` / `.glb` file on the window, fits the model to the view, rotates it, switches the debug view, and lists its instances and materials.
- The *Lantern* sample model (Khronos glTF sample assets, CC0) is downloaded at configure time, copied next to the editor and included in the release zip. tinygltf and nlohmann/json licence notices are included too.
- Unit tests for the importer: interleaved attributes and node transforms, flat normals, normalized texture coordinates, triangle strips, sparse accessors, out-of-bounds accessors and indices, materials, samplers and embedded images, binary files, and unsupported required extensions.

### Changed

#### Textures and samplers
- The Metal shader build passes `--msl-decoration-binding` to SPIRV-Cross, so HLSL register numbers become the Metal binding indices.
- The ImGui D3D12 backend takes its descriptors from the device's shader-visible heap instead of a heap of its own, so drawing the UI no longer switches descriptor heaps.
- `beginRenderPass()` moves its target to the RenderTarget state through the same texture state tracking as everything else; backbuffers are created with RenderTarget usage.

#### Resource lifetimes
- `Device::createBuffer/createTexture/createSampler` are no longer virtual: they validate the description, call the backend's `create*Impl()` and register the resource.
- The texture demo builds a new vertex buffer when the window is resized instead of calling `waitIdle()` and overwriting the old one.

#### Constants
- The D3D12 root signature gains three root CBVs (b0–b2) after the SRV and sampler tables.
- The texture demo draws one 4-vertex quad twice instead of building clip-space vertices on the CPU, so resizing no longer creates any buffer.

#### Scene viewport
- The texture demo renders into the scene target instead of the backbuffer; its aspect ratio follows the Scene panel. Only the UI draws to the backbuffer now.
- `EditorModule` takes the `ImGuiModule`; the dock space no longer has a transparent central node.

#### Editor camera
- The texture demo is seen through the editor camera; its ground is 40 x 40 units around the origin, just below the grid. Its *Field of view* and *Height* controls are gone, and the corner quad uses a pipeline without depth testing.
- Module order in the editor: ImGui, Editor, Texture Demo, Editor Overlays. The Editor's dock space must exist before other modules submit windows.

#### glTF models
- The texture demo has a *Visible* switch.

### Removed
- The Phase 1 triangle (`TriangleModule`, `Triangle.hlsl`), replaced by the texture demo.

## [0.2.0] - 2026-10-15

Phase 1: RHI and first triangle.

### Added
- Rendering hardware interface (`Engine/Source/RHI/`): device, swapchain, command list, texture and buffer interfaces, with two frames in flight.
- Direct3D 12 backend: debug layer (messages routed to the Console panel where supported), high-performance adapter selection, flip-model swapchain with a frame-latency waitable object, tearing when VSync is off, swapchain resize, live-object report at shutdown.
- Metal backend: command buffers with semaphore-based frames in flight, `CAMetalLayer` swapchain, Metal API validation and GPU frame capture enabled in the Xcode scheme.
- Null backend for headless builds and unit tests.
- Buffers in GPU-only, upload and readback memory; buffer copies; resource-state barriers; immediate submission for load-time work; `uploadBuffer` / `readbackBuffer` helpers and a start-up round-trip self-test in Debug builds.
- System Info panel shows the graphics API, GPU, memory, driver version and the attached GPU capture tool.
- In-app GPU frame capture (*Debug → Capture GPU Frame*, F11): RenderDoc in-app API when launched from RenderDoc, PIX's GPU capturer with `--pix`, and `MTLCaptureManager` under Xcode. Command-line options `--pix` and `--gpu-validation`.
- Build-time shader compilation (`cmake/ArclightShaders.cmake`): HLSL → DXIL with DXC on Windows (pinned v1.9.2607); HLSL → SPIR-V → MSL (SPIRV-Cross) → `.metallib` on macOS. Debug shaders keep debug info; Release shaders are optimised. Compiled shaders are copied into the release zip.
- Graphics pipelines: `rhi::Pipeline` with vertex layout, cull mode and front-face winding; D3D12 root signature and pipeline state object, Metal render pipeline state with a vertex descriptor.
- Draw commands: `setPipeline`, `setVertexBuffer`, `setIndexBuffer`, `draw`, `drawIndexed`.
- The editor draws a coloured triangle from GPU-only vertex and index buffers (`Editor/Source/Scene/TriangleModule`).
- `rhi::Shader`, `Device::createShader()` and a `ShaderLibrary` that loads compiled shaders from the `Shaders/` folder next to the executable.

### Changed
- The editor executable is built into `build/<preset>/bin/<Config>/`, next to its `Shaders/` folder.
- macOS builds need the Vulkan SDK for DXC; the release workflow installs it.
- The editor UI renders through the engine's RHI (`imgui_impl_dx12` / `imgui_impl_metal`) instead of SDL_Renderer.
- Resizing the window resizes the swapchain.

## [0.1.0] - 2026-10-14

Phase 0: Foundations. No GPU rendering yet.

### Added
- CMake build with presets for Visual Studio 2022 (Windows x64) and Xcode (macOS, Apple silicon).
- Dependencies fetched by CMake at pinned versions: SDL3 3.4.18 (with SHA-256 check), Dear ImGui 1.92.9b (docking), doctest 2.5.3.
- `ArclightEngine` static library and `Arclight` editor executable.
- SDL3 window and an application loop with ordered module init and reverse-order shutdown; the loop sleeps while the window is minimised.
- Logging (`ARC_LOG_*`) using `std::format` and `std::source_location`, and asserts (`ARC_ASSERT`, `ARC_VERIFY`, `ARC_UNREACHABLE`).
- Frame timing on `steady_clock`, a game clock with play, pause, stop, single-step and time scale.
- Keyboard, mouse and gamepad input.
- Math library (vectors, quaternions, matrices) with unit tests.
- Dockable Dear ImGui editor shell with Console, Performance (FPS graph), Playback and System Info panels, and View > Reset Layout.
- Release packaging: the Release editor build has no console window on Windows, and `cmake --workflow --preset <platform>-release` configures, builds, tests and zips it.
- GitHub Actions workflow that builds the Windows and macOS zips and drafts a GitHub release when a `v*` tag is pushed.

[Unreleased]: https://github.com/Anand-Ramnarain-27/arclight-engine/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/Anand-Ramnarain-27/arclight-engine/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/Anand-Ramnarain-27/arclight-engine/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/Anand-Ramnarain-27/arclight-engine/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/Anand-Ramnarain-27/arclight-engine/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Anand-Ramnarain-27/arclight-engine/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Anand-Ramnarain-27/arclight-engine/releases/tag/v0.1.0
