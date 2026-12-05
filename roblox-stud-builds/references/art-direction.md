# Studs, palettes and depth

## Apply Resurface Universal studs in Roblox Studio

1. Install [Resurface from the Creator Store](https://create.roblox.com/store/asset/5070921519) if needed. When you add it through the website, install it in Studio from **Toolbox → Inventory → My Plugins**. Open **Plugins → Resurface**.
2. Open the surface picker and choose **Universal** for the inset-square pattern. Turn on **All Faces**, then enable **Use MaterialVariants** in the plugin's settings or **MaterialVariants** in the contextual toolbar. If Studio opens the classic surface menu first, use **Show Widget** to reach the current controls. The **Studs** option uses a different pattern. [Resurface picker and settings](https://github.com/cxmeel/resurface-plugin/tree/main/src/Frontend/Widgets)
3. Try one opaque solid in the viewport. Then select the intended solid parts in Explorer and use the plugin's **Selection** button to apply Universal to all of them. Selecting a model includes its descendant parts, so for mixed-material kits select the structural parts or their own subgroup. Keep existing glass, neon, panes and signage out of that batch. [Resurface selection workflow](https://github.com/cxmeel/resurface-plugin/blob/main/src/Frontend/Widgets/ContextualToolbar.luau)
4. In Explorer, find the resulting **MaterialVariant** under **MaterialService**. In Properties, confirm the test part's **Material** is **Plastic** and **MaterialVariant** is the name of that instance. Resurface can create a variant called `Universal` or reuse one with another name. Use the actual name for the rest of the kit. Tint with **Color** and visually check the top and vertical faces in the scene's lighting. [Resurface application code](https://github.com/cxmeel/resurface-plugin/blob/main/src/ResurfaceApi.luau)

### Use the same finish in Luau builders

Use the matching MaterialVariant from the place or create one once from the plug-in's Universal settings. It uses Plastic, color map `rbxassetid://10509840768`, normal map `rbxassetid://10509840812` and **2 studs per tile**. For small props that need finer studs, give a separate variant its own name and try 0.75 studs per tile. Keep a copy of the chosen MaterialVariant when moving a kit between places. [Resurface Universal settings](https://github.com/cxmeel/resurface-plugin/blob/main/src/Assets/MaterialVariants.luau)

```luau
local function getUniversalStuds(): MaterialVariant
	local materialService = game:GetService("MaterialService")
	local colorMap = "rbxassetid://10509840768"
	local normalMap = "rbxassetid://10509840812"
	local tileSize = 2

	for _, candidate in materialService:GetDescendants() do
		if
			candidate:IsA("MaterialVariant")
			and candidate.BaseMaterial == Enum.Material.Plastic
			and candidate.ColorMap == colorMap
			and candidate.NormalMap == normalMap
			and candidate.StudsPerTile == tileSize
		then
			return candidate
		end
	end

	local baseName = "Resurface Universal"
	local name = baseName
	local suffix = 2
	while materialService:FindFirstChild(name, true) do
		name = baseName .. " " .. suffix
		suffix += 1
	end

	local variant = Instance.new("MaterialVariant")
	variant.Name = name
	variant.BaseMaterial = Enum.Material.Plastic
	variant.ColorMap = colorMap
	variant.NormalMap = normalMap
	variant.StudsPerTile = tileSize
	variant.Parent = materialService
	return variant
end

local studs = getUniversalStuds()

local function applyStuds(part: BasePart)
	part.Material = studs.BaseMaterial
	part.MaterialVariant = studs.Name
end

-- In the solid-part factory, call applyStuds(part) before parenting the part.
```

Assign studs by material role so smooth accents keep their finish. A normal map gives relief without one instance per stud. Check that the texture renders in the target place and from a normal camera distance. A preload result alone cannot confirm the rendered result.

Keep glass, neon cores, emissive panes and readable sign faces smooth where that supports material contrast. Use the project's treatment for water. Where two-tone tiling is part of the style, use a shared pitch and origin across continuous surfaces and keep the value difference subtle. If using overlay tiles, give them their own visible plane, clip them to the intended face and disable unnecessary physics. Enlarge distant cells or use a suitable surface asset if individual tiles cost too much.

## Shape and detail recipes

- **Buildings and landmarks.** Start with a distinct profile that reads in silhouette. Use a stepped or pitched roof, offset tower, canopy or layered plinth when the subject calls for it. Give the silhouette a secondary rhythm with bays, beams, columns, trim, eaves or buttresses. Detail the entrance first, then finish sides and backs the player sees. Put small accents where a piece would be joined, operated or weathered. Use a deeper sill, darker inset and contrasting frame to make a window read at a glance.
- **Stalls and fences.** Read the assembly from ground up. Footing, posts, braces, counter, fascia and canopy should meet. Set a real opening and one corner cap per corner. Use a grounding trim color and a small accent for a sign, banner or tier upgrade. Keep approach and prompts visible.
- **Foliage and rocks.** Use thick trunks with branching forms, chunky canopy clusters with distinct silhouettes, or tiered pines with snow caps seated on branch layers. Nest stepped rock blocks into a common base and vary tilt and proportions within the same geology. Mount moss, vines or snow to the surface. A few ground chips and plant clusters at the base can help the mass feel seated.
- **Canal and stepped terrain.** Build the cross-section first. Water, walkable ledge, cliff, grass cap and upper terrace need clear heights and depth. Use thick cap overhangs and irregular hanging blocks, then layer larger trees behind midground plants. Give each biome a recognizable palette, landmark silhouette and prop family. Keep the immediate route as clear as the movement and camera need.

Keep the strongest contrast at the visual subject. Test broad material masses at gameplay distance before increasing texture, lights or tiny details. Where small accents disappear at the intended distance, spend the part budget on a stronger section profile or a better junction.


## Calibrate the finish on a sample assembly

Pick one piece of terrain, one vertical wall and one small prop from the destination place. Apply Universal to a test part at the right size. Compare these surfaces with the [terrain](atlas-early.md) and [hub detail](atlas-hub.md) views under the place's normal lighting.

- The reference captures use `Resurface Universal` at **2 studs per tile** for large surfaces and `Resurface Universal Small` at **0.75** for fine parts. Both use the same two texture assets. Reuse a named equivalent if the place already has one. Use the small version where the larger pitch gives a tiny trim edge an awkward oversized fragment. Keep adjoining structural runs on a consistent pitch.
- Since the finish repeats on parts, visual phase can change between components. Use shared plane dimensions and common module widths for long rows. A trim, recess or corner gives a visible reason to break the texture rhythm. Inspect the turn around a corner or diagonal rather than assuming the pattern stays continuous.
- If a part shows plain Plastic, inspect the exact variant name, BaseMaterial, asset references and MaterialService in the **target place**. Look for duplicate variant names, a different base material on the part, or a SurfaceAppearance on a mesh that supplies its own finish. Open a rendered view before treating preload output as conclusive.
- If the map looks dull or noisy, inspect the tonal grouping first. Keep the stud relief readable on opaque solids, use broader smooth planes where an operating face needs clarity, and reserve the brightest light for the focal part. Give water a finish suited to the scene, such as a smooth gameplay surface or a stylized slab that fits the surrounding geometry.
- During kit transfer, bring the intended MaterialVariant asset or map to a verified equivalent. Check one opaque part, one renamed clone and one obviously small prop in the destination. When converting existing parts, apply to the solid assembly and preserve existing transparent and UI material assignments.
