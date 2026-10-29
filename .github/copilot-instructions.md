# GitHub Copilot Instructions for Royal Thrumbos (Continued) Mod

## Mod Overview and Purpose
The Royal Thrumbos (Continued) mod is an update and continuation of Andross's original Royal Thrumbos mod for the game RimWorld. It adds new majestic and fluffy creatures known as the royal thrumbos to the game. The royal thrumbos can be cuddled, sheared for their wool, milked for their mood-enhancing milk, and can be used as pack animals. Additionally, the mod includes several bug fixes and updates to the original mod's features.

## Key Features and Systems
The Royal Thrumbos (Continued) mod includes several key features and systems, including:

- Royal Thrumbos: New majestic and fluffy creatures that can be cuddled, sheared for their wool, milked for their milk, and used as pack animals.
- Butcher Products: Royal thrumbos can now drop horns when butchering, thanks to the use of Harmony patching.
- Compatibility: The mod is compatible with several other popular RimWorld mods, including A Dog Said, Combat Extended, and Giddy-Up.

## Coding Patterns and Conventions
The Royal Thrumbos (Continued) mod follows several coding patterns and conventions, including:

- C# Code: The mod includes several C# files that define the behavior of the royal thrumbos and their interactions with the game world. These files include Main.cs, IncidentWorker_RoyalThrumboPass.cs, Pawn_ButcherProducts.cs, PawnKindDef_RoyalThrumbo.cs, and ThingDef_RoyalThrumbo.cs.
- XML Integration: The mod includes several XML files that define the properties and behaviors of the royal thrumbos and their interactions with the game world. These files include Defs\Storyteller\Incidents_Map_Misc.xml, Defs\ThingDefs_Items\ThrumboRoyal_Horns.xml, Defs\ThingDefs_Items\ThrumboRoyal_Resources.xml, and Defs\ThingDefs_Races\ThrumboRoyal.xml.
- Harmony Patching: The mod includes Harmony patching to modify the game's behavior and add new features. The patching is done in the Pawn_ButcherProducts.cs file.

## Suggestions for Copilot
Here are some suggestions for using GitHub Copilot with the Royal Thrumbos (Continued) mod:

- C# Code: When working with C# code in the Royal Thrumbos (Continued) mod, you can use Copilot to generate code snippets for event handlers, methods, and other common tasks. Copilot can also generate code for new classes and methods based on the existing code in the mod.
- XML Integration: When working with XML files in the Royal Thrumbos (Continued) mod, you can use Copilot to generate XML snippets for new definitions and properties. Copilot can also generate XML code for complex definitions and properties based on the existing XML code in the mod.
- Harmony Patching: When working with Harmony patching in the Royal Thrumbos (Continued) mod, you can use Copilot to generate code snippets for new patches and modifications. Copilot can also generate code for complex patches and modifications based on the existing Harmony patching code in the mod.

## Conclusion
The Royal Thrumbos (Continued) mod is a great example of a RimWorld mod that uses XML integration, C# code, and Harmony patching to add new features and systems to the game. By following the coding patterns and conventions used in the mod, and by using GitHub Copilot to generate code snippets and suggestions, you can easily contribute to the mod or create your own RimWorld mods.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

