# Build QA

## Gallery checks before repetition

Place representative models against a contrasting background with an avatar and a simple floor. Include a joined pair, an outside corner, a gate or opening, and one rotated copy where relevant. Test the smallest and largest supported spans. Capture a front three-quarter view, side or back, the intended gameplay view and a raking view along critical joins. Inspect undersides when accessible.

| Failure to look for | Check and fix |
|---|---|
| Hairline gaps, floating feet, open roof ends | Look for background light at shallow angles. Compare mating face positions in the same local frame. Derive both sides from one edge or snap point. Include diagonal roofs, ramps and stepped corner transitions. |
| Flicker or striped seams | Move the camera along visible layered surfaces. For rigid blocks, flag pairs of exposed faces with nearly matching normals and plane offsets whose projected areas overlap. Compare face polygons for rotations outside a shared grid. Separate the visible planes or remove the buried duplicate. |
| Parts cutting into neighbors | Use a world bounding-box check for broad placement, then inspect the actual join. Box checks can overreport on rotated or irregular shapes. Inspect wedges, unions, meshes and clear glazing visually or with appropriate shape checks. |
| Openings that look usable but block the player | Walk both directions using the real avatar and look for invisible hulls, glass across doors, rail gaps and thin ledges. Check prompt approach and camera clearance. Inspect collision geometry when a mesh blocks unexpectedly. |
| Kit works only at one rotation or scale | Place from the recorded pivot, rotate the model, snap it to a neighbor, and check whether all intended joins still match. Measure clear width and height again for the smallest and largest supported sizes. |
| Stud texture looks wrong or is missing | Compare facing planes, small pieces and distant sections under actual lighting. Confirm the variant exists, materials match and assets are accessible in the target place. |
| Flat silhouette or noisy detail | Compare the close-up to the normal camera distance. Check hierarchy, support geometry and rear and side finish. If surface noise competes with the outline, simplify detail and strengthen the main volumes. |

A coplanar scan finds likely render conflicts. It can miss gaps and rotated or non-box faces, so pair it with a measured join check and a moving-camera inspection. For large maps, scope scans to the asset, nearby neighbors or per-section batches. An exact face-to-face structural join uses opposite normals and is expected.

## Integration checks

- Walk the main approaches, gates, stairs and stalls. Confirm decorative collision, query and touch are disabled where their behavior is unnecessary. Keep gameplay colliders, prompts and rays working. Anchor static geometry and configure moving assemblies consistently with the project's runtime.
- Inspect the build from the experience's actual cameras. Check props behind the player, shadows, transparent layering and anything crossing the camera path. If the world streams, check a stream-out and return for key assemblies and interactions.
- For repeated scenery, count instances and lights per copy and estimate the full placement total. Reduce hidden or distant geometry, tiny shadows, and low-value emitters before cutting visible structure. Use the project's existing streaming and LOD approach. Test at the target camera and device profile when available.
- Re-run the same checks on the corrected asset and one placed copy. Leave a named model or generator with stable pivots and parent paths. Report the validation actually performed and anything that still needs a gameplay or device pass.


## Capture evidence that answers a build question

- **Approach** at the intended camera height for focal point, route and collision cues. **Front three-quarter** at rig scale for relative depth and entry. **Back or above** for roof returns and support. **Raking detail** where two planes meet. Add another view only if it shows a different feature or risk. The [reference atlas](visual-references.md) has examples of each.
- Measure a suspect junction and take a close screenshot with surrounding context. Surface pattern discontinuity can look like a gap at one angle. View the same joint backlit or shallow and compare the actual planes. If a trim clips, fix the trim plane or its slot first and keep the wall dimension as the datum.
- For tile, checker or panel floors, check far and very near views. If the camera shows changing stripe or shimmer as it moves, inspect coplanar decoration and the tile UV rhythm separately. A 2D screenshot gives the location to inspect. Movement is required to verify a flickering seam.
- When a build is geometry-only in Edit mode, it can still be visually checked from the target height. Report runtime gates, touch triggers, streaming and collision independently. Verify them in a playtest when they are part of the current deliverable.
- If an atlas detail shows an intentional exposed seam or a historical defect, reason from what the shot demonstrates and let the active project's scale, accessible faces and requirements drive the final assembly.
