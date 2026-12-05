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
