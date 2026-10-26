# Radoub.UI

Shared Avalonia UI components for the Radoub toolset.

---

## Overview

Radoub.UI provides reusable UI controls and shared infrastructure for all Radoub tools. Built on Avalonia 11.x, the library offers inventory management, file browsing, theming, and cross-tool consistency.

**Status**: Stable
**Dependencies**: Radoub.Formats (for IGameDataService, UtiFile)

---

## Controls

| Control | Purpose |
|---------|---------|
| [ItemListView](#itemlistview) | DataGrid-based item display with sorting and selection |
| [ItemFilterPanel](#itemfilterpanel) | Text search and category filtering |
| [ItemDetailsPanel](#itemdetailspanel) | Read-only item detail view (icon, name, type, ResRef, tag, value, source, properties) |
| [EquipmentSlotsPanel](#equipmentslotspanel) | Visual equipment slot layout |
| [ModelPreviewGLControl](#modelpreviewglcontrol) | OpenGL 3D model renderer for creatures, items, placeables (#2156) |
| [ModelPreviewPanel](#modelpreviewpanel) | Wraps `ModelPreviewGLControl` with camera controls + optional state selector (#2430) |
| [FileBrowserPanelBase](#filebrowserpanelbase) | Collapsible file browser panel (base class) |
| [ScriptBrowserWindow](#scriptbrowserwindow) | Shared script discovery and assignment window |
| [SaveBlueprintWindow](#saveblueprintwindow) | Shared in-app blueprint Save/Save As dialog, module-default location (#2515) |
| [PortraitBrowserWindow](#portraitbrowserwindow) | Shared portrait picker driven by `IPortraitBrowserContext` (#2291) |
| [StatusBarControl](#statusbarcontrol) | Shared status bar with progress indicator |
| [TokenTextBlock](#tokentextblock) | NWN color token rendering in text |
| [TokenInsertionWindow](#tokeninsertionwindow) | 2-tab token chooser (Standard Tokens + Custom/Colors) with quick slot config |

---

## ItemListView

DataGrid control for displaying item lists with sorting, selection, and drag support.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Items` | `ObservableCollection<ItemViewModel>?` | Items to display |
| `SelectedItems` | `ObservableCollection<ItemViewModel>` | Row-selected items |
| `CheckedItems` | `ObservableCollection<ItemViewModel>` | Checkbox-selected items |
| `ContextKey` | `string` | Key for column width persistence |
| `ColumnSettings` | `IColumnSettings?` | Column width storage provider |

### Events

| Event | Args | Description |
|-------|------|-------------|
| `SelectionChanged` | `SelectionChangedEventArgs` | Row selection changed |
| `CheckedItemsChanged` | `EventArgs` | Checkbox selection changed |
| `ItemOpenRequested` | `ItemViewModel` | User requests to open item |
| `ItemEditRequested` | `ItemViewModel` | User requests to edit item |
| `DragStarting` | `ItemDragEventArgs` | Drag operation started |

### Features

- **Multi-column display**: Name, ResRef, Tag, Type, Value, Properties
- **Sorting**: Click column headers to sort
- **Selection modes**:
  - Row selection (Extended mode: Ctrl+click, Shift+click)
  - Checkbox selection (Select All / Select None buttons)
- **Column persistence**: Widths saved via `IColumnSettings`
- **Context menu**: Open, Edit, Copy ResRef, Copy Tag
- **Drag source**: Initiate drag-drop operations

### Usage

```xml
<radoub:ItemListView
    Items="{Binding BackpackItems}"
    SelectedItems="{Binding SelectedItems}"
    ContextKey="Backpack"
    ColumnSettings="{Binding ColumnSettings}"
    SelectionChanged="OnItemSelectionChanged"
    ItemOpenRequested="OnItemOpen" />
```

---

## ItemFilterPanel

Collapsible filter panel for ItemListView. Provides text search, source filtering, and type filtering.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Items` | `ObservableCollection<ItemViewModel>?` | Source items to filter |
| `FilteredItems` | `ObservableCollection<ItemViewModel>` | Output: filtered items |
| `SearchText` | `string` | Text search query |
| `ShowStandard` | `bool` | Show base game (BIF) items |
| `ShowOverride` | `bool` | Show Override-folder items (default off, #1995) |
| `ShowHak` | `bool` | Show module HAK-pack items (default on) |
| `ShowModule` | `bool` | Show loose module-directory items (default on) |
| `ItemTypes` | `ObservableCollection<ItemTypeInfo>` | Available type filters |
| `SelectedItemType` | `ItemTypeInfo?` | Selected type filter |
| `GameDataService` | `IGameDataService?` | For loading types from baseitems.2da |
| `FilterSettings` | `IFilterSettings?` | State persistence |
| `ContextKey` | `string` | Key for filter persistence |

### Events

| Event | Description |
|-------|-------------|
| `FilterChanged` | Filter criteria changed |

### Filter Types

1. **Text Search**: Matches Name, Tag, or ResRef (case-insensitive)
2. **Source Filter**: Four independent toggles — Standard / Override / HAK / Module (#1995). Each maps to a `GameResourceSource` value; the real source is carried end-to-end on `SharedPaletteCacheItem.Source` (no standard-vs-custom flattening). Defaults: Standard/HAK/Module on, Override off.
3. **Type Filter**: Categories from baseitems.2da (Weapon, Armor, etc.)

### Behavior

- **Debounce**: 300ms delay before applying text filter (prevents lag during typing)
- **Persistence**: Filter state saved via `IFilterSettings` interface
- **Collapsible**: Panel collapses to save space when not filtering
- **Garbage filtering**: Blank/invalid label checks removed; delegates to `GarbageFilterService` via `ItemViewModelFactory` upstream

### Testability (#2360)

The multi-criteria match logic is a pure static helper, `Radoub.UI.Models.ItemFilterPredicate.Matches(...)` — source/type/slot/text/property predicates with no Avalonia dependency. `ItemFilterPanel.MatchesFilter` delegates to it. Unit-tested in `ItemFilterPredicateTests` without constructing the control. Companion seams from the same sprint: `SearchBarCriteriaFactory.Build(...)` (SearchBar criteria assembly) and `Radoub.UI.Services.PickerSearchHelper.Matches(...)` (shared name/id contains for tool picker search boxes). `ItemBrowserPanel` source checkboxes carry AutomationIds `ItemBrowser_Check_Module/Hak/Bif` for FlaUI reach.

### Usage

Wire ItemFilterPanel output to ItemListView:

```xml
<radoub:ItemFilterPanel
    x:Name="FilterPanel"
    Items="{Binding AllItems}"
    GameDataService="{Binding GameDataService}"
    FilterSettings="{Binding FilterSettings}"
    ContextKey="Backpack" />

<radoub:ItemListView
    Items="{Binding #FilterPanel.FilteredItems}"
    ... />
```

---

## ItemDetailsPanel

Read-only item detail view extracted from Quartermaster's `InventoryPanel.axaml` (#1996, PR #2151) and adopted by Fence and Quartermaster. Bound via `DataContext` to an `ItemViewModel` — null DataContext shows the "Select an item to view details" placeholder; non-null DataContext renders icon, name, base item type, ResRef, tag, value, source, and properties.

### Visibility Pattern

The placeholder and detail blocks toggle on `DataContext` null via `ObjectConverters.IsNull` / `IsNotNull` against `$parent[UserControl].DataContext` — no code-behind required. To clear the panel, set `DataContext = null`.

### Required ItemViewModel Fields

| Field | Used For | Empty/Null Behavior |
|-------|----------|--------------------|
| `IconBitmap` | Icon image | Empty image (callers should pre-resolve with placeholder) |
| `Name` | Display name | Empty (no fallback) |
| `BaseItemName` | Base item type label | Empty (no fallback) |
| `ResRef` | ResRef row | "—" via `StringOrEmDashConverter` |
| `Tag` | Tag row | "—" via `StringOrEmDashConverter` |
| `Value` | Value row (gp) | `0 gp` |
| `SourceLocation` / `Source` | Source row | Falls back to `Source.ToString()` via `ItemViewModelSourceDisplayConverter` |
| `PropertiesDisplay` / `PropertyCount` | Properties row | "N properties" or "None" via `ItemViewModelPropertiesDisplayConverter` |

### Converters

Three converters in `Radoub.UI/Converters/` ship with the control:

| Converter | Purpose |
|-----------|---------|
| `ItemViewModelSourceDisplayConverter` | Returns `SourceLocation` if non-empty, else `Source.ToString()` |
| `ItemViewModelPropertiesDisplayConverter` | Returns `PropertiesDisplay`, else "N properties", else "None" |
| `StringOrEmDashConverter` | Returns "—" for empty strings |

### Companion Controls

For tool-specific extras that don't belong on the shared panel, place a companion `UserControl` directly below `ItemDetailsPanel` in a `StackPanel` and bind its `DataContext` independently. Fence does this with `MerchantEditor.Controls.StoreItemExtrasPanel` (sell/buy price, infinite, store panel) — see Fence dev-architecture.

### Usage

```xml
<radoub:ItemDetailsPanel x:Name="ItemDetailsView"
                         AutomationProperties.AutomationId="ItemDetailsView"/>
```

```csharp
// Show item
ItemDetailsView.DataContext = itemViewModel;

// Clear
ItemDetailsView.DataContext = null;
```

---

## EquipmentSlotsPanel

Visual grid showing creature equipment slots with item icons and validation.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Slots` | `ObservableCollection<EquipmentSlotViewModel>` | All equipment slots |
| `SelectedSlot` | `EquipmentSlotViewModel?` | Currently selected slot |
| `ShowNaturalSlots` | `bool` | Show creature-only natural slots |

### Events

| Event | Args | Description |
|-------|------|-------------|
| `SlotClicked` | `EquipmentSlotViewModel` | Slot clicked |
| `SlotDoubleClicked` | `EquipmentSlotViewModel` | Slot double-clicked |
| `DragStarting` | `EquipmentSlotDragEventArgs` | Drag from slot started |
| `ItemDropped` | `EquipmentSlotDropEventArgs` | Item dropped on slot |

### Slot Types

**Standard Slots** (14):
- Head, Chest, Boots, Belt, Cloak
- Left Hand, Right Hand, Arrows, Bullets, Bolts
- Creature Skin, Creature Left, Creature Right, Creature Bite

**Natural Slots** (4, creature-only):
- Claw Left, Claw Right, Skin, Bite

### Features

- **Tab switching**: Standard vs Natural slot views
- **Validation warnings**: Invalid equipment shows warning icons
- **Drag-drop**: Move items between slots and backpack
- **Tooltips**: Item names on hover

### Usage

```xml
<radoub:EquipmentSlotsPanel
    Slots="{Binding EquipmentSlots}"
    SelectedSlot="{Binding SelectedSlot}"
    ShowNaturalSlots="{Binding IsCreature}"
    SlotClicked="OnSlotClicked"
    ItemDropped="OnItemDropped" />
```

---

## ModelPreviewGLControl

OpenGL renderer for NWN MDL models. Promoted from Quartermaster to `Radoub.UI` in PR #2156 (#1908 prep) so creatures, items, placeables, doors, tiles, and VFX can all render through one path. Inherits from Avalonia's `OpenGlControlBase` — GL lifecycle (init, render, deinit) is driven by Avalonia's compositor, not by host code.

### Companion types

All co-located in `Radoub.UI`:

| Type | Location | Purpose |
|------|----------|---------|
| `ModelPreviewGLControl` | `Radoub.UI.Controls` | Avalonia `OpenGlControlBase` subclass; main render loop, mesh upload, view matrix, debug mode |
| `OpenGLShaderManager` | `Radoub.UI.Controls` | GLSL program compile/link/bind, uniform location cache |
| `MeshSkipHeuristic` | `Radoub.UI.Controls` | Static helper — skip tiny bone-visualisation trimeshes (#2057) |
| `SmoothGroupNormals` | `Radoub.UI.Controls` | Per-corner normal computation using NWN smoothgroup semantics (#2026) |
| `VertexWelder` | `Radoub.UI.Controls` | Post-corner-expansion deduplication of `(position, normal, uv)` triples |
| `ModelViewController` | `Radoub.UI.Services` | Pure-math camera/orbit/zoom-at-cursor + animation-pose evaluation; no GL dependency |
| `TextureService` | `Radoub.UI.Services` | PLT/TGA/DDS texture loading, palette layered texture rendering, LRU caches (palette 128, rendered 64) |
| `TextureSourcePolicy` | `Radoub.UI.Services` | Static helper — decides `PreferBifTextures` from the model's resolved source tier (#1758) |
| `MdlPartComposer` | `Radoub.UI.Services` | Composes a skeleton + body-part MDLs into one model; per-mesh bone attach for ordinary parts, whole-subtree graft for full-body parts (robes, #1989) |

### Texture resolution & rendering (sprint #2381)

NWN:EE creature skins resolve textures two ways — an explicit `.mtr` material file, or a fixed suffix convention `<name>_d` (diffuse) / `_n` / `_r` / `_i`. The preview now supports both:

- **MTR diffuse resolution (#2496, #2497)**: when a mesh carries a `materialname`, `TextureService.LoadTextureWithKind(resRef, materialName, …)` resolves `<materialname>.mtr` (resource type 3007) and tries its `texture0` diffuse first (`ResolveDiffuseCandidates` orders MTR `texture0` → bare → `_d`, de-duped). `LoadMtr` parses the `.mtr` via `Radoub.Formats.Mtr.MtrReader`. The renderer threads each mesh's `MaterialName` from `UpdateTextures`. **Forward-looking**: the common CEP/PRC HAKs ship no `.mtr` (verified — zero 3007 resources), and the real CEP creatures (`c_roachbeetle`, `pack_beetle`) carry no `materialname` and resolve their diffuse as a plain bare-name DDS — the beetle white-model was already fixed by #1200. So this no-ops on current content; `[MTR]`-tagged logging in `TextureService` captures the first genuinely MTR-driven model for diagnosis. (Original #2482 triage assumed MTR was the white-model cause; investigation on #2497 disproved that for the available content.)
- **PBR diffuse fallback (#1755)**: `TextureService.LoadTextureWithKind` falls back to `<name>_d` when the bare name has no PLT/TGA/DDS. Fixes white CEP3-from-NWN2 creatures (Txpple beetles, CEP `una` spiders/rat).
- **Source-tier policy (#1758)**: `PreferBifTextures` is now driven by `TextureSourcePolicy.PreferBif(modelSource)` — HAK/Module models use the HAK-first chain (CEP texture wins); base/Override models keep BIF-prefer (#1867 bat-wing fix). `ModelService.LastLoadedModelSource` exposes the model's resolved tier. When a non-base model still falls back to a BIF texture, `ModelPreviewGLControl.TextureSourceChanged` fires so the host can warn the preview may be inaccurate. General resolver-level generalization tracked in #2397.
- **High-res BioWare DDS + precedence (#1765)**: NWN:EE ships a high-res BioWare-format DDS (no `DDS ` magic; 20-byte header `{u32 width, height, colors(3=DXT1/4=DXT5)}` + DXT blocks) alongside the legacy low-res TGA under the same resref. The old PLT→TGA→DDS return-on-first-hit order returned the low-res TGA → blurry creatures (Drow Matron 64×64 vs the real 512×512). Both `LoadTextureWithKind` (`BestOfTgaDds`) and the prefer-BIF path (`LoadTextureFromBaseWithKind` via `DecodeBaseTga`/`DecodeBaseDds`) now pick the **strictly** higher-resolution of TGA vs DDS (tie keeps TGA, preserving its alpha/orientation); PLT still wins first. `Radoub.Formats.Dds.BiowareDdsReader` (stb-derived DXT1/DXT5 decode, ported from rollnw) decodes the BioWare variant for icon/portrait consumers via `ImageService`; the preview's `LoadDdsTexture` keeps its own wrap-in-MS-header+Pfim+`SwapRedBlue` path (#1867) — both verified to produce identical channel order. Consolidating the two onto `BiowareDdsReader` is open follow-up.
- **Lighting (#1762)**: ambient `0.95→0.70`, midtone gamma `1/1.6→1/1.1` — the old values bleached textures pale (most visible once `_d` diffuse loaded on many creatures).
- **Full-body part graft (#1989)**: a robe is a near-complete posed body (own torso/limb hierarchy + coat/arms skin meshes), not a single part. `MdlPartComposer` grafts the robe's whole subtree preserving internal transforms (`IsFullBodyPart` → `GraftPartSubtree`) instead of splicing meshes onto skeleton bones (which collapsed/ballooned limbs). `CloneTrimeshShallow` preserves `MdlSkinNode` type. QM-side `RobePartSuppression` skips the body parts the robe replaces, but only when the robe actually resolved. Per-variant residuals (#2398), robe/skin animation (#2399, #2400).

- **Skinned-mesh deformation (#2399)**: skin meshes now deform with the animated skeleton via linear-blend skinning. `SkinDeformer` (pure math: `inverseBind = meshBindWorld · inverse(boneBindWorld)`, `skin = inverseBind · boneAnimWorld`, row-vector order) + `SkinMatrixBuilder` (resolves each slot's bone — preferring `MdlSkinNode.BoneNodes` set at composite time over name lookup, since a composite has duplicate bone names). The format layer populates `MdlSkinNode.BoneNodeNames` post-parse (`SkinBoneResolver`, inverting `NodeToBoneMap`). At bind pose skin matrices collapse to `meshBindWorld`, so static models are unchanged. The dead `ApplySkinTransform`/stored `m_aQBoneRefInv` are unused — inverse bind is recomputed from the hierarchy (matches rollnw / nwn_mdl_webviewer). Verified to 0.00000 against the webviewer reference. Snake (#2126) / 4-leg (#2139) cases under epic #2400 can reuse this mechanism.

### Mesh transparency pipeline (#2540, epic)

Meshes can render opaque, alpha-test (cutout), or alpha-blended instead of all-opaque. The classification follows the rollnw renderer's 3-state model: a mesh's `TransparencyHint` is a *gate*, not a switch — `TransparencyHint == 0` is never cutout/blend (NWN:EE `_d` PBR maps overload the alpha channel as a spec value, so a blanket `discard` punches holes in opaque bodies; this was the #2507 trap).

- **`MeshTransparency`** (`Radoub.UI.Controls`, pure + unit-tested): `AnalyzeAlphaProfile(rgba)` classifies a texture's alpha channel as `Opaque` / `Binary` / `Graded`. Transparency requires **real near-transparent texels** — at least one texel with `alpha ≤ 16` (`MinTransparentTexels`, #2615); a channel with none is a packed spec/gloss map (NWN:EE `_d` skins, e.g. `boy_head` minAlpha=42) and stays `Opaque`, even though it has a sub-255 gradient. This mirrors xoreos's `alphaMean != 1.0` gate (`modelnode.cpp:473`). Given near-zero texels exist: ≥5% of texels in the soft band [11,244] → `Graded`, else `Binary`. `ClassifyMesh(alpha, transparencyHint, profile)` → `MaterialMode { Opaque, Cutout, Transparent }`: mesh `Alpha < 0.999` → Transparent (controller fade wins); else `TransparencyHint > 0` with Binary → Cutout, Graded → Transparent; else Opaque. `SortBackToFront((hint, depth)[])` orders transparent meshes by `TransparencyHint` ascending then farthest-depth-first.
- **Plumbing**: `MeshDrawCall` carries `MeshAlpha`, `TransparencyHint`, and a per-mesh `Centroid`. Each texture's `AlphaProfile` is computed once at `UploadTexture` and cached in `_textureAlphaProfile` (kept in lockstep with `_textureCache` at every add/remove/clear site). `ClassifyMesh` runs in the draw loop, where the resolved texture (and its profile) is known — mesh buffers are built before textures upload, so classification can't happen at buffer-build time.
- **Shader** (`OpenGLShaderManager`): new `meshMode` / `alphaThreshold` / `meshAlpha` uniforms. Cutout (`meshMode == 1`) discards texels below `alphaThreshold` (0.5). Output alpha is `1.0` for opaque/cutout, `texAlpha * meshAlpha` for Transparent.
- **Two-pass draw**: pass 1 draws opaque + cutout (depth write on, no blend); pass 2 draws Transparent meshes sorted back-to-front (`SortBackToFront` over centroids transformed by `m · view`), `GL_BLEND` `(SRC_ALPHA, ONE_MINUS_SRC_ALPHA)`, `DepthMask(false)` so overlapping translucent layers don't cull each other, depth TEST still on so opaque geometry occludes them. State restored after, before the particle path. Centroid is accumulated in world space during vertex emission, then re-centered by `_modelCenter` alongside the GPU vertices (same space as `aPosition`).
- **Status — infrastructure only**: the two tracked CEP models carry no per-mesh MDL transparency signal (`c_zod_rat` all meshes `Alpha=1, hint=0`; dire-tiger mane `hint=0`, cutout overloaded into `_d` alpha), so the safe classifier leaves them opaque and #2435 / #2507 stay open pending MTR `renderhint` support (#2482 / #2497).
- **#2615 false-positive fix**: before the near-zero gate, hint-less static creatures whose `_d` skin packs a spec/gloss map in alpha (`c_ykid_m` head_g/torso) were classified Graded/Binary → drawn in the blend pass with depth-write off → see-through faces. The gate keeps them Opaque (verified: all 17 `c_ykid_m` meshes Opaque post-fix; `c_zod_rat`, which reaches alpha 0, still Transparent).

### Particle emitter rendering (#2395)

Emitter nodes (glow orbs, sparkle trails, ghost wisps) now simulate and render. Aurora particle behavior was ported from the MIT-licensed **rollnw** (`github.com/jd28/rollnw`) and **nwn_mdl_webviewer** (`github.com/dunahan/nwn_mdl_webviewer`) projects, with binary node layout from **nwnexplorer** (credited in the repo README + `THIRD-PARTY-NOTICES.md`).

Pipeline (`Radoub.UI/Particles/` is pure/CPU and unit-tested; the GL render lives in `ModelPreviewGLControl.Particles.cs`):

```
MdlEmitterNode → EmitterCompiler.Compile → CompiledEmitter
              → ParticleSystem.Update(dt, worldPos, worldRot)  [spawn/age/integrate]
              → billboard VBO + blend  [ModelPreviewGLControl.Particles.cs]
```

- **Parse** (`Radoub.Formats`): emitter controllers (birthrate, lifeExp, velocity, randvel, spread, mass, size/color/alpha Start/Mid/End, percent times, fps, frame*) parse into typed `MdlEmitterNode` fields in both binary and ASCII readers. Fixed a pre-existing emitter texture-field width bug (32→64 bytes). Mid color/alpha/size track `Has*Mid` presence flags — when unauthored they default to the start/end midpoint (not the white field default), matching rollnw. **Emitter flags decode symmetrically (#2544)**: the binary reader (`MdlBinaryReader.TypeParsing.cs`) decodes the `EmitterFlags` bitfield (0x144) into the discrete bools (`P2P`, `AffectedByWind`, `Bounce`, `Random`, `Inherit`, `InheritLocal`, `IsSplat`, `InheritPart`) and stringifies the spawn-type uint (0x84) — previously these were dropped on the binary path while ASCII populated them, so the same emitter yielded different node state. Bit constants from rollnw `EmitterFlag` (`Mdl.hpp`).
- **Compile** (`EmitterCompiler`): maps update/render/blend strings to enums, builds 3-key over-life curves at the percent times. `IsTinted` (flag 0x0008) is NOT a color gate (it means tint-by-scene-ambient per rollnw) — emitter color always applies.
- **Sim** (`ParticleSystem`, seeded `ParticleRng`): spawn accumulator, cone emission (local +Z rotated by the emitter node's world rotation), gravity `(0,0,-1)·9.81·mass·dt`, exponential drag `(1-drag)^dt`, over-life lerp. `dt` clamped (`MaxFrameDt`) + spawn capped (`MaxSpawnPerFrame`) against bad/huge frames. `PreWarm` advances to steady-state so emitters look already-running. NWN creature MDLs are modeled at true size (`node.Scale=1.0`), so MDL units == render units — velocity/gravity/size are used directly, no meter↔MDL conversion (#2434).
- **Render** (`ModelPreviewGLControl.Particles.cs`): billboards (own GL program + dynamic VBO), blend additive `(SRC_ALPHA,ONE)` / alpha / cutout, sprite-sheet UV subrect, particle textures loaded into `_textureCache` alongside mesh textures. Particle size is the **authored MDL size directly** (#2434/#2544 — the prior model-radius multiply crushed small creatures' particles to specks; authored sizes are already MDL-unit, same space as the mesh). The blanket model-radius clamp was **removed (#2544)** — independent X/Y half-extents are sent (`ParticleSizing.Resolve`, NaN/negative → 0) so non-square authored particles render non-square. The quad's expansion axes (`right`/`up`) are **baked per-vertex** (stride 19 floats) rather than passed as a uniform, so per-particle velocity modes orient each particle and all modes resolve through one path. Quad orientation per render mode via pure `ParticleBillboard.QuadBasis`: `Billboard_to_Local_Z` → emitter's local frame; `Billboard_to_World_Z` → world ground plane; `Aligned_to_World_Z` → up locked to world +Z; `Aligned_to_particle_dir`/motion-blur → per-particle velocity-aligned (`IsVelocityDependent`, velocity rotated by model rotation); `Normal`/unmapped → camera-facing. Emitter world transform samples the active animation pose. Driven by the ~30fps `OnAnimTick` clock, which runs when the model `HasEmitterNodes()`.

**At-rest emission gate (#2544/#2439).** `EmitterAnimationGate.ShouldRenderAtRest(model, emitterName)` decides whether an emitter renders in the preview's default/idle pose. NWN placeable destruction effects (wood debris, fire) are emitters keyed to a `die` animation: their birthrate is 0 in the `default` animation and only fires on destruction. The gate is model-led — it reads the emitter's birthrate in the `default` animation (`> 0` → render, `≤ 0` → silent), falling back to the static header when no `default` animation drives the emitter (e.g. creatures with no `default` anim render as before). `RebuildParticleSystems` skips gated-off emitters. Verified against base-game models: bookshelf (`plc_a02`) all-silent, brazier (`plc_i05`) flames render + debris silent, `c_fairy` unchanged. Two follow-ups: firing the effect while the `die` animation plays (#2555) and re-gating per selected state animation so the brazier flame turns off in the deactivated state (#2556).

Render/emission modes with no faithful implementation (Beam/Mesh/LinkedChain) log once and fall back to billboard. The "Preview incomplete" indicator still fires for emitter models (#2433 follow-up).

### Memory hardening (preserved across the move)

- LRU caches in `TextureService` (palette 128, rendered 64) — sized to bound the worst-case to ~32 MB + ~256 MB
- `_shaderManager?.Cleanup()` called in `OpenGlDeinit` — host's `Unloaded` chain wraps it
- TRACE-level MDL parser logs (#2142 — was DEBUG, demoted to fix startup slowdown from ~165k log lines per session)
- `TextureService.PreferBifTextures` setter clears the cache (#1867 fix preserved)

### Ownership pattern (no DI container)

There is no DI container in this repo. `TextureService` is constructed per-MainWindow alongside `IGameDataService` (`new` in `App.axaml.cs` or `MainWindow.Lifecycle.cs`). The renderer reads it from its containing panel via `SetTextureService(...)`. PR #2156 did **not** introduce a singleton — Quartermaster keeps its construction site, and Relique (PR3) will construct its own instance the same way.

### Tech debt

- `ModelPreviewGLControl.cs` is ~1950 lines (grew with #2395 particle wiring, #2540 transparency, #2544 emitter gate) — tracked in **#2127** for partial-class split (`Input.cs`, `Animation.cs`, `Textures.cs`, core; particle render already split into `.Particles.cs`). Independent cleanup, not blocking renderer reuse.

### Usage (host pattern)

```xml
<radoub:ModelPreviewGLControl x:Name="ModelPreviewGL"/>
```

```csharp
// In host's MainWindow lifecycle:
var textureService = new Radoub.UI.Services.TextureService(_gameDataService);
ModelPreviewGL.SetTextureService(textureService);

// Load a model (TextureService is already wired):
ModelPreviewGL.SetModel(mdlModel);
```

See `Quartermaster/Quartermaster/Views/Panels/AppearancePanel.axaml.cs` for the canonical wrapper pattern.

---

## ModelPreviewPanel

Shared `UserControl` (PR #2438, #2430) that wraps `ModelPreviewGLControl` with the camera-control surface that previously lived only in Quartermaster's `AppearancePanel`: a transparent input overlay (the GL control has no Background, so pointer/wheel/key must hit a sibling) plus a rotate/zoom/reset button bar. Reliquary adopts it; Quartermaster and Relique migration is a noted follow-up.

The camera math is unchanged — it still lives in `ModelViewController` / `ModelPreviewGLControl`. This panel only forwards user input to it.

### Surface

| Member | Purpose |
|--------|---------|
| `Preview` | The inner `ModelPreviewGLControl` (hosts load models / set the texture service through this) |
| `ShowStateSelector(states, selected)` | Show the optional state dropdown; ≤1 state hides the row |
| `HideStateSelector()` | Hide + clear the dropdown |
| `StateSelected` (event `EventHandler<byte>`) | Raised on user state pick (never on populate); host owns posing the model |
| `PreviewState(byte Value, string Label)` | Item record for the state dropdown |

### Interaction

Left-drag rotate, middle-drag or Shift+left-drag pan, wheel zoom-at-cursor, arrows/WASD rotate, Home reset. The rotate-vs-pan decision is the pure `PreviewDragModeDecider.Decide(isLeft, isMiddle, shift)` (unit-tested). Models default to facing the camera (`ModelViewController` initializes `RotationY = π`); fit-to-view is automatic on load when the GL control computes the model bounds.

### Named-control resolution

This control has a hand-written `InitializeComponent` (calls `AvaloniaXamlLoader.Load` only), so the Avalonia name-generator's x:Name fields are declared but never assigned. Named children are resolved via `FindControl` in the constructor and cached — accessing the generated fields directly NREs at startup (PR #2438 fix). This is the established pattern for controls in this repo with a hand-written `InitializeComponent`.

---

## StatusBarControl

Shared status bar control used by all 6 Radoub tools. Provides consistent layout: module indicator (far left), primary/secondary/tertiary text, file path (far right), and indeterminate progress bar.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `ModuleIndicator` | `string?` | Bold text on far left; auto-hides when null/empty (#1987) |
| `ModuleIndicatorForeground` | `IBrush?` | Foreground brush for module indicator (e.g., info when loaded, warning when not) (#1987) |
| `PrimaryText` | `string` | Left-aligned status text (default: "Ready") |
| `SecondaryText` | `string?` | After primary (e.g., item count) |
| `TertiaryText` | `string?` | Right-aligned (e.g., TLK status) |
| `FilePath` | `string?` | Far right, leading-ellipsis trim + 500px cap so the filename stays visible when paths are long (was trailing-ellipsis + 300px cap). Tooltip shows the full sanitized path. (#2229 / PR #2230) |
| `ShowProgress` | `bool` | Indeterminate progress indicator |

### Usage

```xml
<radoub:StatusBarControl
    ModuleIndicator="{Binding ModuleName}"
    ModuleIndicatorForeground="{Binding ModuleIndicatorBrush}"
    PrimaryText="{Binding StatusText}"
    SecondaryText="{Binding ItemCount}"
    TertiaryText="{Binding TlkStatus}"
    FilePath="{Binding CurrentFilePath}"
    ShowProgress="{Binding IsLoading}" />
```

---

## ViewModels

### ItemViewModel

Wraps `UtiFile` with display-friendly properties.

```csharp
public class ItemViewModel : INotifyPropertyChanged
{
    public UtiFile Item { get; }
    public string Name { get; }
    public string ResRef { get; }
    public string Tag { get; }
    public string ItemType { get; }
    public int BaseItemValue { get; }
    public string PropertiesDisplay { get; }
    public bool IsSelected { get; set; }  // For checkbox binding
    public GameResourceSource Source { get; init; }  // Bif/Override/Hak/Module (#1995)
    public bool IsStandard { get; }  // convenience: Source == Bif
    public bool IsCustom { get; }    // convenience: Source != Bif
}
```

### ItemViewModelFactory

Creates ItemViewModels with resolved names from 2DA/TLK.

```csharp
public class ItemViewModelFactory
{
    public ItemViewModelFactory(IGameDataService gameDataService) { ... }

    public ItemViewModel Create(
        UtiFile item,
        string resRef,
        bool isStandard = false);

    public ItemViewModel CreateFromResRef(
        string resRef,
        byte[]? data,
        bool isStandard = false);
}
```

**Name Resolution Order**:
1. LocalizedName from UTI (if present)
2. BaseItem name from baseitems.2da + TLK
3. ResRef as fallback

**Garbage filtering**: Delegates to `GarbageFilterService.Instance` (from Radoub.Formats) for label validation. No longer carries its own `IsGarbageLabel` / `IsValidTlkString` methods.

### EquipmentSlotViewModel

Represents a single equipment slot.

```csharp
public class EquipmentSlotViewModel : INotifyPropertyChanged
{
    public int SlotId { get; }
    public string SlotName { get; }
    public ItemViewModel? EquippedItem { get; set; }
    public bool IsEmpty => EquippedItem == null;
    public bool HasWarning { get; set; }
    public string? WarningMessage { get; set; }
}
```

---

### VariablesPanel (#2293)

Shared local-variable editor (GFF VarTable) used by Quartermaster, Fence, Relique, and Trebuchet. A DataGrid (Name | Type | Value) with Add / Replace / Delete. Single source of truth — the four former tool-local `VariableViewModel` classes and their duplicate validation tests were deleted on migration.

`VariableViewModel` is the superset of all four: five engine types (`Int` / `Float` / `String` / `Object` / `Location`, per BioWare CommonGFFStructs §3 VarTable). `TypeIndex` maps 0=Int … 4=Location (not the old 3-type 0/1/2). Int/Float/String/Object are edited through one raw `ValueText` string so bad numeric input is kept and flagged (`HasError`/`ErrorMessage`), never silently reverted — the user fixes it or switches the type to String. Float requires an explicit decimal point (`5.0`, regex `^-?\d+\.\d+$`). Location keeps seven numeric fields.

Ownership split:

- The panel **owns validation**: it subscribes to its `Variables` collection and each item's `PropertyChanged`, revalidating on every edit (name format ≤32 `[A-Za-z0-9_]`, value parse, case-insensitive duplicate names). Hosts must not re-implement this — the gap previously left Trebuchet with stale validation.
- The panel is **undo-agnostic**: Add/Delete raise `AddRequested`/`DeleteRequested`; the host performs the collection mutation (so it can wrap it in an undoable command).
- `VariablesChanged` fires only on real user edits — not on a populate-time collection assignment — so screen switches / file loads do not falsely mark the document dirty. Hosts wire it to their dirty flag.
- `GridMaxHeight` bounds the inner DataGrid directly. When the panel sits in a host `ScrollViewer` (infinite height), capping the UserControl is not enough — the grid would measure to fit every row and never scroll. Hosts pass `GridMaxHeight`, not `MaxHeight`.
- `CanAdd` gates the Add button; hosts set it false until a document is loaded so Add does not silently no-op.
- `FocusSelectedName()` lands the cursor in a new row's name cell; hosts seed a unique default name via `VariableViewModel.NextDefaultName(...)` so the row starts valid and ready to overtype.

```mermaid
flowchart LR
    Host[Host MainWindow/Panel] -->|Variables, GridMaxHeight, CanAdd| VP[VariablesPanel]
    VP -->|AddRequested / DeleteRequested| Host
    VP -->|VariablesChanged on user edit| Host
    VP -->|owns| Val[RevalidateNames: name + value + dup]
```

### PaletteEditorViewModel (#2476, #2477)

Editing logic for the ITP palette editor. Holds the working `ItpFile` tree and the blueprint pool (`IBlueprintPaletteStore`); exposes the reorg ops, the read-only Uncategorized projection (`GetUncategorized`), and `Classify`. Each op delegates to the pure `PaletteReorgMutator` (see Services) wrapped in the mutate-refresh-rollback pattern: the model is mutated, an optional `onTreeChanged` UI refresh runs, and if it throws the change is rolled back. Ops return `bool` (`false` = no-op or rolled-back refresh). M3 (#2477) added `FileBlueprint` (add-only dual write for an uncategorized blueprint, refuses an already-listed one) and `SetBlueprintCategory` (stage `PaletteID` only — the single authoritative placement write; the tree entry is reconciled on save).

**PaletteID is authoritative for placement (M3 reversal of the M2 "tree wins" rule, #2477).** `Classify` places a blueprint under the category whose `Id == PaletteID`; if none matches it is Uncategorized. Stale `.itp` `Blueprints` entries are ignored for display, and the **drift** concept was removed — a category change made in another tool (Quartermaster, etc., which writes only the `PaletteID`) shows on Reload with no manual reconcile. `PaletteContext.BuildWriteSet` reconciles the tree to the PaletteIDs before writing, so the saved `.itp` matches the files.

---

## Services

### SharedPaletteCacheService

Cross-tool item palette cache with per-source granularity (BIF, Override, per-HAK). Cache files live under `~/Radoub/Cache/ItemPalette/` so multiple tools can read the same data without re-scanning.

Implements `IDisposable` (#2142) — disposes its `ReaderWriterLockSlim` on shutdown to release the kernel handle. Production owners must call `Dispose()` on window close: Quartermaster `MainWindow.OnWindowClosing`, Fence `MainWindow.OnWindowClosing`, Trebuchet `PaletteCacheWarmupService.Dispose`.

Build-lock sentinels (`{source}.json.building`) coordinate across tool processes — stale locks (dead PID or older than 5 minutes) are automatically taken over.

#### HAK Cache Invalidation on Source Delete (#2261)

`HasValidSourceCache("hak", sourcePath)` and `LoadSourceCache("hak", sourcePath)` both return false / null when `!File.Exists(sourcePath)`. The earlier code only checked modification time when the HAK existed and otherwise fell through to `return true`, so a deleted HAK left its cache marked valid forever. Aggregation (`GetAggregatedCache`) already filtered missing HAKs at the file-list level; the bug surfaced when an individual tool called `HasValidSourceCache` directly to decide whether to rebuild a single source. After the fix, the cache is `false`/`null` on both load paths — every consumer (Relique, Fence, Quartermaster) sees the same answer.

#### Category-Aware Provider (#987, cache v5)

Each `SharedPaletteCacheItem` carries the blueprint's leaf `PaletteId` (`byte?`), captured at build time in both paths (`HakPaletteScannerService`, Quartermaster `BuildSourceCacheAsync`). Cache schema bumped v4 → v5; v4 files are rejected by `HasValidSourceCache` / `LoadSourceCache` / `GetAggregatedCache` and rebuilt once.

Two read methods support a lazy folder-tree browser without re-parsing the `.itp` at browse time:

- `GetCategoryNames(IGameDataService, resourceType, activeHakPaths?)` → `IReadOnlyList<PaletteCategoryInfo>`. Groups the aggregated cache by `PaletteId`, joins each group to its category via `IGameDataService.GetPaletteCategories` (the `*pal.itp` skeleton — name + `ParentPath`, never hardcoded), returns one descriptor per category-with-items plus item counts. Items with a null or unmapped `PaletteId` collapse into an `Uncategorized` bucket (`PaletteCategoryInfo.UncategorizedId = -1`; `Id` is `int` so the sentinel cannot collide with a real `byte` category id, including 0 = "Miscellaneous"). Category-id join is first-wins (`GroupBy`), so a non-deduping `IGameDataService` cannot throw.
- `GetCategoryBlueprints(categoryId, activeHakPaths?)` → items whose `PaletteId == categoryId`; pass `UncategorizedId` for the null-`PaletteId` bucket. Pure in-memory filter.

Category name and parent path are resolved at read time (not stored on the cache item) so renamed skeleton categories don't leave stale labels. Same-named categories under different parents stay distinct because identity is the unique `PaletteId` and the descriptor carries `ParentPath` for display. The consumer folder-tree UI (Quartermaster / Fence / Reliquary) is tracked in #987.

### ItemIconService

Provides item/portrait/spell/feat/skill/class icons from NWN game files. Decoded `ImageData` is converted to Avalonia `Bitmap` via SkiaSharp + PNG roundtrip.

Bitmap cache bounded with `LruCache<string, Bitmap?>` (capacity 2000) since #2142 — was an unbounded `ConcurrentDictionary` and could grow past the documented ~15-30 MB ceiling on large modules with many unique icons. Diagnostic accessors `CacheCount` and `CacheCapacity` expose state for memory triage.

### EventSubscriptions

Helper for tracking `(attach, detach)` pairs so panels can release inline-lambda subscriptions on `Unloaded`. Solves the closure-leak problem where `cb.IsCheckedChanged += (s,e) => ...` produces a delegate reference that cannot be retrieved for `-=`.

```csharp
var subs = new EventSubscriptions();
EventHandler<RoutedEventArgs> handler = (s, e) => DoThing();
subs.Track(
    attach: () => button.Click += handler,
    detach: () => button.Click -= handler);
// ...later, on Unloaded:
subs.DetachAll();
```

`Track(attach, detach)` runs `attach` immediately and stores `detach` for later. `DetachAll()` is idempotent — safe to call multiple times. See Quartermaster `AdvancedPanel.axaml.cs` for the canonical usage.

### TextureService

Promoted from Quartermaster in PR #2156. Loads PLT/TGA/DDS textures, renders palette layered textures (PLT) with character colors. LRU-bounded for memory safety:

- `_paletteCache` (capacity 128, ~32 MB ceiling) — raw `PaletteData` per ResRef
- `_renderedTextureCache` (capacity 64, ~256 MB ceiling) — RGBA bytes keyed by ResRef + color indices

`PreferBifTextures` setter invalidates both caches (#1867). Constructed per-MainWindow with `IGameDataService`. Co-located with `ModelPreviewGLControl` so any tool that wants 3D preview gets the same texture pipeline.

### ModelViewController

Pure-math camera + animation pose evaluator. No GL dependency, fully unit-testable. Owns orbit/zoom-at-cursor/pan state and computes per-node poses from MDL animations. Promoted from Quartermaster in PR #2156.

### MdlPartComposer

Generic skeleton+parts → composite `MdlModel` composer. Promoted from Quartermaster `ModelService.LoadPartBasedCreatureModel` in PR #2160 (PR3a of #1908). Two entry points:

```csharp
// Armor / creature body — meshes re-parented onto skeleton bones for animation pose lookup.
// Optional supermodels = wing/tail attachments (#1485).
public MdlModel? Compose(
    string skeletonResRef,
    IReadOnlyList<(string PartType, string ResRef)> parts,
    bool adjustSeams = true,
    IReadOnlyList<(string Tag, string ResRef, float Scale)>? supermodels = null);

// Composite weapons — each part's whole subtree grafted under a synthetic root, no skeleton
public MdlModel? ComposeFlat(
    IReadOnlyList<string> partResRefs,
    string compositeName = "composite");
```

**Composite-weapon part assembly (#2233)** — `ComposeFlat` grafts each part's WHOLE subtree (root dummy included) under the synthetic composite root via `CloneNode`, rather than flattening to bare trimeshes. Composite-weapon parts are authored as dummy root (assembly offset) → mesh at local origin, and Aurora glues b/m/t along the weapon axis using those dummy offsets. The prior flatten re-parented only trimeshes and discarded the dummy nodes, collapsing every part to the composite origin (blades floated off the haft). Unlike the robe graft (`GraftPartSubtree`), `ComposeFlat` keeps the part root itself because here the root dummy IS the alignment offset, not a duplicate of a skeleton root. A per-part try/catch isolates a malformed part (skip + WARN) instead of blanking the whole weapon.

Constructor takes `IGameDataService` (for resource existence checks), a `Func<string, bool, MdlModel?> modelLoader` (so callers can share a model cache — QM passes its existing `ModelService.LoadModel`), and an optional `Func<string, string> boneNameForPart` (defaults to `MdlPartBoneMap.GetBoneNameForPart`).

**Behavior preserved verbatim from the QM extraction:**
- Mesh re-parenting under skeleton bones so animation pose lookup walks the parent chain (#2124)
- Body-part bitmap-field override (the stale-bitmap workaround for body-part MDL files)
- Head/neck/chest seam-overlap nudge (#1557)
- Composite bounds aggregation across all attached meshes via `UpdateCompositeBounds`

**Part-placement correctness (#1735)** — three defects fixed after the QM extraction:
- **World vs mesh-local transform.** `AdjustSeamOverlaps` and `UpdateCompositeBounds` now measure each part with its full world transform (`GetMeshWorldTransform` = parent bone chain × mesh-local, same as the renderer's `ModelViewController.GetWorldTransform`). Parts are reparented under skeleton bones with their own `Position` zeroed, so the world position lives in the bone chain; the prior mesh-local read collapsed every part to the bone origin, misfiring the seam nudge and scattering parts on non-human skeletons.
- **No cache mutation.** `Compose` clones the skeleton bone hierarchy (`CloneNode`) into the composite root and clones each part trimesh (`CloneTrimeshShallow`, sharing the immutable geometry arrays) before attaching. `ModelService` caches and reuses `MdlModel` instances, so the old code — which reparented part meshes onto the cached skeleton's bones and nudged cached part positions — accumulated parts and restacked nudges on every re-render (the "models get worse and worse when toggling races" symptom). Bitmap/Position/Parent are now set on clones only.
- **Height-scaled seam threshold.** `MinSeamOverlap = 0.10f` is tuned for a ~1.9-tall human (`ReferenceBodyHeight`). The effective threshold is `GetSeamThreshold(modelHeight) = modelHeight × (MinSeamOverlap / ReferenceBodyHeight)`, derived from the composite's world-space Z extent, so a tiny human-proportioned creature (Brownie ≈0.45× scale) gets a proportional threshold instead of the full human deficit (which shoved its head into its chest). Each nudge is also capped by the existing overlap so parts already touching are never driven past each other.

**Wing/tail supermodel graft (#1485)** — `GraftSupermodel(composite, resRef, tag, scale, meshPartTypes)`, invoked once per `supermodels` entry:
- Wing/tail MDLs (resolved from `wingmodel.2da` / `tailmodel.2da` `MODEL` column) are standalone supermodels with their own bone hierarchy + meshes, authored at local origin. They attach to the body skeleton's **named connector bone** — `wings` (upper back, under `torso_g`) or `tail` (rear, under `pelvis_g`) — via `FindBoneByName(root, tag)`, falling back to the composite root only if absent. Grafting at the root (the first attempt) placed wings at the model origin = the creature's feet.
- The whole subtree is cloned under the attach bone (preserving internal transforms, like the robe graft); the grafted child root is scaled by the appearance's `WING_TAIL_SCALE`.
- Mesh `Bitmap` is **preserved**, not overridden (the body-part stale-bitmap workaround does NOT apply — wing/tail meshes carry their own correct texture, e.g. `c_dmsucubus`; overriding pointed the renderer at the non-existent model resref → grey wings). `TagSubtreeMeshes` records the part type for seam handling without touching `Bitmap`.
- **Animation merge by name** (`MergeSupermodelAnimationsByName`): wing/tail MDLs ship their own full animation set named to match the body (`cwalkf`, `cidle`, ...), each keyframing the wing/tail's internal bones. The renderer plays ONE active animation and builds a node-name → pose dictionary, so the wing's keyframes must live in the SAME animation tree as the body's. For each source animation: if the composite already has that name, graft the source's `GeometryRoot` children into the existing animation's tree (one playhead drives body + wing in sync); names the body lacks are appended. This is deliberately different from the skeleton supermodel merge (`ModelService.MergeSuperModelAnimations`), which dedups by name and would DROP the wing's `cwalkf`. Wings/tail are loaded with supermodel anims so inheritors (e.g. `c_tail_brs` → supermodel `c_tail_sil`, 0 own anims) still flap.

**Callers:**
- Quartermaster `ModelService.LoadPartBasedCreatureModel` (creature body — race/gender/phenotype prefix + armor overrides + human fallback resolved before the composer call; resolves wing/tail resref + `WING_TAIL_SCALE` and passes them as `supermodels`)
- Relique 3D item preview (PR3b, #2157, in flight) — armor uses `Compose("pmh0", parts)` on a default mannequin; composite weapons use `ComposeFlat([b, m, t])`

**Tests:** `Radoub.UI.Tests/Services/MdlPartComposerTests.cs`, `MdlPartComposerBoneTransformTests.cs` (migrated from QM), `MdlPartComposerBoneParentedSeamTests.cs` (#1735 — world-transform seam/bounds + height-scaled threshold against the production bone-parented node graph; replaced the old `MdlPartComposerSeamOverlapTests` which baked world Z into `mesh.Position` and never exercised that path), `MdlPartComposerCacheMutationTests.cs` (#1735 — repeated composition does not mutate cached models), `MdlPartComposerWingTailTests.cs` (#1485 — bone-attach vs root, scale, bitmap preserve, anim merge by name), `MdlPartNamingTests.cs` (migrated from QM). `MdlPartComposerTests.ComposeFlat_PreservesDummyParentOffsets` (#2233 — each part's mesh world-Z reflects its dummy-root assembly offset after graft).

### MdlPartBoneMap

Static `GetBoneNameForPart(partType)` table that maps the 19 NWN body part types to their `_g`-suffixed skeleton bone names. Examples:

| Part type | Bone name |
|---|---|
| `head` | `head_g` |
| `neck` | `neck_g` |
| `chest` | `torso_g` |
| `robe` | `torso_g` |
| `pelvis` | `pelvis_g` |
| `belt` | `belt_g` |
| `shol` / `shor` | `lshoulder_g` / `rshoulder_g` |
| `bicepl` / `bicepr` | `lbicep_g` / `rbicep_g` |
| `forel` / `forer` | `lforearm_g` / `rforearm_g` |
| `handl` / `handr` | `lhand_g` / `rhand_g` |
| `legl` / `legr` | `lthigh_g` / `rthigh_g` |
| `shinl` / `shinr` | `lshin_g` / `rshin_g` |
| `footl` / `footr` | `lfoot_g` / `rfoot_g` |
| (unknown) | `{partType}_g` (fallback) |

Extracted from QM `ModelService.GetBoneNameForPart` in PR #2160. Pure switch expression; no state.

### MdlPartNaming

Static `BuildBodyPartName(prefix, partType, n)` → `{prefix}_{partType}{n:D3}`. The pure-string formatter for body-part MDL ResRefs (e.g., `pmh0_chest005`). Extracted from QM in PR #2160 alongside the composer.

### ItemModelResolver

Pure logic mapping a `UtiFile` to the MDL ResRefs needed to render its 3D preview. Shipped in PR #2157 (#1908 PR3b). Returned `ItemModelResolution` record:

```csharp
public sealed record ItemModelResolution(
    IReadOnlyList<string> MdlResRefs,
    bool HasArmorParts,        // ModelType == 3
    bool HasColorFields,       // ModelType is 1 or 3
    bool HasModel);
```

Naming conventions follow Aurora Item Format Section 4.1:

| ModelType | Pattern | Source on UTI |
|---|---|---|
| 0 Simple | `{ItemClass}_{NNN}` | `ModelPart1` |
| 1 Layered | `{ItemClass}_{NNN}` | `ModelPart1` |
| 2 Composite | `{ItemClass}_{b\|m\|t}_{NNN}` | `ModelPart1/2/3` (bottom/middle/top) |
| 3 Armor | `{mannequin}_{bodypart}{NNN}` | `ArmorParts` dict (default mannequin = `pmh0`) |

Each candidate ResRef is checked for existence via `IGameDataService.FindResource`; missing files are dropped from the returned list silently. For `ModelType=3` (armor), partial-armor rendering is preserved — if some but not all parts exist, the surviving parts are returned with `HasModel=true`.

**Callers**: Relique `ItemPreviewController` (consumes both the resolver and `MdlPartComposer` to drive the live 3D preview).

**Tests**: `Radoub.UI.Tests/Services/ItemModelResolverTests.cs` — 13 tests covering all 4 ModelTypes, partial-availability, missing MDL files, out-of-range BaseItem, null UTI, empty `ArmorParts` dict.

### PaletteColorService

Loads NWN palette TGA files for color swatch UI (used by the `ColorPickerWindow` and inline swatches in QM and Relique). Cached per-resref.

**Layer-2 palette correctness fix** (PR #2157 #1908): per Aurora item format spec § 2.1.2.4, every "2" color slot reads from the **same** palette file as its matching "1" slot:

| Slot | Palette file |
|---|---|
| Cloth1, Cloth2 | `pal_cloth01.tga` |
| Leather1, Leather2 | `pal_leath01.tga` |
| Metal1, Metal2 | `pal_armor01.tga` |
| Tattoo1, Tattoo2 | `pal_tattoo01.tga` |

There is no `pal_*02.tga` in NWN. The "1"/"2" suffix on color *fields* refers to which PLT layer pixel uses the looked-up color, not to a separate palette file. The matching mapping in `Radoub.Formats.Plt.PltLayers.GetPaletteResRef` was fixed in the same PR. `GetPalette` now logs DEBUG entries on TGA load failure (was silently returning null + gray fallback).

### BaseToolSettingsService

Generic base for the monolithic per-tool settings services (`Quartermaster`, `Manifest`, `Fence`, `Trebuchet`, `Relique`, `Reliquary`). Provides singleton-friendly JSON persistence, `INotifyPropertyChanged`, window geometry, logging, and recent files. Subclasses supply `ToolName`, env-var name, filename, and tool-specific `LoadToolSettings`/`SaveToolSettings` hooks. Parley does **not** use this base — it has a DI-based `SettingsService` with sub-services, but reads/writes the same JSON keys for cross-compatibility.

Shared settings hoisted into the base (sprint #2441):

| Property | Default | Clamp | Notes |
|---|---|---|---|
| `SpellCheckEnabled` | `true` | — | #2390. Spell-check toggle (backed by Radoub.Dictionary). Manifest migrated off its local field; same `"SpellCheckEnabled"` JSON key. |
| `BrowserPanelWidth` | `250` | `[Min,Max]BrowserPanelWidth` (150–500) | #2356. Width of the in-window F4 list panel. Relique + Reliquary migrated off local fields; same `"BrowserPanelWidth"` key. |
| `BrowserPanelVisible` | `true` | — | #2356. Optional visibility companion. |

Clamp/default are `protected virtual` (`Min/Max/DefaultBrowserPanelWidth`, mirroring the existing `Min/DefaultWindowWidth` pattern) so a tool can override the range. Tools with differently-named panels (QM `CreatureBrowserPanelWidth`, Fence's two panels, Manifest `TreePanelWidth`, Parley `DialogBrowserPanelWidth`) keep their own keys for now.

#### Shared test base — `ToolSettingsServiceTestBase<TService>` (#2464)

`Radoub.TestUtilities/Bases/ToolSettingsServiceTestBase.cs` is the test-side counterpart to `BaseToolSettingsService`. It owns the singleton/window-clamp/recent-files/log-retention contract every tool inherited verbatim, so each tool's `SettingsServiceTests` derives from it and keeps **only** its tool-specific cases (panel widths, `ValidationLevel`, recent-modules, etc.). Converted: Quartermaster, Fence, Manifest, Relique, Reliquary (Relique/Reliquary also gained the per-test isolation they previously lacked). The base stays UI-framework-free — the subclass supplies every member accessor as an abstract method (no reflection, no `Radoub.UI` reference). Per-tool minimum window dims override `ExpectedMinWindowWidth/Height` (e.g. Manifest 400/300; others inherit the 600/400 defaults).

**Parley is excluded** (DI-based settings, different isolation). **Trebuchet is excluded** for a different reason: `Trebuchet.Tests` is on **xunit.v3** while the base lives in `Radoub.TestUtilities` (xunit v2), and a v2-attributed base can't be consumed from a v3 runner (`xunit.core` load failure). The repo has a standing **xunit v2/v3 split**: `Radoub.Formats.Tests`, `Radoub.Dictionary.Tests`, and `Trebuchet.Tests` are on v3; everything else is on v2, pinned there by `Avalonia.Headless.XUnit 11.3.17` (v2-only) which drives ~218 `[AvaloniaFact]` tests. Unifying requires an Avalonia 11→12 major upgrade — out of scope for any single sprint. Any future cross-project shared test base is blocked on that.

SafeMode (`--safemode` / `SafeModeService`) was **removed** entirely (#2403, supersedes #2011) — theme and fonts resolve solely from Trebuchet shared settings on startup and focus. `CommandLineParser` no longer carries a `SafeMode` option.

### Palette editor (`Services/Palette/` + `ViewModels/` + `Controls/`, #2476 / #2477)

The ITP palette editor. Milestone 1 (PR #2474) added the `ItpReader`/`ItpWriter` format layer in `Radoub.Formats`; M2 (#2476) the pure FlaUI-free reorg core (below); M3 (#2477) the disk bridge, observable adapter, AXAML control, and the Trebuchet host tab.

A blueprint's category membership lives in two places: the `.itp` tree entry and the blueprint file's own `PaletteID` byte. **The `PaletteID` is authoritative for placement** (#2477); the `.itp` tree supplies category structure and names. A category move/delete can touch many blueprints at once — so the save unit is the `.itp` plus every touched blueprint, committed atomically.

| Type | Role |
|---|---|
| `IBlueprintPaletteStore` / `LooseFileBlueprintStore` | Staging seam for the blueprint half of the dual write — get/set `PaletteID` by ResRef, enumerate the pool, `BuildBlueprintWrites` (only changed blueprints). `LooseFileBlueprintStore` (M3) captures each blueprint's original PaletteID and exposes `GetFilePath` for the lock check. |
| `BlueprintFileGateway` / `IBlueprintFileGateway` | M3 format dispatch — reads/rewrites the PaletteID byte across UTI/UTC/UTP/UTM. The only palette class that touches the concrete blueprint formats. A blueprint write is read-disk → set PaletteID → write-whole-file (round-trip preserves all other fields). |
| `PaletteReorgMutator` | Pure static reorg ops on the in-memory `ItpFile` tree: `MoveBlueprint` (dual write), `MoveCategory` (cycle guard + ID preservation), `AddCategory` (ID retirement / always-advance allocator), `RenameCategory`, `RemoveCategory` (reparent-never-orphan: blueprints → Uncategorized, child categories → deleted node's parent), `ReorderWithin`, and `Classify` (places by `PaletteID` → matching category `Id`, else Uncategorized; stale tree listings ignored — no "drift"). |
| `PaletteEditorLoader` / `PaletteContext` | M3 disk bridge: load module folder + `PaletteResourceType` → ready `PaletteContext` (working `ItpFile`, store, `PaletteEditorViewModel`, `UndoRedoManager`). Loader seeds `NextUseableId` from the `*palstd` skeleton and matches the blueprint extension **case-insensitively** (a glob is case-sensitive on Linux — #2477). `PaletteContext.BuildWriteSet` reconciles the tree to PaletteIDs, then emits the `.itp` write (structural round-trip validate) + changed-blueprint writes. |
| `PaletteSaveTransaction` | Atomic N-file commit: produce + validate (re-read guard) + stage every write to `*.tmp`, then replace each original with per-file `.bak` rollback. Any failure at any stage aborts the whole commit. |
| `PaletteNodeViewModel` / `PaletteEditorHostViewModel` | M3 bindable layer. The adapter mirrors the tree (category structure), places blueprint leaves by PaletteID, and exposes a `FullPath` (root-to-here name chain, " › " separator, set via `AddChild` `Parent` back-refs) for the disambiguation tooltip (#2488). The host VM owns one `PaletteContext` per type (full teardown on switch), **saves on every reorg** (no dirty/Save button), reloads from disk on a failed commit, and **checks the cross-tool `FileSessionLockService` before a move** — refusing (theme-warning banner) if the blueprint is open in another tool. Every reorg now routes through `ExecuteReorg(IUndoableCommand)` → push to the context `UndoManager` → commit; `Undo()`/`Redo()` are guarded on `CanUndo`/`CanRedo` (no empty-stack disk write) and re-apply the **same** cross-tool lock check before reverting a blueprint move (the revert is a real file write — #2484 review). |

Semantics enforced as pre/postconditions (each unit-tested): category `Id`s never renumber on move/reorder and are retired (never recycled) on delete; the cycle guard rejects nesting a category into itself or a descendant; "Uncategorized" is a view projection only, never written to the `.itp`.

E2 (#2562) made every reorg gesture undoable: `PaletteReorgCommands.cs` adds inverse `IUndoableCommand`s — `PaletteMoveBlueprintCommand` (PaletteID stage/restore; exposes `ResRef` for the host lock guard), `PaletteRenameCategoryCommand`, `PaletteAddCategoryCommand` (Redo re-inserts the same node instance so the id never reallocates), `PaletteMoveCategoryCommand` — each mirroring `PaletteDeleteCategoryCommand`'s snapshot/restore + mutate-refresh-rollback. `Ctrl+Z`/`Ctrl+Y` (and `Ctrl+Shift+Z`) are wired in `PaletteEditorControl` (tunneled `KeyDown`, requires Ctrl **without** Alt so AltGr chords don't false-fire). Double-click a blueprint leaf raises `BlueprintActivated(resRef)`; the Trebuchet host resolves file + tool via `PaletteToolDispatch` and launches it (no launch logic in Radoub.UI) — #2485.

Still deferred: category add/rename/delete **buttons** (#2486 → #2565, needs a TLK-name decision; the VM ops + inverse commands already exist). Cleanup follow-up #2568 (dedup `LocateChild`/`ChildListOf`, orphaned VM ops, bare-catch logging).

Cross-platform lesson (#2477): a directory-glob like `Directory.EnumerateFiles(dir, "*.uti")` is case-insensitive on Windows but case-SENSITIVE on Linux, so an `ACID.UTI` file was missed on Linux CI while passing locally — match the extension yourself with `OrdinalIgnoreCase`.

---

## Interfaces

### IColumnSettings

Implement to persist column widths between sessions.

```csharp
public interface IColumnSettings
{
    double? GetColumnWidth(string contextKey, string columnKey);
    void SetColumnWidth(string contextKey, string columnKey, double width);
    void Save();
}
```

### IFilterSettings

Implement to persist filter state between sessions.

```csharp
public interface IFilterSettings
{
    FilterState? GetFilterState(string contextKey);
    void SetFilterState(string contextKey, FilterState state);
    void Save();
}
```

---

## Integration Example

Complete example wiring ItemFilterPanel to ItemListView:

```csharp
// ViewModel
public class InventoryViewModel : ViewModelBase
{
    public ObservableCollection<ItemViewModel> AllItems { get; } = new();
    public IGameDataService GameDataService { get; }
    public IColumnSettings ColumnSettings => SettingsService.Instance;
    public IFilterSettings FilterSettings => SettingsService.Instance;

    private readonly ItemViewModelFactory _factory;

    public InventoryViewModel(IGameDataService gameDataService)
    {
        GameDataService = gameDataService;
        _factory = new ItemViewModelFactory(gameDataService);
    }

    public void LoadItems(IEnumerable<InventoryItem> items)
    {
        AllItems.Clear();
        foreach (var item in items)
        {
            var data = FindItemData(item.InventoryRes);
            var vm = _factory.CreateFromResRef(item.InventoryRes, data, isStandard: false);
            AllItems.Add(vm);
        }
    }
}
```

```xml
<!-- View -->
<DockPanel>
    <radoub:ItemFilterPanel
        x:Name="FilterPanel"
        DockPanel.Dock="Top"
        Items="{Binding AllItems}"
        GameDataService="{Binding GameDataService}"
        FilterSettings="{Binding FilterSettings}"
        ContextKey="Backpack" />

    <radoub:ItemListView
        Items="{Binding #FilterPanel.FilteredItems}"
        ColumnSettings="{Binding ColumnSettings}"
        ContextKey="Backpack"
        SelectionChanged="OnSelectionChanged" />
</DockPanel>
```

---

## FileBrowserPanelBase

Base reusable control for embedding collapsible file browser panels into tool main windows. Uses the Template Method pattern — derived classes override specific methods while the base handles common UI flow.

### Interface

`IFileBrowserPanel` standardizes the contract for all browser panels.

### Host App.axaml Requirement

Because `FileBrowserPanelBase` uses an Avalonia `DataGrid` (since #2198), every tool that embeds the panel **must** include the Avalonia DataGrid Fluent theme in its `App.axaml` `<Application.Styles>` block:

```xml
<StyleInclude Source="avares://Avalonia.Controls.DataGrid/Themes/Fluent.xaml"/>
```

Without this `StyleInclude`, the DataGrid measures to zero and the panel renders blank (no headers, no rows) even when `_filteredEntries` is fully populated. This regression was caught in Parley by #2210 (App.axaml was the only tool's App.axaml missing the include after #2198 landed).

For new tools, also add a matching font Style so DataGrid text follows the global font setting:

```xml
<Style Selector="DataGrid">
    <Setter Property="FontSize" Value="{DynamicResource GlobalFontSize}"/>
    <Setter Property="FontFamily" Value="{DynamicResource GlobalFontFamily}"/>
</Style>
```

Tool coverage (as of 2026-05-24): Parley ✅ (since #2210), Fence ✅, Relique ✅, Quartermaster ✅, Trebuchet ✅. Manifest does not currently embed a DataGrid, so the include is not required there yet — add it when/if Manifest adopts the file browser panel.

### Key Features

- Search filtering with sort-mode-aware watermark text (#2198)
- **DataGrid** with 4 sortable columns: ResRef, Name, Tag, Source (#2198 — was ListBox before)
- Click column header to sort by that field; module-first tier preserved by intercepting the `Sorting` event and cancelling DataGrid's built-in sort
- Single-click select, double-click open
- Right-click selects the row under the pointer before the context menu opens (#2106) — `ContextRequested` walks the visual tree to the `DataGridRow` and selects its `DataContext`. Without this, context-menu Opening handlers see `SelectedItem == null` and Copy-to-Module hides itself
- Count label showing file statistics (module + HAK totals)
- Collapse/expand with visual toggle (F4 shortcut)
- Context menu with **Copy / Rename / Delete** support (disabled for HAK/vault entries), see [Copy + Rename Context Menu](#copy--rename-context-menu-2320)
- Async file loading with progress states
- Background metadata indexing populates Tag/DisplayLabel via `IndexMetadataAsync` hook (#2198)

### Virtual Methods

| Method | Purpose |
|--------|---------|
| `LoadFilesFromModuleAsync()` | Base scans for files matching extension |
| `LoadAdditionalFilesAsync()` | Override for HAK/vault resources |
| `ApplyCustomFilters()` | Tool-specific filtering logic |
| `FormatCountLabel()` | Customizable count display |
| `SupportsCopyToModule()` | Return true to enable Copy-to-Module context menu |
| `SupportsTagNameRename()` | Return false for formats without Tag/LocName (Parley DLG) |
| `IsArchiveEntry()` | Which rows (BIF/HAK) qualify for Copy-to-Module |
| `ExtractArchiveBytesAsync()` | Pull raw bytes from BIF/HAK source |
| `ReadSourceMetadataAsync()` | Pre-fill Tag/Name fields in the copy dialog |
| `ApplyCopyCustomizationsAsync()` | Mutate GFF bytes with new ResRef/Tag/Name before write |
| `IndexMetadataAsync(entries, ct)` | Populate `FileBrowserEntry.DisplayLabel` + `Tag` in background (#2198) |
| `RefreshEntryMetadataAsync(entry)` | Re-read metadata for one entry after save (#2198, host wire-up #2199) |
| `FindEntryByFilePath(filePath)` | Locate a row by full file path (case-insensitive) for save-flow refresh (#2199) |
| `RemoveEntryByFilePath(filePath)` | Drop a row by full file path and re-apply the filter. Used by host rename flows so the stale pre-rename row stops pointing at a path that no longer exists (#2285). Returns `true` when an entry was found and removed. |
| `SupportedSortModes` | Restrict sort modes; default all three. `DialogBrowserPanel` returns `[ResRef]` (#2198) |
| `FileCopied` / `FileRenamed` events | Raised after the base copies/renames a (non-open) module file + refreshes; host updates status bar (#2320) |
| `FileRenameRequested` event | Raised for renaming the currently-open file; carries validated `oldPath`/`newPath`; host runs its lock-aware rename (#2320) |

### Sort + Search by Name/Tag (#2198, epic #2186)

Originally requested by Toblerone on Discord (2026-05-22) to help find resources in modules with inconsistent ResRef naming.

**`BrowserSortMode` enum**: `ResRef | Name | Tag`. Controls which `FileBrowserEntry` field the search box queries and which DataGrid column drives sort order.

**`FileBrowserEntry` additions**:

| Field | Purpose | Source |
|-------|---------|--------|
| `DisplayLabel` | Localized name (e.g., UTI.LocalizedName.GetDefault()) | Populated by `IndexMetadataAsync` |
| `Tag` | Script tag (e.g., UTI.Tag) | Populated by `IndexMetadataAsync` |
| `MetadataLoaded` | True once indexing attempted | Prevents redundant re-indexing |

**`BrowserSortLogic.FilterAndSort(entries, searchText, mode, [direction])`** — pure-logic test seam in `Radoub.UI.Controls`. Returns the filtered+sorted list. Module-first tier always preserved (`OrderBy(IsFromHak)` precedes the active sort key). Null `DisplayLabel`/`Tag` values sort to bottom of their tier in Name/Tag modes regardless of direction. The 4-arg overload takes a `BrowserSortDirection` (Ascending/Descending); the 3-arg overload defaults to Ascending for back-compat. 20 unit tests in `BrowserSortLogicTests.cs`.

**Direction toggle (#2200)**: column-header re-click flips direction; switching columns resets to Ascending (`SortMode` setter resets `_sortDirection`). Avalonia `DataGridColumn` doesn't expose a settable `SortDirection` (WPF-only API), so `SyncColumnSortIndicators` is a no-op stub — the visible row order reflects state correctly but the arrow indicator stays where the DataGrid bookkeeping places it.

**Indexing flow**:

```mermaid
sequenceDiagram
    participant U as User
    participant P as Panel
    participant L as LoadFilesAsync
    participant I as IndexMetadataAsync
    participant F as ApplyFilter

    U->>P: Set ModulePath
    P->>P: CancelIndexing (cancel prior CTS)
    P->>L: Load entries (ResRef only, fast)
    L-->>P: _allEntries
    P->>F: Apply current filter, render rows
    P->>I: KickoffIndexing (new CTS, Task.Run)
    Note over I: Background — yields every 50 entries
    I-->>P: Populates DisplayLabel + Tag on each entry
    I->>F: ApplyFilter on UI thread when done
    F-->>U: Rows re-render with fresh Name/Tag
```

**Cancellation**: `_indexingCts` is recreated on every `ModulePath` change. The token is honored between entries and inside any tool-specific batched I/O. `KickoffIndexing` is also called after `MergeAdditionalEntries` (HAK/BIF toggle), so newly added entries get indexed without re-running the whole pass.

The base class also overrides `OnDetachedFromVisualTree` to call `CancelIndexing()` (#2262). Host detach during indexing previously orphaned both the `CancellationTokenSource` and the running `Task` until the next `ModulePath` setter. Subclasses must **not** add their own detach handler for `_indexingCts`, must not re-cancel in `Unloaded`, and must not hold a reference to the CTS — if a subclass needs to cancel its own background work, it owns a separate CTS.

**HAK index cache thread-safety (#2262)**: Each derived browser panel (`ItemBrowserPanel`, `StoreBrowserPanel`, `CreatureBrowserPanel`, `DialogBrowserPanel`) holds a `private static readonly ConcurrentDictionary<string, *HakCacheEntry> _hakCache` that persists across panel instances. `ConcurrentDictionary` (not plain `Dictionary`) is required so multi-window tools and Trebuchet preview + main tool combinations can safely race on `Task.Run`-scheduled HAK scans. `HakScriptScanner._hakCache` follows the same pattern; eviction uses `TryRemove` to avoid races at the `MaxCacheEntries` boundary.

**HAK overlap dedup (#2262)**: Older code inside each panel's `ScanHakForXxx` had a redundant inner `foreach`-skip checking the per-panel `_hakItems` / `_hakStores` / `_hakEntries` / `_hakDialogs` list. That inner skip dropped valid HAK overrides when `LoadHakItemsAsync` ran after module entries were added. The inner skip was removed; the base-class `MergeAdditionalEntries` → `MergeEntries` (case-insensitive Name dedup against `_allEntries`) handles dedup at merge time with the correct first-wins semantics.

**Watermark**: SearchBox watermark switches by active sort mode ("Search by resref...", "Search by name...", "Search by tag...").

**Hidden columns**: `SupportedSortModes` controls column visibility. Parley `DialogBrowserPanel` returns `[ResRef]` and the Name + Tag columns are hidden — DLG has no Tag/LocName equivalents.

### Save-Flow Row Refresh (#2199)

After a host tool (Relique etc.) saves a file, the corresponding browser row should reflect new Tag/Name without a full reindex. Wire-up uses two seams in `Radoub.UI.Controls`:

| Component | Purpose |
|-----------|---------|
| `IBrowserRowRefresher` | Interface — host-tool-facing hook (`Task RefreshRowAsync(string filePath)`) |
| `BrowserSaveNotifier.NotifyAsync(refresher, filePath)` | Null-safe static helper. Returns `Task.CompletedTask` on null refresher or null/empty path |
| `FileBrowserPanelBase.FindEntryByFilePath(filePath)` | Locate row by full path (case-insensitive); skips HAK/BIF rows (null `FilePath`) |
| `ItemBrowserPanel.RefreshEntryFromDiskAsync(entry)` | Pure-static disk-read helper — parses UTI bytes, updates `entry.Tag` + `entry.DisplayLabel` |
| `ItemBrowserPanel.RefreshRowAsync(filePath)` | `IBrowserRowRefresher` implementation — composes `FindEntryByFilePath` + `RefreshEntryFromDiskAsync` |

**Host wire-up** (Relique pattern):

```csharp
// In SaveCurrentFileAsync, after a successful write:
_ = BrowserSaveNotifier.NotifyAsync(ItemBrowserPanel, _currentFilePath);
```

Fire-and-forget — save flow does not block on UI refresh. `BrowserSaveNotifier` swallows null/empty inputs so failed saves and pre-init calls are safe.

**Regression guard**: the seam is named, single-purpose, and grep-able. `BrowserSaveNotifierTests` exercises the contract with a fake `IBrowserRowRefresher` so future refactors that drop the call site have a test surface to fail against. End-to-end `NotifyAsync_DrivesRefreshThroughFakeRefresher_FullPath` writes a UTI, rewrites it, calls `NotifyAsync`, asserts the entry reflects the new bytes.

**Per-tool implementation status**:

| Tool | Implements `IBrowserRowRefresher`? | Wired into save flow? |
|------|-----------------------------------|-----------------------|
| Relique `ItemBrowserPanel` | Yes (#2199) | Yes (`SaveCurrentFileAsync`) |
| Fence `StoreBrowserPanel` | Yes (#2200) | Yes (`SaveFile`) |
| Quartermaster `CreatureBrowserPanel` | Yes (#2201) | Yes (`SaveFile`) |
| Parley `DialogBrowserPanel` | N/A — DLG has no Tag/LocName | — |

### Rename-Flow Row Removal (#2285)

`RemoveEntryByFilePath(string)` is the rename-flow counterpart to the save-flow `RefreshRowAsync`. Save-flow updates an existing row's Tag/Name; rename moves the file on disk so the old `FilePath` no longer resolves and `RefreshRowAsync` against the new path can't find the entry. Host tools call `RemoveEntryByFilePath(oldFilePath)` before triggering `RefreshAsync` so the stale row is dropped and the new file appears via the normal indexing pass.

**Host wire-up** (Quartermaster rename pattern):

```csharp
var oldFilePath = _currentFilePath;
File.Move(oldFilePath, newFilePath);
_currentFilePath = newFilePath;
await SaveFile();

if (creatureBrowserPanel != null)
{
    creatureBrowserPanel.RemoveEntryByFilePath(oldFilePath);
    await creatureBrowserPanel.RefreshAsync();
}
```

**Test seam**: `internal static bool RemoveEntryByFilePath(List<FileBrowserEntry>, string)` mirrors the `FindEntryByFilePath` static overload. 5 tests in `FileBrowserPanelLookupTests` cover exact, case-insensitive, no-match, null/empty, and HAK/BIF isolation (HAK rows share names with module entries but have null `FilePath`; the remove must not collapse a HAK row when handed a module path).

### Copy + Rename Context Menu (#2320)

The shared context menu offers **Copy / Rename / Delete** (previously Delete only), so every embedding tool gains Copy + Rename at once. Originally user-requested. All three items disable for HAK/BIF rows (no `FilePath`).

**Split of responsibility** — the base owns everything that is tool-agnostic; only the lock + editor-state mechanics stay in the host:

| Action | Where it runs | Why |
|--------|---------------|-----|
| Copy (any module file) | **Base** — `File.Copy` + `RefreshAsync` + `FileCopied` event | Read-only on source; no lock, no editor state |
| Rename of a **not-open** file | **Base** — `File.Move` + `RemoveEntryByFilePath` + `RefreshAsync` + `FileRenamed` event | No session lock, no in-memory ResRef involved |
| Rename of the **currently-open** file | **Host** — via `FileRenameRequested(entry, oldPath, newPath)` | Open file holds the host's `FileSessionLockService` lock + an in-memory ResRef the panel can't see |

The base detects the open-file case by comparing the row's `FilePath` against `CurrentFilePath` (the `IFileBrowserPanel` property the host already sets on load). It prompts + validates the new name **first** (so both paths share identical validation), then either does the move itself or hands the validated `oldPath`/`newPath` to the host. Because single-clicking a row to reach the context menu also opens that file in every tool, the open-file branch is the common one.

**Name prompt + validation**: both actions reuse `RenameDialog.ShowAsync(owner, currentName, dir, ext, actionLabel, allowUnchanged)`. Copy passes `actionLabel: "Copy"` + `allowUnchanged: true` (a same-stem copy is only blocked by the duplicate-file check, not the no-op guard); Rename passes `"Rename"` + `false` (same stem is a rejected no-op).

**`FileBrowserOperations`** (`Radoub.UI.Services`) — pure-logic decision layer, the testable seam:

| Method | Returns |
|--------|---------|
| `ResolveCopyDestination(sourcePath, newResRef, ext)` | `FileBrowserPathResult` (valid + dest path, or invalid + message) — same-dir copy |
| `ResolveRenameDestination(sourcePath, newResRef, ext)` | Same, plus rejects no-op (same stem) and re-checks directory containment |

Both validate the ResRef via `AuroraFilenameValidator` and resolve the destination with `Path.GetFullPath(Path.Combine(dir, resref+ext))`, then re-verify the result stays inside the source directory (defense-in-depth against a future validator change opening a traversal hole). 10 tests in `FileBrowserOperationsTests`. **Path-test portability**: tests root paths at `Path.GetTempPath()` and compute expectations with the same `Path.GetFullPath` the SUT uses — a bare `Path.Combine("C:", ...)` is *relative* on Linux, so literal-string asserts fail on the ubuntu CI runner.

**Events** (`FileBrowserPanelBase`):

| Event | Raised when | Host reaction |
|-------|-------------|---------------|
| `FileCopied(sourcePath, newPath)` | After base copies + refreshes | Status bar only |
| `FileRenamed(oldPath, newPath)` | After base renames a non-open file + refreshes | Status bar only |
| `FileRenameRequested(entry, oldPath, newPath)` | User renamed the open file; name already validated | Lock-aware save → release lock → move → re-save/reload (reacquire lock + sync ResRef) → refresh |

**Per-tool open-file rename**: every tool implements a `RenameOpenFileAsync(oldPath, newPath)` handler. Relique and Parley reload via their existing open method (`OpenFileAsync` / `LoadDialogAsync`, which reacquire the lock). Fence and Quartermaster rename **in place** (update `_currentFilePath` + ResRef field + re-save, no reload) — QM specifically avoids `LoadFile` here because it re-parses the UTC and rebuilds every panel (appearance/feats/spells), which caused a visible post-dialog lag. Parley's DLG has no internal ResRef field, so its handler is just save → release lock → move → reload.

### Copy-to-Module Flow

Promoted from `StoreBrowserPanel` to the base in sprint #2065. Right-click any BIF/HAK entry to open `CopyToModuleDialog`, edit ResRef/Tag/Name (or ResRef-only for DLG), and write a new file into the module. Shared `ExtractFromHak` helper handles ERF extraction for all panels. `FileCopiedToModule` event fires on success — tools subscribe to update their status bars.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Panel (base)
    participant D as CopyToModuleDialog
    participant R as Tool Reader/Writer
    U->>P: Right-click BIF/HAK entry
    P->>P: ExtractArchiveBytesAsync()
    P->>R: ReadSourceMetadataAsync()
    R-->>P: (tag, name)
    P->>D: ShowAsync(currentResRef, tag, name)
    U->>D: Edit fields, click Copy
    D-->>P: CopyToModuleResult
    P->>R: ApplyCopyCustomizationsAsync()
    R-->>P: modified bytes
    P->>P: Write to moduleDir/{newResRef}{ext}
    P->>U: FileCopiedToModule event → status bar
    P->>P: RefreshAsync()
```

### Tool-Specific Implementations

| Panel | Tool | Extension | Copy-to-Module | Extra Features |
|-------|------|-----------|---------------|----------------|
| `DialogBrowserPanel` | Parley | `.dlg` | HAK → ResRef-only rename (DLG has no Tag/LocName) | HAK scanning with static cache |
| `StoreBrowserPanel` | Fence | `.utm` | BIF+HAK → ResRef/Tag/LocName via UtmReader/Writer | HAK scanning with static cache |
| `CreatureBrowserPanel` | Quartermaster | `.utc` (+ `.bic`) | BIF+HAK → TemplateResRef/Tag/FirstName via UtcReader/Writer | BIC/UTC distinction, vault support (local/server/DM); **`IndexMetadataAsync` override** (#2201) populates Tag + FirstName/LastName via a GFF-direct read helper that accepts both UTC and BIC file types (UtcReader/BicReader would otherwise reject the wrong header) with an optional `PaletteCache : ISharedPaletteCacheService` cache-hit shortcut for warmed BIF/HAK entries. Module + vault rows always GFF-read; ServerVault rows skip the cache (disambiguated `entry.Name = "{resref} ({playerName})"` does not match a ResRef-keyed cache and there is no shared-cache benefit for per-user vault BICs). |
| `ItemBrowserPanel` | Relique | `.uti` | BIF+HAK → TemplateResRef/Tag/LocalizedName via UtiReader/Writer (#2106) | Module/HAK/Base Game checkboxes; HAK scanning via `ModuleHakResolver.ResolveModuleHakPaths(ModulePath, RadoubSettings.GetAllHakSearchPaths())` (#2261 — was previously scanning every HAK in module + NWN/hak folders, asymmetric with Store/Creature panels; CEP/PRC users saw slow cold starts and items the module could not actually use); BIF scanning via `IGameDataService.ListResources(ResourceTypes.Uti).Where(Source==Bif)`; static `IsItemArchiveEntry` and `ExtractItemArchiveBytes` exposed publicly so consumer tools can route archive previews into a read-only editor (Relique uses these for the `🔒 Read-Only` preview path); **`IndexMetadataAsync` override** populates Tag + LocalizedName via existing `ReadSourceMetadataAsync` (#2198) with an optional `PaletteCache : ISharedPaletteCacheService` cache-hit shortcut for warmed BIF/HAK entries |

### CopyToModuleDialog

Shared Avalonia dialog in `Radoub.UI.Views`. Configurable via `showTagAndName` — Parley passes `false` to hide Tag/Name rows. Validation delegated to `CopyToModuleValidator` (pure logic, fully unit-tested): Aurora filename rules, 32-char Tag limit, duplicate-file detection against the module directory. Returns `CopyToModuleResult` record with `NewResRef`, `NewTag?`, `NewName?`.

---

## ScriptBrowserWindow

Shared script discovery and assignment window used by Parley, Fence, and other tools. Each tool provides context via `IScriptBrowserContext`.

### IScriptBrowserContext

| Property/Method | Purpose |
|-----------------|---------|
| `CurrentFileDirectory` | Primary script search location |
| `NeverwinterNightsPath` | Game installation path for HAK/BIF lookup |
| `ExternalEditorPath` | External script editor path |
| `GameResourcesAvailable` | Flag for built-in script availability |
| `ListBuiltInScripts()` | Returns BIF-based scripts |
| `FindBuiltInResource()` | Extracts resource from BIF |

### Supporting Services

- `HakScriptScanner` — LRU cached HAK scanning (max 64 entries, metadata-only for performance)
- `ScriptPreviewLoader` — Three-path priority: HAK extraction → filesystem → built-in game files

---

## SaveBlueprintWindow

In-app blueprint Save / Save As dialog (#2515). Replaces `StorageProvider.SaveFilePickerAsync` in every blueprint tool: the OS picker opened at its own last-used location and wrote blueprints outside the module, where the game cannot resolve them. Renders identically on Windows and Linux.

Modal (resource-selection carve-out — nothing to do until the user picks a path or cancels). Structurally mirrors `StoreBrowserWindow`: custom title bar, location row with Browse/reset, filter box, list.

### Inputs and result

`SaveBlueprintOptions` (record, `Radoub.UI.Services`):

| Member | Purpose |
|--------|---------|
| `Title` | Window title, e.g. `"Save Store As — Fence"` |
| `Extensions` | `IReadOnlyList<string>`; first is default. One → fixed label, more → extension selector |
| `DefaultResRef` | Seeds the File name box |
| `Context` | `IScriptBrowserContext?`; supplies the module directory via `CurrentFileDirectory` |
| `DefaultDirectoryByExtension` | Optional per-extension default dir; case-insensitive lookup |

`SaveBlueprintResult(Path, Extension)` — null on cancel. `Extension` carries no leading dot.

### Directory precedence

`_overridePath` (Browse) → per-extension default → `Context.CurrentFileDirectory` → null. Resolved through the pure `SaveBlueprintPathResolver.ResolveDirectory`; the window never inlines the fallback chain. Changing the extension re-resolves the location, re-scans the file list, and re-validates.

A tool's `IScriptBrowserContext` must fall back to `RadoubSettings.Instance.CurrentModulePath` so a brand-new unsaved blueprint still defaults to the module. Relique gained `ReliqueScriptBrowserContext` for this (it has no script browser — only `CurrentFileDirectory` is consumed).

### SaveBlueprintPathResolver

Pure static; no Avalonia dependency, unit-tested independently of the window.

| Method | Behavior |
|--------|----------|
| `IsValidAuroraFilename` | `^[A-Za-z0-9_]{1,16}$` — Aurora 16-char + charset limit |
| `ComposePath` | `directory` + `resRef` + `extension` |
| `WouldOverwrite` | `File.Exists` on the resolved path |
| `ResolveDirectory` | Precedence chain above (2-arg overload delegates with no per-ext dir) |

Save is disabled while the filename is invalid or no directory resolves. Overwrite is confirmed via `DialogHelper.ShowOkCancelAsync` (destructive-action modal carve-out).

### Consumer contract

The dialog resolves a path only — it does not write. Tool-specific post-save logic stays in the caller's own save method: ResRef-from-filename, atomic write, browser refresh, format conversion. Quartermaster passes `["utc","bic"]` with per-extension defaults (`utc` → module, `bic` → localvault) and drives its existing Aurora/BIC validation and UTC↔BIC conversion off `Result.Extension`.

Out of scope: non-blueprint exports (character sheets, script/text exports, settings) stay on the native picker.

---

## PortraitBrowserWindow

Shared portrait picker with race/gender/search filtering and a preview pane (#2291, extracted from Quartermaster). Each tool supplies data via `IPortraitBrowserContext`; the window has no `IGameDataService`/`ItemIconService` dependency of its own.

Construct via the static factory and read `SelectedPortraitId` (ushort?) after `ShowDialog`:

```csharp
var ctx = new MyToolPortraitBrowserContext(gameData, itemIcons);
var window = PortraitBrowserWindow.Create(ctx);
window.SetInitialFilters(raceId, gender);   // optional pre-filter
var id = await window.ShowDialog<ushort?>(parent);
```

### IPortraitBrowserContext

| Property/Method | Purpose |
|-----------------|---------|
| `CurrentFileDirectory` | Local portrait lookup directory |
| `NeverwinterNightsPath` | Game install path for override/BIF lookup |
| `GameResourcesAvailable` | Flag for portrait availability |
| `ListPortraits()` | Returns `PortraitEntry` list (Id, ResRef, Race, Sex) |
| `GetPortraitBitmap(resRef)` | Loads a portrait image (may be slow — see below) |
| `GetRaceName(raceId)` | Localized race name for the filter combo |

### Thumbnail loading

Thumbnails decode off the UI thread (`Task.Run` + dispatcher post), so the dialog opens instantly even with hundreds of portraits — decoding inline in the constructor previously blocked on open. A generation token cancels in-flight loads when filters change, so stale bitmaps never land on recycled list images.

### Context implementation notes

`ListPortraits()` is the tool's responsibility and must skip 2DA padding rows. Treat any blank/whitespace or all-asterisk `BaseResRef` as empty — not just exact `****` — since custom/CEP `portraits.2da` content pads with shorter runs like `***` (#2291). Quartermaster's `QuartermasterPortraitBrowserContext.IsEmptyCell` is the reference.

---

## TokenTextBlock

Renders NWN color tokens (`<c###>`) as colored inline text. Used by Parley and Manifest for token preview.

---

## TokenInsertionWindow

2-tab window for inserting NWN tokens into text fields (#1817).

**Tab 1 — Standard Tokens**: Name tokens (`<FirstName>`, `<LastName>`, `<FullName>`), Gender tokens (`<he/she>`, `<him/her>`, etc.), Character tokens (`<CUSTOM0>`–`<CUSTOM19>`).

**Tab 2 — Custom/Colors**: Color token builder for `<c###>` sequences.

**Quick Slots**: 3 configurable quick-access token slots. Persisted in `~/Radoub/quick-tokens.json` via `QuickTokenService`.

**Integration**: Still callable from tool code, but `TokenInsertionHelper.OpenTokenWindow()` no longer routes here. After #2075 the shared helper opens `TokenSelectorWindow` (4 tabs: Standard / Highlight / Custom Tokens / Custom Colors) so user-defined entries from `~/Radoub/custom-tokens.json` appear in the picker. `TokenInsertionWindow` is kept for older direct callers (and as a reference for the 2-tab layout) but is not the default any longer.

### SpellCheckTextBox.ContextMenuExtras

`Action<ContextMenu>?` property on `SpellCheckTextBox` that allows tools to extend the right-click context menu. Used by `TokenContextMenu` to inject an "Insert Token" submenu with Name/Gender/Character sub-submenus, quick slots, and "All Tokens..." entry.

---

## Services

### ThemeManager

Centralized theme system supporting cross-tool consistency.

**Discovery order**:
1. Official themes (app-shipped)
2. Radoub shared themes (`~/.Radoub/Themes/`)

**Theme catalog caching** (#2006): `ThemeCatalogCache` uses a single consolidated cache at `~/Radoub/Themes/ThemeCatalog.json` (previously per-tool at `~/Radoub/{ToolName}/ThemeCatalog.json`). Invalidates when directory timestamps change.

**Theme manifest** (JSON):
- `base_theme`: Light or Dark
- `accessibility`: type (standard/colorblind/nightmare), condition (deuteranopia/protanopia/tritanopia)
- `colors`: 30+ semantic color properties (background, sidebar, accent, error, warning, success, etc.)
- `fonts`: primary, monospace, size, weight
- `spacing`: control padding, margins, tree indent

**Resource tiers**:
1. **Tier 1**: Avalonia SystemColor primitives — Fluent derives control-state brushes automatically
2. **Tier 1B**: SystemControl*Brush overrides — explicitly set because Fluent doesn't re-derive on same-variant swaps
3. **Tier 2**: Custom Theme* resources — `{DynamicResource ThemeXxx}` in AXAML, generated via reflection from ThemeColors

**Available themes**: Dark, Light, Fluent Light, VS Code Dark, Deuteranopia, Protanopia, Tritanopia, Sea Sick (8 total)

**Theme unification** (#2006):

Themes always come from Trebuchet via `RadoubSettings`. Per-tool theme overrides have been removed.

- `ThemeManager.ApplySharedTheme()` — re-discovers the catalog (`RefreshThemeCatalog` → `DiscoverThemes`), then reads `RadoubSettings.SharedThemeId` via `GetEffectiveThemeId()` and applies it. Replaces the old `ApplyEffectiveTheme(themeId, useSharedTheme?)` API
- `ThemeManager.IsUsingSharedTheme` removed
- Tools call `ApplySharedTheme()` on window activation to pick up theme changes made in Trebuchet
- **Edited-theme refresh** (#2300): `ApplySharedTheme()` now calls `RefreshThemeCatalog()` first, so a tool running since before Trebuchet *edited* an existing theme JSON re-discovers it on focus instead of keeping the stale cached `ThemeManifest`. The catalog cache's mtime check makes this a cheap no-op when nothing changed (only a directory-timestamp delta triggers a rescan).
- `BaseToolSettingsService` no longer exposes `FontSize`, `FontFamily`, `CurrentThemeId`, or `UseSharedTheme` — these are now in `RadoubSettings` as `SharedFontSize`, `SharedFontFamily`, `SharedThemeId`

**Font-size precedence** (#2152): every bundled theme JSON hardcodes `fonts.size` (14), which would otherwise overwrite the user's global slider on each theme apply. `ThemeManager.ApplyFonts` resolves the effective size through the pure static `ThemeManager.ResolveEffectiveFontSize(fonts, sharedFontSize)` — `SharedFontSize` wins whenever set (>0); the theme's `fonts.size` is only a fallback. So the Trebuchet slider always overrides per-theme size. Tests: `ThemeFontSizeResolutionTests`.

**Font single source of truth** (#2404): both font *family* and *size* now resolve solely from `RadoubSettings` (Trebuchet shared settings) through one shared entry point. `ThemeManager.ApplySharedFontSettings(IResourceDictionary?)` is the single method every tool calls on startup and on window activation — it replaced six near-duplicate per-tool `ApplyFontSettings()` copies (one of which, Parley's, never applied the seven derived `FontSize*` resources, so its UI hierarchy didn't scale with the slider — fixed by the consolidation). Family precedence mirrors size: the pure static `ThemeManager.ResolveEffectiveFontFamily(fonts, sharedFontFamily)` returns `SharedFontFamily` when set, else the theme's `fonts.Primary` (`"$Default"` sentinel → system default), else null → system default. Both `ApplyFonts` (theme path) and `ApplySharedFontSettings` (per-tool path) route through the private `ApplyResolvedFonts`, and `ApplySharedFontSettings` reads `Instance.CurrentTheme?.Fonts` so an empty shared family falls back to the active theme's font rather than clobbering it to default on every activation. Tool-specific derived resources (e.g. Quartermaster portrait dimensions) are applied by the tool *after* the shared call. Tests: `ThemeFontFamilyResolutionTests`. Documented as the tool font baseline in `NEW_TOOL_BOOTSTRAP.md`.

**AboutWindow brush migration** (#2006): `AboutWindow` replaced `SystemControlForegroundBrush` / `SystemControlForegroundBaseHighBrush` references with `ThemeAccentBrush` / `ThemeBorderBrush` for better cross-theme consistency.

### BrushManager

Theme-aware semantic color service for accessibility:

```csharp
BrushManager.GetSuccessBrush(this)   // Green
BrushManager.GetWarningBrush(this)   // Orange
BrushManager.GetErrorBrush(this)     // Red
BrushManager.GetInfoBrush(this)      // Blue
BrushManager.GetDisabledBrush(this)  // Gray
```

Falls back to Material Design palette if theme doesn't define the semantic color.

**Timing**: Semantic colors (ThemeInfo, ThemeSuccess, etc.) are applied synchronously during `ApplyTheme()` via `ApplySemanticColors()`, before the deferred `Dispatcher.Post` that handles Fluent variant switching. This ensures BrushManager resolves correct theme colors during window construction (#1983).

**Serialization (#2262)**: `ApplyTheme(ThemeManifest)` wraps its Step-1-opposite / Step-2a-semantic-colors / Step-2b-Post sequence in `lock (_lock)` (same lock the rest of the class already uses for `_themes` lookups). Two concurrent callers (settings dialog + a startup-race `ApplySharedTheme`) used to interleave Step 1, producing variant flicker and interleaved resource writes. The `Dispatcher.UIThread.Post` returns immediately without pumping the dispatcher, so holding `_lock` across the Post call cannot deadlock a second caller waiting on `_lock`.

### ItemResolutionService

Resolves item data from UTI files. Resolution chain: module directory → override → HAK → BIF archives. Caches results per-ResRef (case-insensitive).

Promoted from Fence to Radoub.UI (#2014) for cross-tool reuse (Fence, Trebuchet/Marlinspike, future placeable editor).

**Constructor**: `ItemResolutionService(IGameDataService?, ITlkService?, ItemViewModelFactory?)`
- `ItemViewModelFactory` optional — only needed for `PropertiesDisplay` (Fence-specific)

**Key methods**:
- `ResolveItem(resRef)` → `ResolvedItemData?` (display name, base item type, cost, etc.)
- `SetModuleDirectory(path)` — sets resolution root, clears cache
- `SetCurrentFilePath(path)` — sets module directory from file path, clears cache

### FileSessionLockService

Cross-tool file locking via JSON sidecar files. Prevents data corruption when the same file is opened in multiple tool instances.

**Lock file**: `{filename}.radoub.lock` — JSON with PID, ProcessName, ToolName, Timestamp, Machine.

**Static API**:

| Method | Returns | Purpose |
|--------|---------|---------|
| `AcquireLock(filePath, toolName)` | `LockResult` | Acquire lock; cleans stale locks automatically |
| `ReleaseLock(filePath)` | `void` | Release lock for one file |
| `ReleaseAllLocks()` | `void` | Release all locks (call on app exit) |
| `CheckLock(filePath)` | `LockInfo?` | Check if file is locked by another process |

**LockResult enum**: `Acquired`, `AlreadyOwned`, `LockedByOther`

**LockInfo properties**: `Pid`, `ToolName`, `ProcessName`, `Timestamp`, `Machine`

**Stale lock handling**: If the PID in the lock file is no longer running (or process name mismatches due to PID reuse), the lock is treated as stale and cleaned up automatically.

### DocumentState / IDocumentState

Tracks document dirty state and generates title bar text. Shared across all tools.

**Key properties**:

| Property | Type | Description |
|----------|------|-------------|
| `IsDirty` | `bool` | Document has unsaved changes |
| `IsLoading` | `bool` | Suppresses `MarkDirty` during file load |
| `IsReadOnly` | `bool` | Blocks `MarkDirty`; `GetTitle()` appends `[Read-Only]` |
| `CurrentFilePath` | `string?` | Current file path |

**Key methods**: `MarkDirty()`, `ForceDirty()`, `ClearDirty()`, `GetTitle(extraInfo?)`

**Event**: `DirtyStateChanged` — subscribe to update title bar.

**IsReadOnly** (new): When `true`, `MarkDirty` is blocked and `GetTitle()` shows `[Read-Only]` indicator. Intended for use with `FileSessionLockService` when a file is locked by another process.

**Title format (#1572)**: `GetTitle()` emits `ToolName - filename.ext`, using `Path.GetFileName` — the filename only, never the full path. The Windows taskbar truncates aggressively, so a leading path pushes the identifying part out of view; it also keeps user directory names out of the title. The optional constructor `titleSuffix` (e.g. Fence's `" - Merchant Editor"`) shows only when no file is loaded — with a file open it competes with the filename and is dropped.

Composition order with a file loaded: `{tool} - {filename}{extraInfo}{[Read-Only]}{*}`.

| State | Output |
|-------|--------|
| No file | `Fence - Merchant Editor` (suffix) or `Parley` |
| No file, dirty | `Parley - Untitled*` |
| File loaded | `Parley - __hench.dlg` |
| Dirty | `Parley - __hench.dlg*` |
| Read-only | `Fence - store01.utm [Read-Only]` |
| Extra info | `Quartermaster - hero.bic (Player)` |

Parley and Trebuchet do not use `DocumentState` — Parley builds `WindowTitle` in its ViewModel and Trebuchet in `UpdateWindowTitle`; both were migrated to the same format by hand. Trebuchet keeps `Trebuchet - ModuleName [Tab]` when a module is open, since as a hub the tab is its filename equivalent.

### WikiHelper (#2061)

`Utils/WikiHelper.cs` — resolves and opens per-tool documentation on the Radoub wiki.

`GetToolWikiUrl(toolName)` maps a tool to its wiki page; unknown or empty names fall back to the wiki root rather than producing a broken link. Lookup is case-insensitive. `OpenToolDocumentation(toolName)` launches the default browser and returns `false` on failure (already logged).

Parley is the one special case: it has no `Parley` landing page, so it maps to `Parley-Getting-Started` (what `Home.md` links).

Every tool's Help > Documentation menu routes through this. Trebuchet has no menu bar, so it exposes a toolbar button bound to `OpenDocumentationCommand`.

### TooltipText (#1567)

`Utils/TooltipText.cs` — prepares text for tooltip display. `Summarize(text)` collapses whitespace (TLK entries carry hard line breaks) and truncates on a word boundary at `MaxLength` (160), appending an ellipsis.

Use it whenever a tooltip binds game data. TLK feat/spell/item-property descriptions run to several hundred characters; bound directly they render as an unreadable block. Keep the full string on the model for a details view and bind the tooltip to the summary — see Quartermaster's `FeatListViewModel.DescriptionTooltip`.

### SafeModeService

Recovery from broken UI states (bad theme/font settings). Resets visual settings to defaults, with optional cache clearing (parameter_cache.json, PluginSettings.json, scrap.json). Activated before SettingsService initialization.

### EquipmentSlotValidator

Validates equipment placement against baseitems.2da restrictions.

```csharp
public class EquipmentSlotValidator
{
    public EquipmentSlotValidator(IGameDataService gameDataService) { ... }

    public ValidationResult ValidateEquipment(int slotId, UtiFile item);
}

public class ValidationResult
{
    public bool IsValid { get; }
    public string? WarningMessage { get; }
}
```

### ItemIconHelper

Resolves item icons from resources.

```csharp
public static class ItemIconHelper
{
    public static IImage? GetIcon(UtiFile item, IGameDataService gameDataService);
}
```

### SpellCheckService

Singleton spell-check service wrapping `Radoub.Dictionary` with theme-aware error indicators. Canonical location since #1987 — local copies in Parley and Manifest were deleted.

**Key features**:
- Custom dictionary at `~/Radoub/Dictionaries/custom.dic` (shared across all tools)
- Hot-swapping of dictionaries when settings change
- NWN token variables ignored during spell-check

**Persistence ownership (#2263)**: `SpellCheckService` is a *consumer*, not a writer, of `custom.dic`. It previously kept its own `_userAddedWords` set and saved the whole file with `File.WriteAllText`, racing `UserDictionaryService` (the other writer) — two tools open at once clobbered each other's words (last-writer-wins), and a reader catching a half-written file silently dropped the whole dictionary. Now `AddToCustomDictionary` updates the live `DictionaryManager` (so the word stops being flagged immediately) and delegates persistence to `UserDictionaryService.Instance.AddWord`; the load path reads from `UserDictionaryService.Instance.Words`. `UserDictionaryService` (in `Radoub.Dictionary`) is the single owner of the file: its `Save()` does read-merge-write (re-reads on-disk words and unions before writing) + atomic swap via `Radoub.Formats.Common.AtomicFile.Replace` with a `.bak` backup, serialized by a cross-process `.lock` sidecar (`FileShare.None` retry) and an in-process lock. `SaveCustomDictionaryAsync`/`ReloadCustomDictionaryAsync` remain as thin delegates for API compatibility.

**Concurrency + token hardening (#2264)**: the `Radoub.Dictionary` layer was hardened for the worker-thread load / UI-thread read split. `DictionaryManager`'s word sets are lock-guarded (`HashSet` is unsafe for concurrent write+read; enumerators materialize snapshots under the lock). `SpellChecker.CheckText` excludes NWN `<cRGB>` color tags even when a channel byte is `0x3E` (`>`) — the old `<[^>]+>` exclusion truncated the tag and spell-checked the leaked bytes — and the token-range lookup is now linear instead of O(words × tokens). `UserDictionaryService` notifies `WordAdded` after the save completes (a handler re-entering `AddWord` no longer kicks off a racing save). `DictionarySettingsService` raises its change events off the caller thread (`Task.Run`) so a synchronous setter on the UI thread can't re-enter a consumer mid-reload. `DictionaryDiscovery` logs skipped malformed dictionary files at DEBUG and locks its scan cache.

### QuickTokenService

Reads/writes `~/Radoub/quick-tokens.json`. Manages 3 quick-access token slots shared across all tools. Each slot stores a token string and display label (#1817).

### TokenInsertionHelper

Pure insertion logic. `ComputeInsertion(text, caretIndex, token)` returns the new text and caret position. `OpenTokenWindowAsync(ownerWindow, textBox)` launches the token picker and inserts the selected token at the caret (#1817). As of #2075 the picker is `TokenSelectorWindow` (4 tabs: Standard / Highlight / Custom Tokens / Custom Colors) — the older 2-tab `TokenInsertionWindow` lacked the Custom Tokens tab and silently hid user-defined entries.

The shared helper was originally `public static async void OpenTokenWindow(...)`. In #2262 it was renamed to `public static async Task OpenTokenWindowAsync(...)` so exceptions thrown after the first `await` surface to callers instead of being swallowed by the SynchronizationContext, and so host code that needs to await completion can. Call sites that fit an `Action` callback (e.g., `TokenContextMenu.AppendTokenMenu`'s `openTokenWindow` arg) discard the Task at the call: `_ = TokenInsertionHelper.OpenTokenWindowAsync(textBox, this)`.

### TokenContextMenu

Builds a right-click "Insert Token" submenu for any `SpellCheckTextBox`. Sub-submenus: Name (`<FirstName>`, `<LastName>`, etc.), Gender (`<he/she>`, `<him/her>`, etc.), Character (`<CUSTOM0>`–`<CUSTOM19>`). Also shows quick slot entries and "All Tokens..." to open `TokenInsertionWindow` (#1817).

### CommandLineParser

Shared CLI argument parser used by all tools. Handles common flags; tools add custom flags via `CustomFlagHandler` callback.

**Base options** (`CommandLineOptions`):
- `ShowHelp` — `--help`, `-h`, `-?`, `/?`
- `SafeMode` — `--safemode`, `-s`
- `FilePath` — `--file`, `-f`
- `ModuleName` — `--mod`, `-m` (module name for path resolution, #1781)

**`ResolveModuleName()`** (#1987): Shared helper extracted from per-tool duplicates. Resolves `--mod` to `RadoubSettings.CurrentModulePath` via `ProjectPathResolver`. Called by all 5 tool `CommandLineService` implementations after parsing.

**Extension pattern**: Tools inherit `CommandLineOptions` and add custom properties (e.g., `ParleyCommandLineOptions` adds `ExportScreenplay`, `OutputFile`).

### ProjectPathResolver

Resolves `--mod` module name + relative `--file` path to absolute file paths (#1781).

```csharp
// Resolve module name + relative file → absolute path
ProjectPathResolver.ResolveFilePath("LNS", "dialog.dlg", modulesDir);
// → ~/Documents/Neverwinter Nights/modules/LNS/dialog.dlg

// Resolve module name → module directory
ProjectPathResolver.ResolveModulePath("LNS", modulesDir);
// → ~/Documents/Neverwinter Nights/modules/LNS

// Absolute file paths returned as-is (--mod ignored)
ProjectPathResolver.ResolveFilePath("LNS", "/full/path/file.dlg");
// → /full/path/file.dlg
```

Falls back to `RadoubSettings.NeverwinterNightsPath` if `modulesDirectory` not provided.

---

## Shared Styles

`Radoub.UI/Styles/*.axaml`, included from each tool's `App.axaml` via `StyleInclude`. A new tool must add all of them.

| File | Purpose |
|------|---------|
| `FocusStyles.axaml` | High-visibility keyboard focus rings (#823) |
| `ButtonStyles.axaml` | Shared button appearance |
| `SpacingStyles.axaml` | Consistent spacing scale |
| `TooltipStyles.axaml` | Theme-aware tooltips with a width cap (#1567) |

### TooltipStyles (#1567)

Before this, tooltips used Avalonia's default ToolTip ControlTheme and did not follow the active Radoub theme — bypassing every custom theme, including the three colour-blind accessibility themes (deuteranopia, protanopia, tritanopia).

Sets background, foreground, border, and `FontSize` from theme resources (`SystemControlBackgroundChromeMediumLowBrush`, `SystemControlForegroundBaseHighBrush`, `SystemControlForegroundBaseMediumLowBrush`, `FontSizeSmall`), plus `MaxWidth` 400 with wrapping so long text forms a readable column.

**Implementation constraint — must be a `ControlTheme`, not a `Style`.** In Avalonia 11 the ToolTip's visuals come from its ControlTheme template; a plain `Style Selector="ToolTip"` setting `Background`/`BorderBrush` loses to that template and silently does nothing. The first attempt used a plain style: it compiled, all tests passed, and it had zero visible effect. Verify tooltip styling visually — a green build proves nothing here.

Do not override `MaxWidth` at a call site to fit more text. That is a signal the content does not belong in a tooltip; see `Documentation/UI_TEXT_GUIDELINES.md` and use `TooltipText.Summarize` plus a details panel.

---

## Converters

### BoolToErrorBrushConverter

Shared value converter for validation border feedback. Returns `BrushManager.GetErrorBrush()` when `true`, `Brushes.Transparent` when `false`. Theme-aware via BrushManager for colorblind accessibility.

**Singleton**: `BoolToErrorBrushConverter.Instance`

**Usage** (AXAML):
```xml
<Border BorderBrush="{Binding HasErrors, Converter={x:Static converters:BoolToErrorBrushConverter.Instance}}" />
```

Consolidated from duplicate implementations in Relique and Trebuchet.

### BoolToWarningBrushConverter (#2182)

Status-text foreground converter. Returns `BrushManager.GetWarningBrush()` when `true`; when `false`, resolves the normal foreground brush (default `SystemControlForegroundBaseMediumBrush`, overridable via `ConverterParameter`) from app theme resources, falling back to `AvaloniaProperty.UnsetValue`. Lets a bound bool (e.g. `StatusIsWarning`) flip a status line into the theme warning color.

**Singleton**: `BoolToWarningBrushConverter.Instance`

---

## ModuleSearchService

Orchestrates multi-file search across module directories with progress reporting and cancellation. Used by Parley's Module Search (Ctrl+Shift+F) and planned for other tools.

### Architecture

```
Radoub.UI/Services/Search/
├── ModuleSearchService.cs        # Orchestration: discover files, search, aggregate
└── Models/
    ├── FileSearchResult.cs       # Per-file result (matches, tool ID, parse errors)
    ├── ModuleSearchResults.cs    # Aggregated results (totals, grouping)
    └── ScanProgress.cs           # Progress DTO (phase, current file, counts)
```

### Key Methods

| Method | Purpose |
|--------|---------|
| `ScanModuleAsync(path, criteria, progress, token)` | Full module scan with progress/cancellation |
| `SearchSingleFile(filePath, criteria)` | Single-file search |
| `DiscoverFiles(modulePath, fileTypeFilter)` | Enumerate searchable files by extension (GFF formats + `.nss`) |

`.nss` (NWScript source) is searchable as plain text, not GFF. `SearchSingleFileInternal` branches on `ResourceTypes.Nss` to a line-by-line regex pass (`SearchNssFileInternal`) instead of `GffReader.Read`, so a channel byte never reaches the GFF parser. Matches carry a `Line N` location and a virtual `Script Source` field. Before PR #2315 `.nss` was absent from `SearchableExtensions`, so Marlinspike's "Include NSS" checkbox was dead code — files were dropped at discovery before the file-type filter ran (#2314).

### Data Flow

```mermaid
sequenceDiagram
    participant Tool as Tool Window
    participant MSS as ModuleSearchService
    participant SPF as SearchProviderFactory
    participant GR as GffReader

    Tool->>MSS: ScanModuleAsync(path, criteria)
    MSS->>MSS: DiscoverFiles(fileTypeFilter)
    loop Each file (Task.Run)
        MSS->>GR: Read(filePath)
        MSS->>SPF: GetProvider(resourceType)
        SPF-->>MSS: IFileSearchProvider
        MSS->>MSS: Search → FileSearchResult
        MSS-->>Tool: IProgress<ScanProgress>
    end
    MSS-->>Tool: ModuleSearchResults
```

### Tool Dispatch

`ModuleSearchService` maps resource types to tool IDs for launching the correct editor from search results:

| Extension | Tool ID | Editor |
|-----------|---------|--------|
| `.dlg` | `parley` | Parley |
| `.utc` / `.bic` | `quartermaster` | Quartermaster |
| `.uti` | `relique` | Relique |
| `.utm` | `fence` | Fence |
| `.jrl` | `manifest` | Manifest |

### Models

**FileSearchResult**: Per-file envelope — `FilePath`, `Matches`, `ToolId`, `HadParseError`

**ModuleSearchResults**: Aggregate — `TotalMatches`, `FilesWithMatches`, `Duration`, `WasCancelled`. Methods: `GroupByExtension()`, `GroupByTool()`

**ScanProgress**: DTO — `Phase` ("Discovering files" / "Searching" / "Complete"), `CurrentFile`, `FilesScanned`, `TotalFiles`, `MatchesFound`

### BackupCleanupService

Deletes expired backup files based on `RadoubSettings.BackupRetentionDays` (1-90 days). Handles the batch replace layout (`~/Radoub/Backups/{Module}/{Timestamp}/`) and flat single-file buckets (`~/Radoub/Backups/{Bucket}/{name}_{timestamp}.ext`). Flat-file buckets are listed in `FlatFileBuckets` — `SearchReplace/` and `Archives/` (the latter holds ERF/MOD archive backups from Trebuchet's `ErfAssetService`, #2268). Location: `Services/BackupCleanupService.cs`.

Not called directly by tools. Since #2647 it runs through `StartupCleanupCoordinator` (below), off the first-paint path.

```csharp
BackupCleanupService.CleanupExpiredBackups(retentionDays);
```

### StartupCleanupCoordinator

Runs startup housekeeping — log-session retention and backup expiry — on a background thread after the window opens (#2647). Both sweeps walk directories and delete recursively; neither result is needed to paint a window, so blocking `App.Initialize` or `Program.Main` on them delays first paint for no user benefit. Location: `Services/StartupCleanupCoordinator.cs`.

All 7 tools call it as the **first statement** of their window `Opened` handler. Placement is deliberate: several handlers are unguarded `async void` with awaits that can throw (startup file load), and a call placed after those is silently skipped when a load fails — the case that most wants retention applied. It depends on nothing the handlers do and returns immediately.

Idempotent per process via an `Interlocked` latch, so a tool wiring both `Loaded` and `Opened` still sweeps once. Both sweeps are individually try/caught: a cleanup failure logs at WARN and never faults the UI handler.

```csharp
// First statement in each tool's OnWindowOpened
StartupCleanupCoordinator.RunDeferredCleanup(
    SettingsService.Instance.LogRetentionSessions,
    RadoubSettings.Instance.BackupRetentionDays);
```

### BackupService

Shadow file backup before batch replace operations. Location: `Services/Search/BackupService.cs`.

**Backup path**: `~/Radoub/Backups/{Module}/{Timestamp}/`

| Method | Purpose |
|--------|---------|
| `BackupFilesAsync(files, modulePath)` | Create timestamped backup with SHA256 hashes |
| `RestoreBackupAsync(manifest)` | Restore files from backup after hash verification |

**Models**: `BackupManifest` (timestamp, module, entries), `BackupEntry` (source path, backup path, SHA256 hash).

### BatchReplaceService

Orchestrates preview, backup, execute, and changelog for multi-file replace. Location: `Services/Search/BatchReplaceService.cs`.

| Method | Purpose |
|--------|---------|
| `PreviewAsync(changes, criteria)` | Dry-run: groups changes by file, returns `BatchReplacePreview` |
| `ExecuteAsync(preview, modulePath)` | Backup → apply replacements → return `BatchReplaceResult` |

**Models**: `PendingChange` (file, match, replacement), `FileChangeGroup` (file path, changes), `BatchReplacePreview` (groups, total count, `SkippedNssContentMatches`), `BatchReplaceResult` (success, backup manifest, files modified).

`.nss` script-source content matches are found by search but are non-replaceable (`NssSourceField.IsReplaceable = false`), so `PreviewReplace` drops them. To avoid a silently-empty preview (#2341), it counts them in `BatchReplacePreview.SkippedNssContentMatches`; the consuming `ReplacePreviewWindow` shows a banner directing the user to a code editor when the count is non-zero.

`FilenameSearchProvider` honors `SearchCriteria.FileTypeFilter` (#2341): null/empty matches all searchable types (surgical filename-only workflow), non-empty restricts to the checked types — so a filename rename scoped to one type no longer sweeps `.nss` scripts. Matches the `ModuleSearchService` discovery convention.

**Case preservation (#2180)**: `PreviewReplace(..., bool preserveCase = false)` carries the flag onto `BatchReplacePreview.PreserveCase` and each `PendingChange.PreserveCase`; `ExecuteReplaceAsync` propagates it onto `ReplaceOperation.PreserveCase`. When set, content replace adopts each match's case style via `Radoub.Formats.Search.CaseStyle` — applied at the single write chokepoint `SearchProviderBase.ReplaceInString` and mirrored in `PendingChange.ComputedNewFieldValue` so preview == write. Gated off for `FieldType == SearchFieldType.ResRef` (ResRefs + filename field stay lowercase). Model default false; Marlinspike sets it true (default-on checkbox), Parley's `ModuleSearchWindow` leaves it false (verbatim). See [Marlinspike-Developer-Architecture](Marlinspike-Developer-Architecture#case-preservation-2180).

### ToolDispatchService

Maps Aurora resource types to Radoub tool executables for "open in editor" from search results. Location: `Services/Search/ToolDispatchService.cs`.

| Extension | Tool | AssemblyName |
|-----------|------|--------------|
| `.dlg` | Parley | Parley |
| `.utc` / `.bic` | Quartermaster | Quartermaster |
| `.uti` | Relique | Relique (was `ItemEditor` pre-#2080) |
| `.utm` | Fence | Fence |
| `.jrl` | Manifest | Manifest |
| `.utp` | Reliquary | Reliquary |

| Method | Purpose |
|--------|---------|
| `GetToolForResource(extension)` | Returns `DispatchableToolInfo` (name, executable) |
| `LaunchTool(toolInfo, filePath)` | Launches tool with `--file` argument |

**Model**: `DispatchableToolInfo` — tool name, executable path, supported extensions. After #2080 `ToolName` and `AssemblyName` always match for every entry; divergence forces special-casing in sibling discovery, release packaging, and migration code.

**Discovery (#2377)**: `DiscoverTool` resolves the target executable settings-first — `RadoubSettings.{Tool}Path`, which each tool writes on launch — before falling back to relative-directory probing (sibling `bin` trees, same dir). Relative-only discovery failed in dev layouts where tools live in separate build trees, so cross-tool launch (e.g. Reliquary "Edit → Parley") reported "not installed" even with the tool present. Mirrors Parley's own `FindManifestPath` settings-first lookup.

### ItemEditorLauncher

Cross-tool resolve-and-launch for `.uti` files (used by Fence and Quartermaster when opening an item from an inventory / store slot). Location: `Services/ItemEditorLauncher.cs`. Probes for the Relique executable in this order: cached `RadoubSettings.ReliquePath` → sibling `bin/{Debug,Release}/net9.0/` (dev) → same directory as the current process. As of #2080 the probed filename is `Relique.exe` / `Relique` (was `ItemEditor.exe` / `ItemEditor`); class name kept for source-code continuity.

---

## Undo / Redo (Radoub.UI.Undo) (#2295, epic #2231)

Shared, tool-agnostic undo/redo foundation. First consumer is Reliquary (#2295); the cross-tool undo epic is #2231. Location: `Radoub.UI/Undo/`.

### Types

| Type | Role |
|------|------|
| `IUndoableCommand` | `bool Do()` / `Undo()` / `Description`. Every model mutation is one command. `Do()` returns `true` when the change applied and should be recorded; `false` when it self-rolled-back (e.g. a refresh threw and the model was reverted) so the manager must not record it (#2231). |
| `UndoRedoManager` | Two-stack history. `Execute(cmd)` runs `Do`; **only if it returns `true`** does it push to undo + clear redo + fire `StateChanged` (refuse-to-push). `Redo()` honors the same contract — a re-applied `Do()` returning `false` is dropped, not re-pushed. `Undo()` / `Redo()`, `CanUndo` / `CanRedo`, `UndoDescription` / `RedoDescription`, `Clear()`, `StateChanged` event. |
| `SetFieldCommand<T>` | Property edit for the "about to change" flow. Captures the old value at `Do` time (not construction), restores on `Undo`. Use when the handler fires *before* the model mutates (event-driven combos). |
| `RecordedFieldEditCommand<T>` | Records an edit that has **already been applied** (explicit `oldValue` + `newValue`). Use for TwoWay-bound fields where the binding mutates the model as the user edits, so the old value is gone by record time. `Do()` re-applies new (idempotent / redo); `Undo()` restores the whole previous value (#2231). |
| `RelayUndoableCommand` | Delegate-backed command for one-off mutations not worth a dedicated class. `Action`-ctor always records; a `Func<bool>`-ctor overload lets the do-action self-roll-back (return `false`) for the refuse-to-push contract. |

### Host pattern

```csharp
private readonly UndoRedoManager _undo = new();
_undo.StateChanged += (_, _) => RefreshUndoMenu();   // enable/label Undo/Redo menu items
_undo.Execute(new SetFieldCommand<short>(() => vm.HP, v => vm.HP = v, 50, "change HP"));
// On file open: _undo.Clear();  // fresh history per document
```

The shared `VariablesPanel` is undo-agnostic (#2293): it raises Add/Replace/Delete events; the host turns them into commands (e.g. Reliquary's `AddVariableCommand` / `RemoveVariableCommand` keep the model `List<Variable>` and the UI collection index-aligned across undo/redo). Linear history — executing a new command after an undo clears the redo stack. Do not ship disabled Undo/Redo menu stubs; wire them or omit them.

### Field-granularity policy (#2231)

Undo granularity differs by tool type:

- **Blueprint/data editors (Relique, Reliquary, Quartermaster, Fence): document / whole-field undo.** Ctrl+Z always undoes at the document level — even with a text field focused (do NOT add a TextBox-focus guard). Text fields commit one `RecordedFieldEditCommand` on focus-loss/Enter and revert the whole previous value, not char-by-char. Combos/checkboxes/numerics route through commands too.
- **Writing tools (Parley, Manifest): keep native per-character text undo** in prose boxes (dialogue/journal).

Wiring gotchas surfaced in Relique Sprint 1 (PR #2466, the first consumer to cover all fields):

- TwoWay-bound controls may not have flushed the new value to the VM when their change event fires — read the **control** (`box.IsChecked` / `box.Text` / `e.NewValue`), never the bound VM, when recording. Reading the VM caused flags to silently skip recording.
- Add a re-entrancy guard: undo/redo drives the setter → fires the change event again → would re-record. Suppress recording while the undo-driven setter runs.
- Guard the editor's populate path with the loading flag and `Clear()` undo **after** binding, so bind-time change events on document load aren't recorded as phantom steps.

The shared `VariablesPanel` is **not** yet undo-aware; routing only add/delete (without per-field edits) gives a misleading half-undo, so variable undo is deferred until the panel becomes undo-aware (#2467).

## ExternalEditorService (#2295)

`Services/ExternalEditorService.cs` — static helper to open an NWScript `.nss` in the user's editor. The editor is the single cross-tool `RadoubSettings.CodeEditorPath` (configured in Trebuchet; existing per-tool values migrate). Empty/missing → OS default handler for `.nss`.

| Member | Behavior |
|--------|----------|
| `ResolveResourcePath(resRef, extension, currentFileDir, moduleDir)` | Generic: finds `{resRef}{extension}` in the file dir then module dir. Pure (testable). Returns null if not found. Used for cross-tool dispatch (Reliquary Conversation `.dlg` → Parley, #2297). |
| `ResolveScriptPath(name, currentFileDir, moduleDir)` | `.nss` convenience wrapper; delegates to `ResolveResourcePath`. |
| `ChooseEditor(configuredPath, fileExists)` | Returns the configured editor if it exists, else null (= use OS default). Pure. |
| `OpenScript(name, currentFileDir, moduleDir)` | Resolves + launches editor (`ArgumentList`, no shell quoting) or OS default. |

Known limitation: filesystem `.nss` only — scripts that exist only inside packed BIF/HAK are not resolved (#2353). `.mod` archives are out of scope.

---

## Testing

```bash
cd Radoub.UI
dotnet test
```

Tests cover:
- ItemViewModel property binding
- ItemViewModelFactory name resolution
- FilterState serialization
- EquipmentSlotValidator rules
- ThemeOverride serialization (#1533, updated #2006 — UseSharedTheme removed)
- CommandLineParser --mod/-m flag parsing (#1781)
- ProjectPathResolver path resolution (#1781)
- DocumentState IsReadOnly blocking and title bar indicator (#1888)
- FileSessionLockService acquire/release/stale lock cleanup (#1888)
- ModuleSearchService scan, progress, cancellation (#1841)
- BackupService backup/restore with SHA256 verification (#1857)
- BatchReplaceService preview/execute orchestration (#1857)
- ToolDispatchService resource-to-tool mapping (#1857)
- ThemeCatalogCache validity and timestamp matching (#1987)
- SpellCheckService singleton and dictionary operations (#1987)
- SharedPaletteCacheService disposal contract (#2142)
- ItemIconService LRU bounding and capacity (#2142)
- EventSubscriptions attach/detach tracking (#2142)
- BrowserSortLogic sort + filter across all 3 modes, null handling, module-first tier preservation (#2198), + ASC/DESC direction with module-first + null-last preserved both directions (#2200) — 20 tests
- StoreBrowserPanel TryFillFromCache (5 tests), RefreshEntryFromDiskAsync (4 tests), BuildPaletteItemFromUtm (3 tests) — Fence Sprint 3 adoption (#2200) — 12 tests
- ItemBrowserPanel.TryFillFromCache cache hit/miss/case-insensitive/null fields (#2198) — 5 tests
- FileBrowserPanelBase.FindEntryByFilePath exact/case-insensitive/null/HAK-skip paths (#2199) — 6 tests
- ItemBrowserPanel.RefreshEntryFromDiskAsync happy-path round-trip + null FilePath / missing file / corrupt UTI no-ops (#2199) — 4 tests
- BrowserSaveNotifier null-safe contract + end-to-end refresh via fake refresher (#2199) — 5 tests

### Avalonia Headless Test Wiring (#2212)

`Radoub.UI.Tests` uses the `Avalonia.Headless.XUnit` framework so test code can construct Avalonia controls (`MenuItem`, `TextBox`, `ItemBrowserPanel`, etc.) without "Call from invalid thread" errors or `AvaloniaPropertyRegistry` registration races.

Wiring lives in two files:

- `Radoub.UI.Tests/AssemblyInfo.cs` — `[assembly: AvaloniaTestApplication(typeof(AvaloniaTestApp))]` plus retained `[assembly: CollectionBehavior(DisableTestParallelization = true)]` as defense-in-depth.
- `Radoub.UI.Tests/Fixtures/AvaloniaTestApp.cs` — minimal `Application` subclass with `static AppBuilder BuildAvaloniaApp()` returning `AppBuilder.Configure<AvaloniaTestApp>().UseHeadless(new AvaloniaHeadlessPlatformOptions { UseHeadlessDrawing = true })`.

Every test in the assembly runs on the Avalonia dispatcher thread. New test classes that touch Avalonia controls require no per-class wiring.

---

## Item palette & category helpers (Utils)

Shared glue extracted so item/placeable editors stay in sync (PR #2420):

- `ComboBoxHelper` (`Utils`, moved from Quartermaster) — generic `SelectByTag<T>` / `GetSelectedTag<T>` for Tag-keyed combos.
- `PaletteCategoryComboBinder` (`Utils`) — populate a category combo from `IGameDataService.GetPaletteCategories(resourceType)` (the `*pal.itp` skeleton, never hardcoded), `SelectById(paletteId)`, `GetSelectedId()`; `DefaultFallback` when the skeleton is missing. `Populate` labels each item via `BuildDisplayLabels` (#2488): top-level categories show the bare `Name`, **nested** categories always show `"Parent › Name"` (so siblings read consistently — e.g. all of Armor's children), and any still-colliding label gets a `" (id N)"` suffix; placement stays by PaletteID, so the disambiguation is display-only. All consumers are now migrated onto the binder — QM (#2421), Relique (#2423), Fence (#2422), Reliquary (#2416); no tool-local populate/select/fallback copies remain.
- `ItemPaletteExclusions` (`Utils`) — creature natural weapons (69-73) + invalid marker (255). `IsExcluded(baseItem)`. NOT a hard drop: items stay in cache; `ItemFilterPredicate` hides them unless the palette's `ShowCreatureItems` toggle (default off) is on, so a custom monster's natural weapons remain reachable (#2411 follow-up).
- `ItemFilterPredicate.Matches(..., showStandard, showOverride, showHak, showModule, showCreatureItems = true)` — source params are now four per-source bools switching on `item.Source` (#1995, was `showStandard`/`showCustom`); `showCreatureItems` optional param driven by the "Creature/internal" checkbox.
- `ItemListView` — `DoubleTapped` raises `ItemOpenRequested` (was context-only); `ShowEquipMenuItem` (hide Equip for slot-less tools) + `AddToBackpackHeader` (e.g. "Add to Inventory") styled properties.
- `BrowserSaveNotifier.NotifyOrAddAsync(panel, path)` — refreshes an existing row in place, or full-reloads + selects a new row on Save As of a not-yet-listed file (#2413). Prefer over `NotifyAsync`, which no-ops for new files.

---

*Page freshness: 2026-07-20* <!-- updated by PR #2673 (#2647): new Services/StartupCleanupCoordinator.cs � log-session + backup cleanup moved off the synchronous first-paint path onto a background thread, invoked as the FIRST statement of all 7 tools Opened handlers. Placement is load-bearing, not cosmetic: several handlers are unguarded async void with awaits that can throw (startup file load), and a call placed after those is silently skipped when a load fails � in Manifest the first cut sat inside a try whose catches did not run it, so opening a corrupt .jrl skipped cleanup. Interlocked latch makes it idempotent per process (Loaded+Opened double-wire safe); both sweeps individually try/caught so a cleanup failure logs WARN and never faults the UI handler. BackupCleanupService is no longer called directly by tools � corrected the stale claim that it is Called at startup by all 6 tools (was wrong on both count and timing). See Radoub-Formats UnifiedLogger for the paired live-session retention guard. | prior: PR #2663 (#2653 sprint Cross-Tool UX Debt Cleanup): #1572 DocumentState.GetTitle now emits "ToolName - filename.ext" via Path.GetFileName instead of the full sanitized path (taskbar truncation pushed the identifying filename out of view); titleSuffix shows only when no file is loaded; Parley (ViewModel WindowTitle, version string dropped) + Trebuchet (UpdateWindowTitle, idle title now bare tool name) migrated by hand as they don't use DocumentState. #2061 new Utils/WikiHelper.cs — per-tool wiki URL resolution (case-insensitive, unknown/empty → wiki root; Parley special-cased to Parley-Getting-Started as it has no landing page) + OpenToolDocumentation; Help > Documentation added to all 6 menu-bearing tools, Trebuchet gets a toolbar button (OpenDocumentationCommand via [RelayCommand]). #1567 new Styles/TooltipStyles.axaml wired into all 7 App.axaml — MUST be a ControlTheme not a plain Style (Avalonia 11 ToolTip visuals come from the ControlTheme template; the first plain-Style attempt compiled, passed all tests, and had zero visible effect) — theme brushes + FontSizeSmall + MaxWidth 400 + wrapping; new Utils/TooltipText.cs Summarize (whitespace collapse + word-boundary truncate at 160) fixes QM feat/spell tooltips that bound raw TLK descriptions; new Documentation/UI_TEXT_GUIDELINES.md records the muted-text/tooltip policy. Muted-text sweep deliberately NOT done — audit found 135 of 320 BaseMediumLow matches are Border dividers and the browser windows already override to full contrast at runtime (#1539/#1563). #1506 closed as already-delivered: ItemDetailsPanel already existed and is consumed by QM/Fence/Reliquary. | prior: PR #2656 (#2655 sprint Data-Loss & Save Integrity, #2515): new Views/SaveBlueprintWindow.axaml(.cs) + Services/SaveBlueprintOptions.cs (SaveBlueprintOptions record incl optional DefaultDirectoryByExtension; SaveBlueprintResult(Path,Extension), Extension has no leading dot) + Services/SaveBlueprintPathResolver.cs (pure, no Avalonia dep: IsValidAuroraFilename ^[A-Za-z0-9_]{1,16}$, ComposePath, WouldOverwrite, ResolveDirectory 2-arg + 3-arg precedence override>per-ext>context>null). Replaces StorageProvider.SaveFilePickerAsync for blueprint Save/Save As in all 5 tools — the OS picker opened at its own last-used location and wrote blueprints outside the module. Module-default via IScriptBrowserContext.CurrentFileDirectory; the in-dialog Browse override is the only surviving OS folder picker; existing-file list; inline Aurora validation (Save disabled on invalid name OR unresolvable dir); overwrite-confirm via DialogHelper.ShowOkCancelAsync (destructive carve-out). Changing the extension re-resolves location + rescans list + revalidates. Per-extension default dir added for QM (utc→module, bic→localvault), case-insensitive key lookup at the window. Dialog resolves a path only, never writes — caller keeps ResRef-from-filename/atomic write/browser refresh/format conversion. Structurally mirrors StoreBrowserWindow. Follow-ups #2657 (consolidate triplicated PromptSaveChangesAsync), #2658 (BIC vault quick-picks servervault/dmvault). | prior: PR #2646 (#2404 font single source of truth: new public static ThemeManager.ApplySharedFontSettings(IResourceDictionary?) is the one entry point every tool calls on startup + window activation, replacing 6 near-duplicate per-tool ApplyFontSettings() (Parley's never set the 7 derived FontSize* → its hierarchy didn't scale, fixed by consolidation). Font-FAMILY precedence now mirrors size via pure static ResolveEffectiveFontFamily(fonts, sharedFontFamily): SharedFontFamily > theme fonts.Primary ("$Default"→system) > null→system. ApplyFonts (theme path) + ApplySharedFontSettings (per-tool path) both route through private ApplyResolvedFonts; ApplySharedFontSettings reads Instance.CurrentTheme?.Fonts so empty shared family falls back to the active theme's font, not default-clobber on every activation (code-review fix). QM portrait scaling applied by the tool AFTER the shared call. Tests ThemeFontFamilyResolutionTests; documented as font baseline in NEW_TOOL_BOOTSTRAP.) | prior: PR #2616 (#2615 model-preview transparency false-positive: MeshTransparency.AnalyzeAlphaProfile now requires ≥1 near-zero texel (alpha ≤ 16, MinTransparentTexels=1) before reporting non-Opaque; the old "any sub-255 → transparent" gate mis-read NWN:EE _d skins that pack a spec/gloss map in alpha (c_ykid_m boy_head minAlpha=42, zero transparent texels) as Graded → Transparent → head drew with depth-write off → see-through face. Mirrors xoreos alphaMean!=1 gate (modelnode.cpp:473). Verified: all 17 c_ykid_m meshes Opaque post-fix; c_zod_rat (#2435, reaches alpha 0) still Transparent — no regression. Code-review follow-up replaced the double MinTransparentFraction=0.0 with the explicit int MinTransparentTexels=1.) | prior: PR #2607 (#2268: BackupCleanupService generalized hardcoded "SearchReplace" dispatch into a FlatFileBuckets set {SearchReplace, Archives}; CleanupSearchReplaceBackups → CleanupFlatFileBackups; new const ArchivesBucket. Archives/ bucket holds ERF/MOD archive backups from Trebuchet ErfAssetService under the same retention. No other Radoub.UI component changed.) | prior: PR #2604 (#2559 tooling/CI tech-debt sprint, test-infra only: #2464 added Radoub.TestUtilities/Bases/ToolSettingsServiceTestBase<TService> — shared test-side counterpart to BaseToolSettingsService; 5 tools converted (QM/Fence/Manifest/Relique/Reliquary), Parley + Trebuchet excluded. Documented the standing xunit v2/v3 split (v3: Formats/Dictionary/Trebuchet tests; v2 elsewhere, pinned by Avalonia.Headless.XUnit 11.3.17 driving ~218 [AvaloniaFact] tests) that blocks cross-project shared test bases until an Avalonia 11→12 upgrade. #2278 theme-scan triaged to 0 baseline (theme-ok suppressions only, no behavior change). No production-logic change on this page's components.) | prior: PR #2593 (#2557 tech-debt sprint, refactor-only no behavior change: #2391 WindowLifecycleManager promoted Parley DialogEditor.Services → Radoub.UI/Services/WindowLifecycleManager.cs (Parley-specific WindowKeys stays in DialogEditor.Services); #2517 shared Radoub.UI/Views/NewBlueprintWindow.axaml(.cs) replaces Fence NewStoreWindow + Reliquary NewPlaceableWindow (4-arg ctor title/header/watermark/defaultName, NewBlueprintResult(Name,Tag,ResRef), validation extracted to pure Views/NewBlueprintValidation.cs reusing BlueprintNamingService — modal carve-out preserved); #2551 SpellCheckTextBox consolidated to the single Radoub.UI.Controls copy (Manifest+Parley local copies deleted; Manifest XAML controls→uicontrols, Parley controls→radoubControls, App.axaml style selector radoubControls|SpellCheckTextBox); #2426 FileBrowserPanelBase.axaml.cs (1199 lines) split into partials .Loading/.UI/.FileOps/.Indexing/.CopyToModule (main keeps fields/events/props/ctor/IFileBrowserPanel); #2127 ModelPreviewGLControl.cs (1987 lines) split into partials .Input/.Animation/.Emitters/.Textures (main keeps GL init/deinit/render + mesh-buffer build + state; pre-existing .Particles unchanged; removed dead IsBodyTexture). Verified line-level behavior-neutral. ModelPreviewGLControl.cs main now 959 lines) | prior: PR #2586 (#2540 hint-less mesh transparency in shared MeshTransparency.ClassifyMesh + ModelPreviewGLControl: hint==0 now resolves by texture type/format not a per-pixel heuristic — PLT skin forced AlphaProfile.Opaque (palette-layer alpha ≠ transparency, fixes humanoid-head carve), Binary→Cutout (fur/mane #2507), Graded→Transparent (zodiac/celestial #2435); cutout pass = alpha-test 0.1 + blend + depth-write, DepthFunc Lequal scoped to the cutout sub-pass only so opaque humanoids don't z-fight; xoreos GPLv3 behavioral ref only; detail in Quartermaster-Model-Learnings; remainder #2588 shared body+mane texture) | prior: PR #2585 (#1765: BioWare-DDS decode + higher-res TGA/DDS precedence — see Texture resolution & rendering section) | prior: PR #2569 (#2541: MdlPartComposer.TryAddBodyPart preserves a body-part mesh's authored local Position instead of zeroing it — head-too-high #2161 (pfh0_head001g authored Z-34mm; chest/neck at origin unaffected; all MdlTrimeshNode subtypes incl danglymesh). New MdlBoneResolver in MdlPartBoneMap.cs: part→bone exact _g first, then best-match by EXACT normalized stem (separators/case stripped) NOT substring — "head"≠"headband_g", "tail"≠"ponytail"; returns null bone (not composite root) on miss so caller logs+falls back deliberately; wired into TryAddBodyPart + GraftSupermodel connector lookup. Consumer logic (RobeArmGeometry arm carve-out #2398, CreatureModelResolver cross-gender fallback) is QM-side — see Quartermaster-Model-Learnings) | prior: PR #2564 (#2562 sprint ITP E2 Consumers: PaletteCategoryComboBinder.BuildDisplayLabels disambiguation — top-level bare Name, nested always "Parent › Name", colliding label → " (id N)" suffix, display-only/placement still by PaletteID (#2488); all combo consumers now on the binder, no tool-local copies (QM #2421, Relique #2423; Fence #2422 + Reliquary #2416 already done). PaletteReorgCommands.cs = inverse IUndoableCommands for blueprint move (exposes ResRef for lock guard) / category rename / add (Redo re-inserts same node, no id realloc) / move, mirroring PaletteDeleteCategoryCommand snapshot+rollback; host routes every reorg through ExecuteReorg→UndoManager→commit. Undo/Redo guarded on CanUndo/CanRedo (no empty-stack write) and re-check cross-tool FileSessionLockService before reverting a blueprint move (review fix — undo is a real file write). Ctrl+Z/Y/Shift+Z in PaletteEditorControl (tunneled KeyDown, Ctrl-without-Alt so AltGr doesn't false-fire). Double-click blueprint → BlueprintActivated(resRef) event; Trebuchet PaletteEditorPanel resolves file+tool via PaletteToolDispatch (Item→Relique/Creature→Quartermaster/Placeable→Reliquary/Store→Fence) and launches — no launch logic in Radoub.UI (#2485). PaletteNodeViewModel.FullPath (root-to-here " › " chain via AddChild Parent back-refs) drives the tree disambiguation tooltip. UndoRedoManager gains UndoCount + PeekUndo/PeekRedo. Deferred #2486→#2565 (category authoring buttons, TLK-name decision); cleanup #2568; followups #2566 searchable picker / #2567 Browse tree picker) | prior: PR #2563 (#2561 sprint ITP E1 Provider: #2475 ItpSearchProvider.SearchCategory now recurses category.Children (nested-category blueprints/names were unsearched — Blueprints walked, Children skipped); #987 provider half — SharedPaletteCacheItem.PaletteId byte? captured at build in HakPaletteScannerService + QM BuildSourceCacheAsync, CacheVersion 4→5 (v4 rejected on all read paths), ISharedPaletteCacheService.GetCategoryNames (group-by-PaletteId, join to IGameDataService.GetPaletteCategories name+ParentPath, first-wins GroupBy so dup ids don't throw, Uncategorized bucket id=-1 int sentinel) + GetCategoryBlueprints(int categoryId) in-memory filter; name/path resolved at read time not stored; MockGameDataService.WithPaletteCategories test builder. Provider only — consumer folder-tree UI reopened as #987) | prior: PR #2532 (#2446 Relique 3D Preview sprint, shared bits): #2407 new MannequinPrefix helper (Services/MannequinPrefix.cs — ForGender(int): gender==1→"pfh0" else "pmh0", race=h phenotype=0; mirrors QM ModelService.BuildModelPrefix gender rule) lets blueprint editors pick the armor preview body. ItemModelResolver._armorMannequinPrefix readonly field → settable public ArmorMannequinPrefix property (backward-compatible, ctor default "pmh0"), so the editor can swap preview gender at runtime; ResolveArmor reads the property. Relique-side IItemPreviewRenderer.SetModel gained a bool gendered param (Relique-local interface, not Radoub.UI) — noted here for the resolver linkage only. + PR #2530 (#2233 MdlPartComposer.ComposeFlat now grafts each composite-weapon part's WHOLE subtree (root dummy included) via CloneNode instead of flattening trimeshes — preserves the dummy-root assembly offset so b/m/t parts assemble along the weapon axis (prior flatten dropped the offset → blades floated off haft); keeps the part root unlike the robe GraftPartSubtree because here the root dummy IS the offset; per-part try/catch isolates a malformed part. New test ComposeFlat_PreservesDummyParentOffsets asserts mesh world-Z reflects the offset. Benefits QM weapon attach too) + PR #2518 (#2300 ApplySharedTheme now re-discovers catalog via RefreshThemeCatalog→DiscoverThemes before resolving id, so tools pick up Trebuchet *edits* to existing theme JSON on focus, not just add/remove; mtime cache keeps it a no-op when unchanged; added internal test-only ThemeManager ctor (explicit dirs + cachePathOverride) + GetCachedManifest accessor. #2310 TokenSelectorWindow text Foreground switched from SystemControlForegroundBaseMediumLowBrush (border color) to SystemControlForegroundBaseMediumBrush (muted text) across Custom Tokens/Highlight/Custom Colors tabs + XSmall→Small previews; NWN green/blue/red highlight swatches annotated theme-ok) + PR #2512 (#2418 shared BlueprintNamingService — Services/BlueprintNamingService.cs: NWN Tag/ResRef generation + validation (IsValidTag/IsValidResRef) + BioWare-style ResolveResRefConflict; extracted from Relique ItemNamingService + Reliquary PlaceableNamingService (both deleted), now consumed by Fence/Relique/Reliquary. Sanitize does NOT collapse multi-spaces (Relique behavior canonical; Reliquary multi-space output shifts a→a__b, edge case). #2422 Fence migrated onto existing PaletteCategoryComboBinder. New-blueprint dialogs Fence NewStoreWindow + Reliquary NewPlaceableWindow consume the service; drop-to-file + F4 select via BrowserSaveNotifier.NotifyOrAddAsync. Follow-ups #2514 custom Save As dialog, #2517 extract shared New-blueprint dialog) + PR #2503 (#1995 per-source palette filter: GameResourceSource now carried end-to-end on SharedPaletteCacheItem.Source (replaced bool IsStandard; [JsonIgnore] IsStandard getter retained), CacheVersion 3→4, LoadSourceCache also rejects stale-version caches; ItemFilterPredicate.Matches source params → showStandard/showOverride/showHak/showModule switch on item.Source; FilterState ShowCustom → ShowOverride/ShowHak/ShowModule with MigrateLegacy() from legacy ShowCustom JSON key (defaults Standard/HAK/Module on, Override off); ItemFilterPanel four checkboxes; HakPaletteScannerService stamps Source=Hak; Fence/QM/Reliquary/Trebuchet populate+read use real Source, deleted Fence/QM Bif:Override ternary + Reliquary SourceFromCache .hak sniff + Fence/Reliquary ShowCustom=true forces) + PR #2502 (#1485 MdlPartComposer wing/tail supermodel graft: Compose gained optional supermodels param; GraftSupermodel attaches wing/tail MDL subtree under body's named wings/tail connector bone (NOT root — root put wings at feet), scaled by WING_TAIL_SCALE, authored Bitmap preserved (override → grey wings), animations merged BY NAME into same-named body anim so one playhead flaps body+wing in sync (vs skeleton dedup-merge which would drop wing cwalkf); wings/tail loaded with supermodel anims so c_tail_brs-style inheritors flap) + PR #2500 (#2497 MTR texture0 diffuse resolution in TextureService — LoadTextureWithKind(resRef, materialName) overload + ResolveDiffuseCandidates pure helper + LoadMtr via MtrReader; renderer threads mesh MaterialName from UpdateTextures; [MTR] diagnostic logging. Forward-looking — zero .mtr in CEP/PRC HAKs, real CEP beetles carry no materialname + resolve bare-name DDS, beetle white-model already fixed by #1200; #2482 MTR-cause triage disproved. Spun off #2501 ErfReader.ReadMetadataOnly PRC loc-string boundary throw) + PR #2483 (#2477 ITP palette editor Milestone 3 — UI + Trebuchet host: PaletteEditorControl (single tree, blueprint leaves inline, virtual Uncategorized, TLK-resolved names), PaletteEditorHostViewModel save-on-move + per-type isolation + cross-tool FileSessionLockService check, PaletteNodeViewModel adapter, PaletteEditorLoader/PaletteContext disk bridge (skeleton NextUseableId seed, case-insensitive ext match — Linux glob lesson), BlueprintFileGateway format dispatch, FileBlueprint/SetBlueprintCategory VM ops, PaletteDeleteCategoryCommand. DESIGN REVERSAL: PaletteID authoritative for placement, drift concept removed, save reconciles tree to PaletteIDs. v1 reorganize-only; follow-ups #2484/#2485/#2486/#2488. Reliquary lacks FileSessionLockService #2493) + PR #2478 (#2476 ITP palette editor Milestone 2 — reorg core in Radoub.UI/Services/Palette: IBlueprintPaletteStore staging seam + pure PaletteReorgMutator (MoveBlueprint dual-write, MoveCategory cycle guard + ID preservation, AddCategory ID-retirement allocator, RenameCategory, RemoveCategory reparent-never-orphan, ReorderWithin, Classify drift/uncategorized) + PaletteSaveTransaction atomic N-file commit (stage→validate→replace, per-file .bak rollback) + PaletteEditorViewModel mutate-refresh-rollback wrapper + Uncategorized projection; 28 unit tests; M1 format layer was PR #2474, M3 = UI control/Trebuchet host/drag-drop/undo. Cross-platform test lesson: force file-IO failure with a directory target, not a file lock — POSIX unlink let Delete/Move succeed and only Linux CI caught it) + PR #2449 (#2434 fairy/pixie emitter fidelity: particle size = authored MDL size directly, removed model-radius multiply that crushed small creatures to specks (MDL units==render units, node.Scale=1.0); ParticleBillboard.QuadBasis honors Billboard_to_Local_Z; emitter transform samples active anim pose + AppearancePanel auto-plays cpause1 on HasAnimatedEmitters; oversized-emitter size clamp so stationary wing glow doesn't orb; Aurora's Billboard_to_Local_Z wing-blade render undocumented = research gap) + PR #2438 (#2430 ModelPreviewPanel — shared wrapper around ModelPreviewGLControl: transparent input overlay + rotate/zoom/reset bar + optional state selector; pure PreviewDragModeDecider for rotate-vs-pan; FindControl-cached named children since hand-written InitializeComponent leaves name-gen fields unassigned (startup-NRE fix); adopted by Reliquary, QM/Relique migration follow-up) + PR #2432 (#2395 particle emitter rendering: emitter controller parse binary+ASCII + texture-width 32→64 fix + Has*Mid presence flags w/ start-end midpoint default; Radoub.UI/Particles EmitterCompiler/ParticleSystem/ParticleRng ported from rollnw+nwn_mdl_webviewer MIT; billboard render in ModelPreviewGLControl.Particles.cs — additive/alpha/cutout blend, model-radius size scale, node-rotation emission, pre-warm; clock runs at idle on HasEmitterNodes. Follow-ups #2433/#2434/#2435) + PR #2420 (#2411 ItemPaletteExclusions + creature-filter toggle in ItemFilterPredicate/ItemFilterPanel + HAK source labels; #2416 PaletteCategoryComboBinder + ComboBoxHelper moved to Utils; #2413 BrowserSaveNotifier.NotifyOrAddAsync + FileBrowserPanelBase.SelectEntryByFilePath; #2415 ItemListView DoubleTapped→ItemOpenRequested + ShowEquipMenuItem/AddToBackpackHeader) + PR #2160 + PR #2157 + PR #2165 + PR #2204 + PR #2208 + PR #2209 + PR #2213 + PR #2214 + PR #2222 + PR #2225 + PR #2230 + PR #2283 + PR #2284 + PR #2288 + PR #2308 (SpellCheckService single-writer custom.dic) + PR #2315 (Marlinspike .nss content search #2314 + Radoub.Dictionary concurrency/color-token hardening #2264) + PR #2317 (MdlPartComposer #1735 — world-transform seam/bounds, no cache mutation, height-scaled seam threshold) + PR #2322 (FileBrowserPanelBase Copy/Rename context menu #2320 — FileBrowserOperations validation seam, FileCopied/FileRenamed/FileRenameRequested events, base owns copy + non-open rename, host owns open-file lock-aware rename) + PR #2326 (#2152 ThemeManager.ResolveEffectiveFontSize — SharedFontSize wins over theme fonts.size) + PR #2328 (#2291 PortraitBrowserWindow extracted to Radoub.UI driven by IPortraitBrowserContext; off-UI-thread thumbnail decode + generation-token cancel; all-asterisk padding skip) + PR #2330 (#2293 shared VariablesPanel + superset VariableViewModel — 5 GFF var types, panel-owned validation, ValueText raw-input keep/flag, float N.N, GridMaxHeight scroll, CanAdd gating, VariablesChanged dirty signal; 4 tools migrated) + PR #2345 (#2341 FilenameSearchProvider honors FileTypeFilter scope + BatchReplacePreview.SkippedNssContentMatches surfaces dropped .nss content matches) + PR #2352 (#2295 Radoub.UI.Undo undo/redo foundation — UndoRedoManager/IUndoableCommand/SetFieldCommand/RelayUndoableCommand, epic #2231; ExternalEditorService + RadoubSettings.CodeEditorPath cross-tool script editor) + PR #2364 (#2297 ExternalEditorService.ResolveResourcePath — generic ResRef→file resolution; ResolveScriptPath delegates; powers Reliquary Conversation→Parley dispatch) + PR #2365 (#2360 extracted pure ItemFilterPredicate / SearchBarCriteriaFactory / PickerSearchHelper test seams; ItemBrowserPanel source-checkbox AutomationIds) + PR #2377 (#2354/#2363/#2372/#2373/#2375/#2376 Reliquary epic follow-ups; ToolDispatchService settings-first DiscoverTool + `.utp`→Reliquary mapping) + PR #2387 (#2224 PendingChange.ComputedNewFieldValue replace-preview value; #2182 BoolToWarningBrushConverter) + PR #2394 (#2381 model-preview rendering sprint: PBR `_d` diffuse fallback #1755; TextureSourcePolicy source-tier texture preference + TextureSourceChanged warning #1758; softer lighting #1762; MdlPartComposer full-body-part subtree graft + MdlSkinNode-preserving clone #1989; skinning gap → epic #2400) + PR #2454 (#2180 BatchReplaceService.PreviewReplace preserveCase param → BatchReplacePreview/PendingChange/ReplaceOperation.PreserveCase; case-preserving content replace via Radoub.Formats CaseStyle at ReplaceInString chokepoint, mirrored in ComputedNewFieldValue, ResRef-gated) + PR #2465 (#2362 Utils/MenuStubAnalyzer — pure XAML lint flagging top-level Menu items with hardcoded IsEnabled="False" (disabled "Not yet implemented" stub anti-pattern); ignores bindings, non-menu controls, ContextMenu items; repo-walk characterization test pins current Manifest+Fence Undo/Redo stubs as #2231 guard; closes UI-wiring epic #2359) + PR #2466 (#2231 Sprint 1 — IUndoableCommand.Do()→bool + UndoRedoManager refuse-to-push in Execute AND Redo; new RecordedFieldEditCommand<T> for already-applied TwoWay-field edits; field-granularity policy = blueprint editors whole-field/no focus-guard, writing tools native text undo; variable undo deferred #2467) + PR #2525 (#2329 PortraitBrowserWindow.DedupeByResRef static guard — dedupes by ResRef (case-insensitive), collapses Race/Sex to -1 when duplicate rows disagree so a race/sex filter can't hide a shared portrait; called in LoadPortraitsFromContext before filter setup; contexts (QM/Reliquary) also dedupe at source. CreatePortraitItem thumbnail 32×40→64×80 for legibility) + PR #2545 (#2399 skinned-mesh deformation: new Radoub.UI/Services/SkinDeformer.cs (pure linear-blend skinning — BuildInverseBind = meshBindWorld·inverse(boneBindWorld), BuildSkinMatrix = inverseBind·boneAnimWorld, row-vector order; BlendVertex normalizes by total weight + returns untransformed vertex when influence-less, BlendNormal guards zero, HasInfluence gate; NaN-weight skip) + SkinMatrixBuilder.cs (per-slot bone resolve, prefers MdlSkinNode.BoneNodes refs over name lookup); Radoub.Formats SkinBoneResolver.cs + MdlBinaryReader.ResolveSkinBoneNames post-parse pass populates BoneNodeNames via depth-first NodeToBoneMap inversion; MdlSkinNode.BoneNodes new field; MdlPartComposer.BindSkinBonesWithinSubtrees binds grafted robe AND wing/tail skins to their own grafted bone clones (composite has duplicate bone names → global name lookup picks wrong bind → explodes under anim). ModelPreviewGLControl.UpdateMeshBuffers deforms skin verts via SkinDeformer, rigid-transform fallback for influence-less verts. Bind pose collapses to meshBindWorld (static unchanged); stored QBoneRefInv unused, inverse bind recomputed. TWO UAT-caught bugs fixed: matrix multiply ORDER (passes bind-pose/rigidity tests, distorts under anim — added order-sensitive test) + duplicate-bone resolution. Verified 0.00000 vs nwn_mdl_webviewer on real pfh0_robe005 walk pose. Snake #2126 / 4-leg #2139 reuse this under epic #2400) + PR #2553 (#2540 epic, mesh transparency pipeline: new MeshTransparency.cs pure classifier — AnalyzeAlphaProfile rgba→Opaque/Binary/Graded (≥5% soft-band [11,244]→graded), ClassifyMesh(alpha,hint,profile)→MaterialMode Opaque/Cutout/Transparent (Alpha<0.999→Transparent wins; else hint>0 + Binary→Cutout / Graded→Transparent; hint==0 ALWAYS opaque = #2507 _d-spec-alpha trap), SortBackToFront by hint asc then depth desc; 14 unit tests. MeshDrawCall carries MeshAlpha/TransparencyHint/Centroid; _textureAlphaProfile computed at UploadTexture, synced to _textureCache at every clear/remove. Two-pass draw: opaque+cutout (depth write on), then Transparent sorted back-to-front (centroid·m·view) with GL_BLEND SRC_ALPHA/ONE_MINUS_SRC_ALPHA + DepthMask off, state restored before particles. Shader meshMode/alphaThreshold(0.5)/meshAlpha uniforms; cutout discard, transparent outAlpha=texAlpha·meshAlpha. INFRASTRUCTURE ONLY — c_zod_rat (all meshes Alpha=1/hint=0) + dire-tiger mane (hint=0, cutout in _d alpha) carry no MDL signal so #2435/#2507 stay open pending MTR renderhint #2482/#2497. ModelPreviewGLControl now 1697 lines — split tracked #2127) + PR #2554 (#2544 epic, emitter visibility gate: MdlBinaryReader.TypeParsing decodes EmitterFlags bitfield→bools (P2P/AffectedByWind/Bounce/Random/Inherit/InheritLocal/IsSplat/InheritPart, rollnw EmitterFlag constants) + spawnType uint→string for ASCII symmetry. New EmitterAnimationGate.ShouldRenderAtRest(model,name) — placeable destruction emitters keyed to die anim (default-anim birthrate 0) silent at rest; reads default-anim birthrate, header fallback when no default anim; RebuildParticleSystems skips gated-off. Verified plc_a02 all-silent / plc_i05 flame-render+debris-silent / c_fairy unchanged. ParticleSizing.Resolve independent X/Y (NaN/neg→0), removed model-radius clamp; quad right/up baked per-vertex stride 13→19 enabling per-particle velocity modes; ParticleBillboard.QuadBasis adds WorldZ/AlignedWorldZ/VelocityAligned/Stretched + IsVelocityDependent. Followups #2555 fire-during-die, #2556 brazier off-state re-gate. ModelPreviewGLControl now ~1950 lines) -->

