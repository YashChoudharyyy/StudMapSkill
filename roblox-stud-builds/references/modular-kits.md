# Modular kits and assembly

## Choose the kit form

| Situation | Use |
|---|---|
| Existing project kit matches the scale and look | Reuse it. Inspect a placed sample, original source, materials, pivot, bounds and join points. Check whether a prefab is linked to a package before changing its source. |
| Repeated pieces with a few fixed sizes | Make named model prefabs you can clone and place with PivotTo. Keep the source separate from placed copies. |
| Many spans, tier sizes, palettes or seeded variants | Use Luau factories with explicit dimensions, a local CFrame, named palette roles and options for the differences that matter. Build off-scene, set the pivot, then parent the finished model. |
| One bespoke asset | Build a custom shell. Reuse common windows, brackets or footings wherever they fit. |

When using an imported kit, check its provenance, scripts, texture access and scale in a preview. Keep the pieces and behavior the build needs.

## Make pieces join predictably

- Pick a local convention for the family. A good default is ground at local Y=0, front facing -Z, widths along X. Use a ground-center pivot for freestanding models, a bottom-center pivot on the mounting plane for doors, and an endpoint or center pivot with named endpoints for spans. A Model with a PrimaryPart uses that part's pivot. Verify the effective pivot via GetPivot and PivotTo, including a 90-degree rotation.
- Give mating surfaces shared dimensions, grid increments and datum planes. Document each piece's local footprint, required mounting plane and orientation, end points, clearances and collision behavior. Use named Attachments or explicit local CFrames for repeated snap points. For two frames authored to align, use `target.WorldCFrame * sourceLocalCFrame:Inverse()` as the new model pivot, where `sourceLocalCFrame = model:GetPivot():ToObjectSpace(source.WorldCFrame)`. Apply a deliberate rotation if both attachment normals were authored to point out of the joint.
- Derive lengths and offsets from the same edges. Given `lo` and `hi` in local coordinates, a block has `Size = hi - lo` and `CFrame = origin * CFrame.new((lo + hi) / 2)`. For a floor at height `top`, its center Y is `top - thickness / 2`. Snap anchor points and critical edges. A half- or whole-stud structural grid and a finer trim increment work when the project has no grid convention. Keep derived centers exact.
- Assign every corner to one span or one corner piece. End rails at the post faces, leaving the gate clear. For posts of width `p` centered on `a` and `b`, the rail spans `[a + p/2, b - p/2]` along the run. For a clear gate of width `g`, center its posts at `±(g + p)/2`. Use the same span math for glazing between jambs. For 90-degree corners, build both runs from the same corner location with a single corner post.
- Build playable openings out of the shell. Split walls into left and right bays plus a header, or use a prefab with a true void. Give the sill, door leaf, window or trim a deliberate reveal or seat. A sealed decorative window can sit on a backing plane if it reads correctly from all accessible sides.
- Let structural pieces share an exact boundary where they meet. Give applied trim real thickness or recess so exposed faces occupy distinct planes. A concealed join may interlock if neither render nor collision is affected. Include exposed backs, corner returns, eave ends and undersides.
- Reserve paths, doors, prompts and camera corridors before scattering props or repeating a module. Use transformed bounds to reject collisions with nearby assets, then use exact sockets or intended footprints for tight fits. Ground each asset on its actual support surface. Seed random selection when reproducibility matters, and vary silhouette or staging purposefully.

## Worked example for a waterfront kiosk

These dimensions are a starting point for a roughly 5–6 stud avatar. Adjust the full kit together for different proportions. The entry remains open and faces the path.

| Part | Local layout in studs |
|---|---|
| Footing | X -8 to 8, Z -6 to 6, Y 0 to 0.75. The top is the interior floor. |
| Front opening | X -2 to 2, Y 0.75 to 7.25. Front wall occupies Z -6 to -5.5. The two front bays end at X -2 and begin at X 2. |
| Front header | X -8 to 8, Y 7.25 to 8.75. Keep the same front wall depth. |
| Rear and side walls | Rear spans the full width at Z 5.5 to 6. Side walls sit at X -8 to -7.5 and X 7.5 to 8. They take Z -5.5 to 5.5 and meet the front and rear faces. All run from Y 0.75 to 8.75. |
| Roof | Start at Y 8.75. Extend the footprint about a stud beyond the wall planes. For a stepped gable, shrink the depth of each course symmetrically toward the ridge and start it at the previous course's top. Give the edges fascia and the top a ridge cap. |
| Entry surround | Use a pair of studded jambs just outside the clear X limits and a lintel above the clear Y limit. Put hinges or a sign bracket on the surrounding frame. Ground the entry with a tread or ramp if the approach needs it. |
| Side feature | Recess a service window with a projecting sill, framing and a darker pane or interior. Use visible brackets under its counter or awning. Keep the counter clear of the main route. |

Build the shell first, then test a rotated copy and a longer variant with a repeated side wall bay. Reuse the door surround, window, awning bracket and roof end caps. Colors and signs can make a second stall distinct while the joins stay the same. Test the clear opening with the real character and camera.


## Decide how a kit can vary

| Kit | Keep stable | Expose as options |
|---|---|---|
| Fence | Ground plane, post width, cap overhang, rail heights, local face direction | Run length, opening width and position, end or corner post, paint palette |
| Stall | Post sockets, floor and canopy datums, rear rail connection, counter working side | Stripe count, colorway, width range, label, separate interaction pad |
| Landmark facade | Wall plane, floor datums, safe aperture and corner returns | Bays, roof tier heights, framed window, doorway insert, side wing |
| Terrain band | Continuous shoreline and shared heights at chunk edges | Terrace depth, cap silhouette pattern, regional color and nonblocking prop mix |
| Prop family | Ground pivot and support footprint, kit material roles and default dimensions | Seeded shape variant, yaw, a narrow size range and a region palette |

Write the connector and collision conventions beside the kit entry point. For a resized kit, derive repeat count and remainder from the requested span before placing parts. Group fixed end caps separately from repeated middles. Authored pixels, trim bands and sturdy apertures should retain their visual or gameplay thickness when resizing.

Use one test row to prove reuse. Join two runs, turn a corner, leave a gate opening, and rotate the whole row. Compare the side silhouette of a reused module with the screenshot of the real build. Recover the construction method from the reference rather than copying a section that was never intended to be seen.

For segmented curves such as the ring and candy cane, compute points about a common center. Place each segment at the midpoint between its two points and aim it along the chord. Continue the stripe phase across bends. Set only the intentional gap for dashed variants, then inspect the widest interval from above and at avatar height. The examples in [hub details](atlas-hub.md) use visible rings whose proportions follow each fixture.



### Dimension the envelope and clearance

Label measurements by what they bound. If the requested maximum width or length is the complete build, measure the roof overhang, caps, braces and protruding trim with the shell. Record the footprint and overall bounds separately. Measure gate and door clearances from the final inner trim and any gameplay collider, using the lowest overhead obstruction and the narrowest side-to-side point. Record the visual ring and interaction volume independently when their sizes differ.
