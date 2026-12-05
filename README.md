# Roblox Stud Builds

A Codex skill for designing, building, and inspecting studded voxel environments in Roblox Studio and Luau. It covers everything from a reusable fence bay or shop stall to a canal, biome, or landmark.

![Fairy Sanctum showing the stepped arch, inset studs, planters and grounded platform](roblox-stud-builds/assets/atlas/22-fairy-sanctum/03-landmark-front.jpg)

## Install in Codex

To use the **skill installer**, paste this into Codex.

```text
Use $skill-installer to install https://github.com/YashChoudharyyy/StudMapSkill/tree/main/roblox-stud-builds
```

For a **manual install**, download this repository with **Code → Download ZIP** and extract it. Copy the entire `roblox-stud-builds` folder from the extracted repository to your preferred skills location. Keep `SKILL.md`, `references/` and `assets/` together so the skill can open its guides and screenshots.

| Scope | Destination |
| --- | --- |
| All projects on your machine | `~/.agents/skills/roblox-stud-builds` |
| One project | `<project>/.agents/skills/roblox-stud-builds` |

On Windows, `~` is your user profile folder. If Codex doesn't list the skill after installation, restart Codex. [Codex skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Use it

Invoke `$roblox-stud-builds` and describe the build, where players will see or use it, and which parts should be reusable. Include your project or selected Studio place when available.

```text
Use $roblox-stud-builds to build an 18-stud-wide waterfront market shelter.
Use the stall and pen references for the awning, post joints and gate. Make
the kit reusable, apply Resurface Universal to the structural parts, and
check the approach, rear, and corners in Studio.
```

## What’s inside

- **258 Roblox Studio screenshots** from Skip Stone For Baddies, including 248 newer captures across all 23 zones and the hub. Compare approaches, façades, rear views and close-ups of roof returns, rail joints, trim, mechanisms, foliage and terrain.
- **Construction and kit guides** for choosing pivots and snaps, laying out openings, reusing structural bays, planning prop variations and scaling a build.
- **Resurface Universal instructions** for the Studio plugin and Luau MaterialVariants, with notes on tiling, asset transfer and lighting.
- **Build QA** for gaps, z-fighting, clipping, collision, gameplay clearance and readability at different camera distances.

Start with the [screenshot index](roblox-stud-builds/references/visual-references.md). To browse thumbnails, open `roblox-stud-builds/references/visual-atlas.html` in a browser after downloading the repository.

[Skill instructions](roblox-stud-builds/SKILL.md) · [Construction recipes](roblox-stud-builds/references/construction-recipes.md) · [Resurface guide](roblox-stud-builds/references/art-direction.md) · [Build QA](roblox-stud-builds/references/inspection.md)
