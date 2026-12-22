ADVANCED BATTLE FORMATIONS — BATTALION COMMAND v1.0.5
Player deployment hotfix — December 17, 2026

ABOUT
A tactical extension of Advanced Battle Formations for Mount & Blade II: Bannerlord singleplayer. Armies are organized into battalions within the native eight-formation limit. Seven deployment doctrines, three defensive postures, pre-engagement adaptation, coordinated advances, terrain-aware positioning, tactical reserves, frontline support, flanking and interception. Battalion Command lets you lead a battalion within an army and receive tactical orders, with battlefield markers and order tracking.

INSTALLATION
1. Close the game. Install Mod Configuration Menu v5 (MCM) and its dependencies compatible with your Bannerlord version.
2. If updating Advanced Battle Formations, back up your previous module and MCM configuration, then replace the entire old module folder.
3. Extract the AdvancedBattleFormations folder into the game's Modules folder.
4. Enable Advanced Battle Formations - Battalion Command v1.0.5 in the launcher below its dependencies.
5. Configure the mod in MCM if desired. The DLL is included; no compilation or installation script is required.
This is a complete module replacing previous ABF versions. Do not install them side by side.

COMMANDER ORDERS
POSITION: take the marked position; ADVANCE: advance; HOLD: hold position; ATTACK: engage the target; SUPPORT: reinforce the frontline; FLANKING: flank the target; INTERCEPT: intercept an enemy flank. Orders depend on your assignment and battlefield conditions. You retain control of your battalion.

RESERVES — MCM
Offensive flanking: 50%; defensive flanking: 25%; interception: 60%; double offensive flanking: 20% (conditional on the first flank). All four defaults are adjustable from 0 to 100%. Permissions are initialized once per battle; frontline support does not depend on these rolls. Maximum one defensive flank, two offensive flanks and one proactive interception per side. Proactive interception requires an available reserve and an eligible enemy flanking formation (formation centers less than 55 m apart, at least 12 troops). Existing MCM settings and keys are retained. The former additional march system remains disabled.

PLAYER FORMATION PRESETS (default controls)
Ctrl + Numpad 1: Double Line; 2: Extended Line; 3: Reinforced Front; 4: Advanced Center; 5: Advanced Wings; 6: Checkerboard; 7: Archer Screen. Presets require appropriate troops and manual command. The player Archer Screen preset requires manually ordering the withdrawal. In MCM > 09 - Player commands, each doctrine has its own native key dropdown. Choose a key such as D1 (top-row 1), A, F1, or Numpad1. Invalid disables the shortcut. The modifier is configurable (Ctrl by default). Key choices are read live while a shortcut modifier is held. Avoid duplicate keys or conflicts with other game/mod commands. Defaults remain Ctrl + Numpad 1–7. A newly assigned shortcut may occasionally not respond on the first attempt. Close MCM, release the modifier and try the combination again. If the problem persists, try a different key or configure the shortcut before starting a new battle.

MINIMUM ARMY SIZE — MCM
General settings option: Minimum army size for ABF (0–2,000, default 60). Each registered mission team is evaluated independently using the troops in its eight native combat formations after deployment. Below the threshold, ABF tactic registration, Battalion Command and manual ABF presets are bypassed for that team. The result is cached for the battle, so losses do not change eligibility. No bandit-specific exclusion. 0 disables the threshold. In battles with separate allied teams, each registered team is evaluated separately, not the combined coalition. The threshold does not change existing tactical decision frequencies.

SERVE AS SOLDIER — INTEGRATED COMPATIBILITY
ABF detects the loaded Serve as Soldier public API after deployment in a field battle. No SaS dependency is required and neither SaS nor other mods are modified. When enlisted in the host lord's battle, non-officers remain soldiers and officers (using the SaS-configured officer rank, default tier 6) are eligible for Battalion Command. The existing ABF minimum deployed-team size, MCM Battalion Command toggle and doctrine availability still apply. The selected native formation, if any, is handed back to the AI before ABF allocation so the usual Battalion Command assignment can select a single infantry battalion. Native player control is retained when the integration is not applicable. The integration uses a cached snapshot and requires the player's party and the host party to share the same campaign map event and side. Special independent SaS missions are not covered. The commander falls back to the service lord if no native army commander is found. Enlistment compatibility is not included in this build.

COMPATIBILITY NOTES
Integration targets the Serve as Soldier 1.5.7.7 API. Officer assignment, tactical delegation and marker synchronization were exercised in field battles by the developer. Other SaS versions, lower-rank paths and non-SaS regression scenarios are not exhaustively tested. No separate compatibility patch is required. Back up your save before updating.

RELEASE NOTES
v1.0.5 (hotfix): improved manual doctrine deployment validation to address "ABF: no valid deployment position" after the automatic battalion split. Keeps the pre-split army position and facing, searches nearby common layout anchors, and uses validated formation centers as a fallback if the full footprint cannot fit. Removed ABF post-engagement archer peer facing alignment so native skirmish behavior can control orientation. Archer line shape, width management and screen retreat remain unchanged. Tested by the developer in several field battles; native archers may still retreat farther than expected. Technical module version v1.0.28.
v1.0.4: native MCM key dropdowns for all seven player presets. Default shortcuts and modifier preserved. Live key selection and fallback input detection. Technical module version v1.0.26. Dropdown display and shortcut activation tested in-game; occasional missed inputs after rebinding have been reported.
v1.0.3: increased the minimum army size setting range from 0–200 to 0–2,000 (default 60). The battle-size limit and tactical behavior are unchanged. Technical module version v1.0.25.
v1.0.2: integrated optional Serve as Soldier officer eligibility and single-battalion assignment; added native F6 tactical delegation to ABF, formation-width restoration and position-marker synchronization; corrected an invalid IL instruction in the minimum army size MCM setter. Technical module version v1.0.24.
v1.0.1 introduces the minimum army size gate. Technical module version v1.0.20. Minimum-size behavior was checked in a large battle and against a small bandit party.
v1.0.0 is based on v0.6.3 Performance Test, with no change to tactical logic, settings, calculation cadence or thresholds. Includes fixes for repeated probability initialization, player reserve recognition, redundant HUD label updates and duplicate team searches. Technical module version: v1.0.19 (following v1.0.18). Further optimization will be released separately.

LIMITATIONS & FEEDBACK
Individual combat, ranged targeting, mounted behavior and navigation largely remain native. Terrain problems, abandoned maneuvers, unexpected tactical decisions and conflicts with other battle mods remain possible. Archer withdrawal may fall back to native behavior. Proactive interception and battles involving multiple distinct allied teams need further validation. Native commander notice suppression may not cover all game variants. Compatibility with every game version or other mod is not guaranteed. When reporting issues, include game and mod versions, other active mods, reproduction steps and relevant logs from AdvancedBattleFormations/Logs.

Developed as a personal project with ChatGPT assistance for implementation, debugging, localization and documentation.

TACTICAL DELEGATION (F6)
Use the native F6 delegation toggle on your assigned Battalion Command formation. ABF takes over that same battalion and follows its current tactical role and battle phase, including coordinated movement, holding, sector engagement and reserve logic. Toggle delegation off to regain manual control. Battalion identity, allocation and SaS eligibility are retained. The HUD reads tactical state during delegation; support or interception may be displayed as a generic attack. Formation width is restored from ABF on delegation, and blue position markers update with delegated formation geometry, retaining the last ABF geometry when manual control resumes. Native terrain and individual-combat fallbacks still apply. No new key binding or MCM setting is required. This feature is intended for Battalion Command with or without Serve as Soldier.
