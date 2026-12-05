---
name: roblox-stud-builds
description: Design and finish Roblox studded voxel maps, buildings, props and modular kits in Studio or Luau. Use for biome and landmark blockouts, Resurface Universal materials, reusable assemblies, and visual QA for seams, supports, silhouettes and interaction clearance.
---

# Roblox stud builds

Build a clear silhouette from chunky forms, then use real construction depth, inset studs and a small number of strong accents. The asset should read at the game's normal camera distance and hold up as the player approaches it.

1. **Read the place.** Identify the intended Studio place or source model and the cameras, routes and interactions it serves. Measure an avatar, relevant clearances, neighboring builds, the ground plane and the kit pitch. Read the project's vault or build sources when available. Use [the reference atlas](references/visual-references.md) to compare a relevant wide view with its assembly and detail shots. Use comparable builds across the atlas to identify a technique that transfers to the current setting.
2. **Block out structure and traffic first.** Establish the footprint, front, height, access, basic elevation and a recognizable outline. For terrain, build a cross-section and check the approach before dressing it. Put practical supports, recesses, roof returns and service clearance into the silhouette while the model is easy to change. [Construction recipes](references/construction-recipes.md) shows how the map's buildings, fixtures, rocks, foliage and terrain are assembled.
3. **Reuse or define a kit.** Inspect existing model pivots, proportions, materials, snaps and behavior before adapting them. Preserve the kit's interface for its callers. Derive both sides of a join from the same edge, and define a small set of interchangeable structural parts, trim, accents and palettes where there is actual repetition. [Modular kits](references/modular-kits.md) covers floor datums, shared corners, openings, sockets and a worked kiosk.
4. **Set the material hierarchy.** Use Resurface **Universal** for the physical stud finish when the user or project calls for it. Select the right material scale for the surfaces you have, and keep deliberate surface contrast around readable labels, transparent parts and light sources. [Studs, palettes and depth](references/art-direction.md) covers the plugin workflow, exact MaterialVariant settings, migration and troubleshooting.
5. **Verify a representative build, then the placed result.** Check one hard joint at a raking angle, the less-visible sides, the real approach and the rotated or resized kit variant that matters. Walk functional apertures and interaction areas at avatar scale when playtest is available. [Build QA](references/inspection.md) gives the specific checks and what each catches.

Keep authored assets inside the project's intended source and Studio boundaries. A camera-only reference pass can run in Edit mode. Preview new models in a scoped container or the project's normal authoring path. Distinguish viewport inspection from playtesting and confirm which was performed.
