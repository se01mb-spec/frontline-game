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
