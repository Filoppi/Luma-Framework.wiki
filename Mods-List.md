**Legend**

✅: Working / Playable

🚧: Work in progress, needs additional testing, or has issues that will impact gameplay

📌: Click to view mod features and other important information

**Note:** If the direct download link doesn't work, you can find all the current test and release builds here: [Luma-Framework Releases](https://github.com/Filoppi/Luma-Framework/releases/)

# Game Specific Mods

| Name | Maintainer | Download Link | Status | Features |
|------|------------|---------------|--------|----------|
| BioShock Remastered | Pumbo | [GitHub](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-BioShock_Series-x32.zip) . [<img src="https://camo.githubusercontent.com/31d2a30091e2dc6ddae649d75b8a403be1b062f916c9f902016abfdd2ed364fa/68747470733a2f2f696d672e736869656c64732e696f2f7374617469632f76313f6c6162656c3d4e657875732532304d6f6473266d6573736167653d446f776e6c6f616426636f6c6f723d6f72616e6765266c6f676f3d6e657875736d6f6473" alt="Nexus Mods" data-canonical-src="https://img.shields.io/static/v1?label=Nexus%20Mods&amp;message=Download&amp;color=orange&amp;logo=nexusmods">](https://www.nexusmods.com/bioshock/mods/94) | ✅ | [📌](https://github.com/Filoppi/Luma-Framework/wiki/Mods-List#bioshock-remastered)
| BioShock 2 Remastered | Pumbo | [GitHub](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-BioShock_Series-x32.zip) | ✅ |
| Deus Ex: Human Revolution - Director's Cut | Pumbo | [GitHub](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-Deus_Ex_Human_Revolution_Director.s_Cut-x32.zip) | ✅ | [📌](https://github.com/Filoppi/Luma-Framework/wiki/Mods-List#deus-ex-human-revolution---directors-cut)
| Mafia III | Pumbo | [GitHub](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-Mafia_III.zip) | ✅ | [📌](https://github.com/Filoppi/Luma-Framework/wiki/Mods-List#mafia-iii)
| Prey | Pumbo | [Nexus](https://www.nexusmods.com/prey2017/mods/149) | ✅ |
| Heavy Rain | Pumbo | [GitHub](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-Heavy_Rain.zip) | ✅ |
| INSIDE | Pumbo | [GitHub](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-INSIDE.zip) | ✅ | [📌](https://github.com/Filoppi/Luma-Framework/wiki/Mods-List#inside)
| Trine 5 | Pumbo | [GitHub](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-Trine_5.zip) | ✅ |
| Dishonored 2 | Pumbo | | 🚧 |
| Thief | Pumbo | | 🚧 |

# Multi-Game Mods

## Unity Engine 
**DOWNLOADS:** [**x32**](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-Unity_Engine-x32.zip) | [**x64**](https://github.com/Filoppi/Luma-Framework/releases/latest/download/Luma-Unity_Engine.zip)

⚠️⚠️**WARNINGS**⚠️⚠️ 

> Might work for games not listed below if the game uses the same shaders that are already present in the mod 
>
> Games might be x32, x64, or both.  The game will only load the version it needs so there's no downside to using both.

| Name | Maintainer | Nexus Mods Page | Status | Features |
|------|------------|---------------|--------|----------|
| Cocoon | Pumbo | | ✅ |
| FAR: Changing Tides | Pumbo | | ✅ |
| FAR: Lone Sails | Pumbo | | ✅ |
| Hollow Knight: Silksong | Pumbo | [<img src="https://camo.githubusercontent.com/31d2a30091e2dc6ddae649d75b8a403be1b062f916c9f902016abfdd2ed364fa/68747470733a2f2f696d672e736869656c64732e696f2f7374617469632f76313f6c6162656c3d4e657875732532304d6f6473266d6573736167653d446f776e6c6f616426636f6c6f723d6f72616e6765266c6f676f3d6e657875736d6f6473" alt="Nexus Mods" data-canonical-src="https://img.shields.io/static/v1?label=Nexus%20Mods&amp;message=Download&amp;color=orange&amp;logo=nexusmods">](https://www.nexusmods.com/hollowknightsilksong/mods/23) | ✅ | [📌](https://github.com/Filoppi/Luma-Framework/wiki/Mods-List/#hollow-knight-silksong)|
| Prince of Persia: The Lost Crown | Pumbo and Ersh | | ✅ |  
| Shadows of Doubt | Pumbo | | ✅ |
| Vertigo | Pumbo | | ✅ | 
| White Knuckle | Pumbo | | ✅ |


# Mod Features (WIP)

## Deus Ex: Human Revolution - Director's Cut
* Adds HDR rendering and tonemapping (the game didn't render to HDR at all)
* Improves bloom, given its radius reduced with resolution and was next to invisible at 4k
* Improve emissive surfaces, they now have proper dynamic range, making the game shine
* Fixes multiple post process effects related to user interface not scaling properly at higher resolutions
* Improves lens flare effects, they were stretched at ultrawide resolutions
* Adds fog from the Definitive Edition to the Gold Filter restoration mod
* Improve color grading (e.g. gold filter), making it closer to modern standards
* Fixes projectile decals being fully black and not displaying normal maps properly
* Fixes ambient occlusion having screen space noise, that made it visually intrusive
* The UI scaling fix is integrated in the mod

## BioShock Remastered
* Feature 1

## Hollow Knight: Silksong
* Adds native 16bit HDR grading/tonemapping, respectful of the original art
* Customizable look with a few primary options (HDR paper white, HDR peak white, HDR highlights, UI brightness, ...)
* Improves SDR tonemapping mode (optional, the game didn't have any tonemapping and was doing a heavy clip)
* Adds an SDR to HDR conversion step to Movies and some Menus (for a consistent look)
* Fixes 8bit quantization and banding on character light
* Fixes visible steps at the edges of character light
* Adds fine tuning controls for character light (brightness, radius and falloff)
* Fixes Vignette being overly dark in Ultrawide
* Allows disabling Vignette and a couple other things
