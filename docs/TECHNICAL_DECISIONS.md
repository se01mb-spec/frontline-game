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
