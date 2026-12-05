# UE Asset Assessment: Stylized Dynamic Sky & Weather System

> DBOFF asset research note. Created: 2026-12-05.
> Scope: evaluate the UE5 asset as a visual/technical reference for a Godot 4.7.2 implementation. This is not an implementation or a claim that the asset has been imported or tested.

## 1. Verified sky-system information

Official Fab listing: https://www.fab.com/listings/167453a5-7fde-4bde-819c-1f3d497c7db6

The listing describes a stylized UE5 sky system with:
- Dynamic day/night and time-of-day control.
- Sky color curves for gradients, glow and fog.
- Multiple cloud layers, cloud flow, animation and evolution.
- Cloud lighting reacting to sun and moon.
- Weather transitions including clear, overcast, rain and thunderstorms.
- Runtime weather/time changes with smooth transitions.
- Ambient/weather sound effects, wind and lightning.
- Later custom weather states (examples listed: snow, acid rain, blood moon, volcanic ash and plasma storm).
- Multiplayer replication in the UE implementation.
- Stylized post-processing, moon phases, shooting stars/meteor showers, fake cloud shadows.
- The listing explicitly says it does not include landscapes, trees or ground foliage; it contains sky, lighting and sky-related effects only.

The Fab listing identifies the delivered format as Unreal Engine. UE Blueprints, materials/material functions, curves and runtime logic are not directly portable to Godot.

The asset description emphasizes performance and stylized 2D cloudscapes rather than requiring volumetric 3D clouds. A third-party technical summary lists 4 unique meshes, 15 materials, 49 material instances, 6 material functions, 84 curves and 99 textures (up to 8K); treat these counts as secondary-source metadata until checked against the purchased package.

## 2. Creator ecosystem: matching art assets

The official Fab page for So Stylized's Stylized MEGA PACK is:
https://www.fab.com/listings/f8b6394b-ce09-46b3-94f6-212d95804fff

Its official description says it bundles the creator's environment art and integrates it with the dynamic sky/weather system and stylized water. The included products are:
- Stylized Nature Volume 1
- Stylized Nature Volume 2
- Stylized Nature Volume 3
- Stylized Dynamic Sky & Weather
- Stylized Water

The environment-art description lists trees, logs, stumps, rocks, cliffs, bushes, flowers, vines, shells and assets from multiple biomes. It also describes landscape materials for cliff/grass generation, Runtime Virtual Texture-based ground blending, drifting vegetation effects, foliage interaction, camera/player occlusion and spatial foliage culling. These are UE-side material/Blueprint workflows and should be considered reference implementations, not portable Godot functionality.

The Stylized Water component is described as providing displaced waves, underwater effects, player-reactive ripples, multiple styles, spline-based rivers, waterfalls and underwater post-processing. It is designed to react to the creator's sky/time/weather system.

Official source:
- Stylized MEGA PACK: https://www.fab.com/listings/f8b6394b-ce09-46b3-94f6-212d95804fff
- Stylized Dynamic Sky & Weather: https://www.fab.com/listings/167453a5-7fde-4bde-819c-1f3d497c7db6

Assessment for DBOFF:
- Nature Volumes 1-3: high-priority sources for trees, rocks, ground vegetation and biome props. Inspect each volume's actual meshes, texture maps, LODs, collision and license before acquisition or migration.
- Stylized Water: high-priority visual reference for rivers, waterfalls, wave motion and shoreline/water interaction; recreate shaders and interaction in Godot.
- Mega Pack: most complete creator-matched collection and likely the simplest way to obtain a consistent visual family. Compare its current Fab price and license against buying only the needed individual products; price is not verified in this note.
- The pack's UE landscape materials, RVT blending, foliage interaction/occlusion, Blueprint logic and Niagara/particle features must be rebuilt or replaced for Godot. Do not assume the UE environment workflow migrates as a working system.

## 3. DBOFF fit

This creator ecosystem is a strong visual reference for DBOFF because it combines stylized cloud layers, animated cloud flow/evolution, day/night color transitions, fog/atmospheric gradients, weather states, vegetation, rocks, biome props and stylized water.

Existing DBOFF direction to preserve:
- Godot 4.7.2, Forward+; target must remain practical on an RTX 3050 Laptop and lower-end hardware.
- Bright, hand-painted/animation-film atmosphere; blue layered distance, soft volumetric-looking but non-photorealistic clouds, clear light/shadow separation.
- Prefer low-overhead procedural/multilayer cloud rendering; avoid expensive volumetric ray marching, many cloud meshes/particles, and frequent radiance updates.
- Weather is a client-side visual state, not a gameplay-stat or fairness modifier; avoid adding unnecessary server requests.
- Existing DBOFF work has used OpenDBO's field/environment presets and sky modes as a reference. Historical audit reports describe a two-layer cloud dome and sky presets; those claims still require confirmation against current source files before implementation decisions.

## 4. Recommended migration boundary

Do not attempt to port the UE plugin or Mega Pack wholesale. Use them as a design and content reference, then implement a Godot-native system.

Potentially reusable after checking package license and file formats:
- Source cloud/sun/moon textures and other ordinary image assets.
- Static meshes and simple geometry, if exportable.
- Source texture maps for vegetation, rocks, props and water masks.
- Curve key values and preset color/weather data, transcribed into Godot Resources/Curve/Gradient data where appropriate.
- Audio files, subject to format and license checks.

Must be recreated/adapted:
- UE Blueprints and event/state logic.
- UE material graphs and material functions as Godot shaders/materials.
- Runtime Virtual Texture landscape blending.
- Time-of-day controller and smooth interpolation.
- Weather state machine, transitions and parameter blending.
- Cloud animation/evolution and cloud lighting response.
- Fake cloud-shadow technique.
- Stylized Water shader, underwater post-process, spline river workflow and interaction logic.
- Foliage interaction, occlusion and spatial culling.
- UE-specific post-process and fog integration.
- Niagara effects as Godot particles/shaders/animation.
- Multiplayer replication is not needed for the first DBOFF port; if ever needed, replicate a compact weather/time state rather than porting UE networking.

## 5. Suggested DBOFF implementation concept

Use one local EnvironmentController with data-driven presets:
- Time state: normalized time/clock, sun direction, sky gradient, ambient color/energy, fog color/density.
- Weather state: clear, overcast, rain, thunderstorm, snow (only where regionally appropriate), plus extensible custom states.
- Cloud state: layer visibility, tint, opacity, flow speed/direction, coverage and evolution parameters.
- Effects: rain/wind/lightning visuals and local ambience audio.
- Water state: surface style, wave amplitude/speed, shoreline tint, underwater visibility and interaction radius.
- Biome state: region-specific vegetation/rock/prop sets and density controls.
- Transitions: interpolate between presets; do not abruptly replace environment parameters.
- Region binding: load a region preset locally from existing field/zone data; no server polling or server authority for visual weather.

Rendering priority:
1. Preserve a low-cost 2D/multilayer cloud approach.
2. Reuse Godot's native Sky/Environment where compatible with the existing scene.
3. Validate static meshes and texture maps from the Nature volumes before building new content.
4. Add water and fake cloud shadows only after validating cost and visual benefit.
5. Keep volumetric clouds and expensive real-time GI out of the baseline path.

## 6. Evidence gaps / files required before a port assessment

Not yet available in this conversation:
- The actual purchased/downloaded UE asset project(s), including the sky system and any Nature/Water packs, or complete asset folders.
- Included documentation and changelogs for the exact installed versions.
- Screenshots or source inspection of Blueprint graphs, material graphs, curves, landscape materials, water materials and texture settings.
- Exact version/engine compatibility from the user's Fab library (the public listings identify UE5, but exact installed package versions need confirmation).
- Current DBOFF source files for world_skybox.gd, its shaders, the environment controller/preset loader, world_scene_driver.gd, relevant environment JSON/data, water/terrain rendering scripts and project.godot settings. The GitHub code search index is unavailable, and historical MD reports alone are not current implementation evidence.
- Current runtime captures and performance baselines for DBOFF sky, terrain, foliage and water rendering.

Until these are inspected, no claim is made about direct asset extraction, exact shader equivalence, performance on the target GPU, or compatibility of individual textures/materials.

## 7. Current conclusion

The creator's Stylized MEGA PACK is the most coherent matching art collection found: three Nature volumes, Dynamic Sky & Weather, and Stylized Water. For DBOFF, prioritize auditing Nature meshes/textures and sky/cloud source textures, then rebuild the UE-specific systems in Godot. The Mega Pack is a coherent acquisition candidate, not an automatic technical port. Start with environment meshes/materials and clear/overcast cloud rendering; add water, rain/thunder/audio and interactive foliage after the baseline is stable.

## 8. Unity edition cross-check (2026-12-05)

A separate Unity Asset Store listing by the same creator exists:
- **Stylized Nature & Environment MEGA PACK (Unity)**: https://assetstore.unity.com/packages/3d/environments/stylized-nature-environment-mega-pack-326646
- Official listing metadata identifies Unity 2022.3.58f1 and URP compatibility; Built-in and HDRP are listed as incompatible. The listing is a Unity environment/nature pack, not evidence that the Dynamic Sky & Weather system has a Unity port.
- The creator's public site and promotional video announce the Nature/Environment assets for Unity. The creator's Fab seller catalog separately lists the Unreal Stylized MEGA PACK and the original Dynamic Sky & Weather product; no Unity listing for that sky/weather system was found in this check.

**Important distinction:** So Stylized's nature/environment assets have a Unity edition, but the specific Stylized Dynamic Sky & Weather system previously assessed here is still only verified as an Unreal Engine product. Do not assume the Unity Nature MEGA PACK includes the sky/weather system or that its Unity materials and setup are equivalent to the Unreal bundle.

Evidence checked:
- Unity Asset Store listing: https://assetstore.unity.com/packages/3d/environments/stylized-nature-environment-mega-pack-326646
- Creator's So Stylized site: https://sites.google.com/view/sostylized/home
- Creator's Unity announcement: https://www.youtube.com/watch?v=IctATZCuI_c
- Creator's Fab seller catalog: https://www.fab.com/sellers/So%20Stylized

This is a catalog-level verification only; package contents should still be checked in the actual downloaded Unity package before making an acquisition or migration decision.

## 9. Unity Asset Store search results (2026-12-05)

A direct Unity Asset Store search found the following relevant listings. Prices below are the page prices observed during this check and may change by region, sale or tax.

### Same creator: So Stylized
- **Stylized Nature & Environment MEGA PACK (Unity)**: https://assetstore.unity.com/packages/3d/environments/stylized-nature-environment-mega-pack-326646
- Current listing showed USD 34.50 sale price (regular USD 69), 1,021.7 MB, 646 meshes, 677 prefabs, 213 textures, 15 shaders and 212 material variants. It includes a stylized sky sphere, stylized water, waterfalls, sandfalls, background mountains, trees, rocks and extensive foliage/biome props. Unity 2022.3.58f1; URP compatible, Built-in/HDRP not compatible.
- **Correction/clarification:** this Unity Mega Pack does include a stylized sky sphere and stylized water. However, the listing does not establish that it includes the full Dynamic Sky & Weather feature set from the Unreal product (time-of-day/weather state machine, multi-layer cloud evolution, weather transitions, lightning/audio, etc.). Treat it as environment art plus sky/water visuals, not as a verified Unity port of the full UE weather system.

### Unity weather/sky alternatives
- **COZY: Stylized Weather 3**: https://assetstore.unity.com/packages/vfx/shaders/cozy-stylized-weather-3-271742
  - Observed USD 25 sale price (regular USD 50), 363.5 MB, version 3.6.23, released 2026-09-04. Listing states Built-in, URP and HDRP compatibility (Unity 2022.3.62f1). It is explicitly stylized and has a broad ecosystem of extensions/integrations. This is the strongest initial candidate to inspect for stylized weather controls, but it is not the same creator/product as So Stylized's UE system.
- **Easy Weather | Volumetric Clouds, Weather & Day Cycle**: https://assetstore.unity.com/packages/tools/particles-effects/easy-weather-volumetric-clouds-weather-day-cycle-344706
  - Observed USD 69.99, 300.4 MB, version 1.0, released 2026-10-06. Unity 6.3.17f1 URP only (Built-in/HDRP not compatible). Listing describes day/night, layered 2D and generated 3D clouds, fog, rain/snow/storm presets, scheduling, audio and events. Newly released with insufficient ratings at time checked; evaluate maturity cautiously.
- **Altos - Volumetric Clouds, Skybox, and Weather for Unity URP**: https://assetstore.unity.com/packages/vfx/shaders/fullscreen-camera-effects/altos-volumetric-clouds-skybox-and-weather-for-unity-urp-221227
  - Observed USD 45, version 7.18.0, released 2026-08-17; Unity 2021.3, URP. Describes animated clouds, weather simulation and dynamic skybox. Its volumetric emphasis may be less aligned with DBOFF's preference for inexpensive, painterly multi-layer clouds.
- **Procedural Stylized Sky**: https://assetstore.unity.com/packages/vfx/shaders/procedural-stylized-sky-304416
  - Observed USD 14, Built-in/URP/SRP/Unity 6 compatibility; stylized customizable skybox shader, cloud parameters and a small day/night adjustment script. Listing says update 1.1 added a weather system. More limited in scope than a full environment/weather controller.

### DBOFF evaluation order
1. Inspect So Stylized's Unity Mega Pack first for reusable static meshes, textures, sky sphere and water art. Its listing confirms a substantial content library, but actual Unity package files are still needed to verify exportability and texture/material quality.
2. Inspect COZY 3 for the closest readily available stylized weather authoring workflow; do not assume its shaders or scripts can be ported directly to Godot.
3. Compare Easy Weather only if its layered 2D cloud mode can be used without enabling costly volumetric clouds; verify performance and maturity in a demo project.
4. Treat Altos and other raymarched/volumetric solutions as lower priority until measured on the target GPU.

These are Unity catalog-level findings only. None of these Unity packages has been imported or benchmarked in DBOFF/Godot. The package contents, license terms for extracted/reused content, and Godot conversion effort remain to be verified.

## 10. Expanded official Unity listing description (2026-12-05)

The Unity Asset Store listing has a full public description, not just catalog metadata. Verified details:
- The publisher describes it as **over 650 assets**, with two large demo maps (forest and desert) plus an overview map, spanning forest, snow and desert environments.
- The creator explicitly advertises a **free demo** so buyers can inspect appearance and runtime performance before purchase.
- Performance claims: low-poly assets, custom LOD meshes on every tree, up to four LODs on some trees, and frequent LOD materials; the listing says settings can be tuned using the documentation. These are publisher claims, not an independent benchmark.
- Appearance settings can be adjusted for different looks, color palettes and styles.
- Sky and water: hand-painted-cloud stylized sky sphere; efficient stylized water material with fake caustics.
- Listed content includes oak/birch/bamboo/fir/pine/maple/knotwood/China pine/palm/desert palm/windswept/banana/yucca trees; cacti; grasses, flowers, ferns, bushes, lily pads, coastal ivy; multiple rock families, cliffs and background mountains; plus waterfalls, sandfalls, shells and starfish.
- Technical listing: 646 meshes; approximately 5,000 polygons on trees and up to 26,000 maximum; custom LODs (up to 4 on some trees); 677 prefabs; 213 textures; textures up to 4K except sky up to 8K; 15 shaders; 212 materials/variants. Rocks use world-aligned mapping; trees have UV mapping.
- Compatibility: Unity 2022.3.58f1, URP required; Built-in and HDRP are marked incompatible. The publisher additionally reports testing with Unity 6.3 LTS.
- Package size 1,021.7 MB; version 1.0; latest release shown as 2025-11-06.
- The creator's announcement video specifically warns not to mix Unreal and Unity media/documentation because the engines support different features.

Official listing: https://assetstore.unity.com/packages/3d/environments/stylized-nature-environment-mega-pack-326646
Official alternate Unity Marketplace page: https://marketplace.unity.com/packages/3d/environments/stylized-nature-environment-mega-pack-326646
Creator announcement: https://www.youtube.com/watch?v=IctATZCuI_c

**DBOFF interpretation:** the public description is sufficient to confirm a large, optimized stylized environment content pack with a hand-painted-cloud sky sphere and water material. It does not describe a full dynamic weather controller. The listing links a free demo and documentation; those should be inspected before buying. No actual Unity package or documentation archive has yet been supplied for a source-level migration audit.


## 11. User-owned Unity package confirmation (2026-12-05)

The user confirmed that the purchased product is **Stylized Nature & Environment MEGA PACK (Unity), version 1.0, URP edition**. Treat this as the actual package under investigation for the Godot migration assessment. Do not substitute the creator's Unreal Engine edition or infer Unity package behavior from UE Blueprints/materials.

Current evidence remains catalog-level. To perform a source-level audit, the following user-provided files are still needed:
- The downloaded Unity Asset Store package or its extracted complete folder for version 1.0 URP.
- The package's included documentation and any demo project/files.
- If available, screenshots or captures of the demo scenes running in Unity URP.

Until those are supplied and inspected, the listed counts and feature descriptions remain publisher/catalog claims; actual prefab dependencies, shader graphs, texture formats, LOD setup, sky sphere behavior, water implementation and exportability to Godot remain unverified.


## 12. Clarification: Unity 1.0 URP sky/water versus dynamic weather (2026-12-05)

For the user's purchased Unity 1.0 URP edition, distinguish environmental content from a weather simulation system:
- Confirmed by the Unity listing: stylized sky sphere with hand-painted clouds; stylized water material with fake caustics; waterfalls; rainbows; snow-related environment assets/variants.
- Not established by the Unity listing: a time-of-day controller, day/night cycle, dynamic cloud evolution, rain/snow precipitation simulation, weather presets/state machine, smooth weather transitions, thunder/lightning controller, or weather audio.
- Therefore, describe the pack as containing **sky and water presentation assets**, not a verified dynamic weather system. Snow variants and rainbows are environmental assets and do not prove dynamic weather simulation.
- This distinction is based on the public Unity 1.0 listing; the downloaded package may contain additional undocumented behavior, which must be checked in its actual files and documentation.

Official Unity listing: https://marketplace.unity.com/packages/3d/environments/stylized-nature-environment-mega-pack-326646


## 13. Godot port difficulty estimate (2026-12-05)

The UE5 Stylized Dynamic Sky & Weather system should be treated as a **medium-to-high difficulty native recreation**, not a direct engine/plugin conversion. Its visual scope is achievable in Godot 4.7.2, but UE-specific runtime logic and rendering graphs must be translated or redesigned.

Indicative subsystem estimates (engineering judgment before source inspection; not measured implementation effort):
- Sun, moon, stars and basic sky presentation: low.
- Sky gradients, atmospheric/fog color response: medium.
- Layered stylized 2D clouds, scrolling, coverage and evolution: medium-to-high.
- Day/night clock and curve-driven interpolation: medium.
- Weather presets and state transitions: medium.
- Cloud lighting response and fake cloud shadows: high.
- Rain, wind, lightning, particles and ambience audio: medium.
- UE-specific post-processing/material functions: high where visual parity is required.

The main migration cost is not static content. It is reconstructing UE Material/Material Function graphs as Godot shaders, Blueprint event/state logic as GDScript or Resources, and Niagara effects as Godot particles/shaders/animation. UE Curve values may be transcribed into Godot Curve/Gradient resources or equivalent data, but behavior and interpolation must be verified.

Recommended DBOFF strategy:
1. Extract and audit reusable source textures, meshes, audio and curve/preset data, subject to the asset license.
2. Rebuild a minimum viable Godot sky: sky gradient, sun/moon, two or more inexpensive cloud layers, and time-of-day interpolation.
3. Add weather presets (clear, overcast, rain, thunderstorm) and smooth parameter blending.
4. Add cloud lighting/fake shadows, lightning and audio only after the baseline is stable.
5. Keep weather client-side and region-preset-driven; do not port UE multiplayer replication for the initial DBOFF implementation.
6. Prefer layered 2D clouds and Godot-native Environment/Sky features over volumetric ray marching, in line with DBOFF's RTX 3050 Laptop and lower-end hardware targets.

This is a planning estimate, not a source-level port estimate. Exact effort, shader fidelity, asset extraction and performance cannot be judged until the actual UE5 project, documentation, Blueprint graphs, material graphs and curves are inspected.

### Missing source files for a reliable estimate

Still required:
- Complete downloaded UE5 Stylized Dynamic Sky & Weather project/content folder.
- Its matching documentation and changelog/version information.
- Blueprint graphs for the main sky/time/weather controllers.
- Material and Material Function graphs for sky, clouds, cloud shadows and atmospheric effects.
- Curve assets and weather/time presets.
- Niagara systems or other effect assets used for rain, wind, lightning and ambient effects.
- Current DBOFF sky/environment scripts and shaders, project.godot rendering settings, plus a runtime capture/performance baseline.

Without these, this section remains an architectural estimate rather than a verified conversion plan.
