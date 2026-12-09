# Technical Decisions

## TD-001 — Prefer Godot 4.x for the 2D Android game

**Status:** Proposed; validate with a minimal Android export before locking the exact version.

**Reasoning:** Godot is free and open source, has a dedicated 2D workflow, supports Android export, and is a practical fit for a lightweight offline game. It avoids a required subscription or paid runtime service.

**Validation required:**
- Confirm the editor runs acceptably on the development computer.
- Confirm Android export templates and SDK/JDK setup can be installed.
- Export and install a minimal APK on a real Android device.
- Measure basic performance before adding content.

## TD-002 — Build offline-first

**Status:** Accepted.

The first release is single-player and must not require an account, network connection, cloud save, or online API. Game progress is stored locally.

## TD-003 — Prototype before choosing detailed combat systems

**Status:** Accepted.

The first playable milestone tests movement, camera, touch controls, collision, and a simple objective. Combat depth, squad behavior, and base systems are deferred until the control model feels good on a phone.

## TD-004 — Landscape orientation as the initial assumption

**Status:** Proposed; validate during the touch-control prototype.

A landscape layout appears better suited to a tactical field of view and on-screen movement/action controls. Revisit if testing shows otherwise.

## Change log

Add new decisions here with an identifier, status, reasoning, and validation criteria.

## TD-005 — Reuse external game projects selectively, not blindly

**Status:** Accepted.

A review of candidate public Godot repositories found no complete, clearly licensed project that is a drop-in replacement for FRONTLINE's current Godot 4.3 Android prototype.

Reviewed candidates:

- `lucassene/TopDownShooter`: a small Godot 3-era mobile prototype. Its README explicitly describes Android support, an on-screen joystick, 2D lighting, and a finite-state player controller. The README states CC BY 4.0. Its code is useful as a design reference, but it is not a ready-made campaign and requires a Godot 3-to-4 port before direct code reuse.
- `SakuyaCN/TowDownGame`: a much larger Godot 4.2 top-down roguelite shooter with enemies, weapons, maps, and UI. Its README says GNU GPL, but the repository metadata does not identify a license and no root LICENSE file was found in the inspected tree. Do not copy its code or assets until the exact license terms are verified.
- `devmcclu/Project-FreeGUN`: MIT-licensed and contains shooter systems and assets, but targets Godot 3.1 and desktop keyboard/mouse play. A port and substantial mobile adaptation would be required.
- `Ai-Sukmoren/TECTICA`: a substantial modern tactical shooter project, but it targets Godot 4.7 Forward+ and its repository metadata does not declare a license. It is not a safe drop-in source for this Godot 4.3 Android project.

**Decision:** Keep FRONTLINE's current repository and Godot 4.3 Android build pipeline as the production base. Reuse only independently verified, compatible ideas or code with clear license attribution. Do not replace the project with an unlicensed or incompatible repository. Reassess if a maintained Godot 4.x project with explicit permissive licensing and Android touch support is found.

**Validation:** Any imported code must be ported to the pinned engine version, attributed where required, pass headless validation, and produce an Android artifact before it is treated as integrated.


## TD-006 — Select a classic tower-defense foundation

**Status:** Selected for technical evaluation; not yet integrated.

The requested FRONTLINE direction is now classic tower defense: the player manages the battlefield, places and upgrades defenses, and survives enemy waves. Direct character movement is no longer a core gameplay requirement.

### Candidates inspected

- `rogal01/tower-defense-godot`: Godot 4.3, Mobile renderer, portrait 480×854, MIT license. The repository contains a campaign registry, game manager, map, enemies, towers, projectiles, HUD, main menu, save manager, achievements, sound manager, and a 20-level campaign according to its README. This is the closest engine/version/platform match to our current project. Its repository is small and recent, has no Android export preset or visible CI/test suite in the inspected tree, and its README's Android parity claim is not independently verified. It needs a clean Android export and gameplay audit before adoption.
- `ape1121/Godot-4-Tower-Defense-Template`: Godot 4.3 and MIT, with four turret types, two maps, drag/drop placement, upgrades, selling, enemies, and map selection. Its checked-in export preset is Windows Desktop only; mobile touch support and Android export are not demonstrated.
- `quiver-dev/tower-defense-tutorial` (successor to `tower-defense-godot4`): mature Godot 4.1 Forward Plus tower-defense template with tower placement, multiple weapons/projectiles/enemies, pathfinding, AI, HUD, camera, and animation. It uses Git LFS and its engine/rendering baseline differs from this project's Godot 4.3 Mobile setup.
- `Endertainment/the-tree-idle-td`: Godot 4 mobile-oriented portrait prototype with a playable battle slice and ten waves, but it is an idle/tree-defense game with a proprietary/all-rights-reserved notice; do not reuse its code or assets.
- `toxicw8st/time-defense`: Godot 4.7.2 with mobile/web controls, waves, towers, upgrades, tests, and an Android APK workflow. Its engine version is newer than our pinned 4.3 and requires a separate compatibility evaluation.

### Decision

Use `rogal01/tower-defense-godot` as the first candidate foundation for a clean prototype branch, not as an assumed drop-in replacement. Preserve this repository and its working Android CI until the candidate passes:
1. Review of all third-party asset licenses and attribution requirements.
2. Godot 4.3 headless import/run with no script or resource errors.
3. Android debug APK export using the project's own GitHub Actions pipeline.
4. Touch usability, screen scaling, offline play, save/load, and performance checks on an actual Android device.
5. Confirmation that its campaign, wave, tower, and enemy systems can be adapted to FRONTLINE's fictional military setting.

If it fails any of these gates, reuse only independently licensed, compatible components and retain FRONTLINE's existing base. Do not copy proprietary assets or introduce ads, billing, analytics, or backend dependencies; the game remains free and offline-first.


## TD-007 — Visual direction: realistic-looking 3D with mid-range Android performance

**Status:** Accepted; candidate base remains subject to import/export validation.

The user selected a realistic visual direction and balanced performance on mid-range Android phones. The game remains classic tower defense; there is no directly controlled hero in the core gameplay.

### New 3D candidates inspected

- `GameDevMitchell/Havenspire`: Godot 4.4, complete MIT code license, 3D Path3D enemy route, turret placement, basic waves, currency and health. README identifies KayKit 3D assets, but those assets are not automatically covered by the repository's MIT code license. The project is Forward+ and mouse-input oriented; no Android export preset or mobile controls were found. Best low-risk code starting point among inspected 3D candidates after replacing/clearing asset licensing and porting to the Mobile renderer.
- `IMARv2/tower-defense-3d`: Godot 4 project with state machines, waves, camera, targeting, grid systems, shaders, and modular VFX. It uses Forward+ and no root license file or Android export preset was found. Do not copy code/assets until explicit reuse permission is established.
- `wangwei-ying/zombie-city-defense-godot`: Godot 4.3+ and visually ambitious PBR 3D city-defense prototype with GLB models, materials, decals, particles and multiple maps. Its project explicitly uses Forward+ with 4096 shadow maps, SSAO, SSIL, glow and volumetric effects; README describes macOS Metal workflow. No license file, Android export preset, or mobile validation was found. It is a visual reference only, not a safe or suitable direct base for mid-range Android.
- `MateuszKosowski/Barbarian-Tower-Defense` and `yrubner/TowerDefenseGD`: 3D Godot 4 course/tutorial projects with Path3D enemies, grid placement, turrets, projectiles, and currency. No explicit project license or Android export/mobile input support was found in the inspected repository files. Not selected for code reuse.
- `weyzin/tower_defense_godot_3d`: simple Godot 4.6 3D grid prototype with five waves and basic meshes. It is explicitly a simple space-themed prototype and does not meet the visual target; no license or Android export preset found.

### Rendering/performance guidance

Godot's official renderer documentation describes Mobile as suited to newer mobile devices and simple 3D scenes, while Forward+ is primarily desktop-oriented and poorly optimized for mobile. Compatibility supports older devices but has fewer advanced 3D features. The official recommended mobile specs for smooth simple 3D projects are around Snapdragon 845 / Exynos 9810 class, but this is not a guarantee for this game.

Therefore FRONTLINE should target Godot 4.x Mobile renderer first, with scalable settings: baked/static lighting where possible, limited dynamic lights and shadow casters, modest texture sizes, LOD/visibility ranges, pooled projectiles and effects, restrained particles, and an adjustable effects/quality preset. Actual performance must be measured on representative Android phones.

### Decision

No inspected repository simultaneously provides realistic 3D military tower-defense gameplay, a clear permissive code-and-asset license, ready Android touch controls/export, and proven mid-range performance.

Keep `Havenspire` as the leading candidate for an isolated technical prototype because its code has an explicit MIT license and its core 3D tower-defense loop is present. Do not merge it into the production branch yet. First:
1. Audit and replace or separately license its KayKit assets.
2. Port/test it on the Godot Mobile renderer and confirm the exact Godot version.
3. Add touch-friendly tower selection/placement, pinch/drag camera controls, and responsive UI.
4. Build an Android APK and test on a real mid-range device.
5. Establish the realistic visual target with optimized, properly licensed PBR assets and controlled lighting.
6. If it cannot meet the performance target, keep its code patterns only and build a lean 3D scene in the existing FRONTLINE repository.

Do not treat screenshots, README feature claims, or desktop execution as proof of Android performance.
