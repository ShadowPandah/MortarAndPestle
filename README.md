# Mortar and Pestle

**Compatibility patcher for Complete Alchemy & Cooking Overhaul in Skyrim Special Edition**

Mortar and Pestle brings selected alchemy and cooking changes forward when later plugins also edit those records. It uses panthuncia’s CACO Patcher logic and lets you choose which kinds of records it processes.

**AI-generated adaptation.** The upstream author wrote the merge logic. This version adds launch and input checks, updates the build and changes the handling of plugin names and nullable lists. See [source and licensing](#source-and-licensing).

## Requirements

- [Complete Alchemy & Cooking Overhaul](https://www.nexusmods.com/skyrimspecialedition/mods/19924) and its requirements, with `Complete Alchemy & Cooking Overhaul.esp` enabled. Use the original filename.
- [Synthesis](https://github.com/Mutagen-Modding/Synthesis/releases) for Skyrim Special Edition and the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0). The project pins Mutagen Skyrim 0.53.1 and the Synthesis library 0.35.5.
- The reference tool setup uses Synthesis GUI 0.35.3 and Skyrim SE 1.6.1170. This source targets SkyrimSE. The reference setup uses [CACO 2.1.5](https://www.nexusmods.com/skyrimspecialedition/mods/19924?tab=files&file_id=496826). Other versions have not been verified.

## Use in Synthesis

1. Back up the group output and settings. In a copy of the profile, add a Git repository patcher and choose [MortarAndPestle.csproj](MortarAndPestle/MortarAndPestle.csproj). Use its declared library versions. If another CACO automatic patcher already does the same work, replace it in the test profile.
2. Arrange the input plugins so CACO, its masters, the patches you intend to use and the conflicting plugins load before the generated output. For a first comparison use a new group named `MortarAndPestle.esp`.
3. Open settings and choose the categories. **All 17 switches default to on.** To check only ingredients, turn off the other 16 switches and leave `PatchIngredients` on. The original recipe switch is spelled `PatchRecipies`. Choose at least one category.
4. Run the group and inspect the output in SSEEdit before deploying. Check ingredient effects, food effects, crafting requirements and leveled lists. Review NPCs, quests and spells if those switches were enabled. Restore the earlier group and settings if the result conflicts with a hand-made patch.

The patcher considers CACO and plugins that directly name it as a master. It excludes the legacy outputs `CACO_Auto_Patcher.esp`, `Synthesis.esp` and `Requiem for the Indifferent.esp`. A missing CACO master or an unexpected visible Requiem generated output stops the run. Selecting a category can affect many records. An enabled switch does not ensure every mod-specific interaction is resolved.

## Source and licensing

[Panthuncia’s CACO Patcher at commit 1c37e40](https://github.com/panthuncia/CACO_Patcher/tree/1c37e40a1b6121cc2d94088076dbacdac9bea550) is the upstream source. This derivative is distributed under the [GNU General Public License version 3](LICENSE.txt). The source code, license text and build files accompany it. No game files or CACO assets are included.

Changes dated 21 December 2026 cover the host and dependency checks in `Program.cs`, case-insensitive master matching and exception handling in `LoadOrderUtilities.cs`, and non-null list handling in `LeveledListUtilities.cs`. Build from the repository root with `dotnet build MortarAndPestle.sln -c Release`. Compilation and metadata checks alone cannot establish gameplay compatibility.

## Contributors

- [ShadowPandah](https://github.com/ShadowPandah) chose the compatibility goals and maintains this project.
- [OpenAI Codex](https://github.com/codex) contributed the AI-generated adaptation, build checks and documentation.

The linked mods and upstream tools belong to their respective authors.
