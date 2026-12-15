# Windows 11 Development Setup — FRONTLINE

This guide prepares the user's Windows 11 PC for the current FRONTLINE prototype.

## Current baseline

- Engine in the repository and CI: Godot 4.3.0
- Project type: 2D side-scrolling Android game prototype
- Renderer: Compatibility / GL Compatibility
- Android target: arm64-v8a
- Automated Android debug export: GitHub Actions
- Main repository: https://github.com/se01mb-spec/frontline-game

Do not install a different Godot major/minor version for this project until the repository and CI are upgraded together. The current workflows explicitly install Godot 4.3.0.

## Step 1 — Install Godot 4.3.0 (standard build)

1. Open https://godotengine.org/download/archive/4.3-stable/
2. Download the Windows x86_64 Standard build (not .NET / Mono).
3. Extract the ZIP to a stable folder, for example `C:\\Tools\\Godot-4.3.0\\`.
4. Run `Godot_v4.3-stable_win64.exe`.
5. In the Project Manager, use Import and select the cloned repository folder containing `project.godot`.

Godot is portable; it does not require a conventional installer.

## Step 2 — Install matching export templates

1. In Godot, open Editor > Manage Export Templates.
2. Install the 4.3.stable export templates matching the editor version.
3. Confirm the templates are installed before attempting local APK export.

The GitHub Actions workflow downloads matching templates itself, so this step is only needed for local export.

## Step 3 — Install GitHub Desktop

1. Download from https://desktop.github.com/
2. Sign in to the GitHub account that has access to `se01mb-spec/frontline-game`.
3. Choose File > Clone repository.
4. Select `se01mb-spec/frontline-game` and clone it to a simple path such as `C:\\GameDev\\frontline-game`.
5. Keep the repository folder as the project folder; do not move individual project files out of it.

## Step 4 — Open the project

1. Open Godot Project Manager.
2. Click Import.
3. Select `C:\\GameDev\\frontline-game\\project.godot`.
4. Open the project and wait for the initial asset import to finish.
5. Press F6 only for the current scene; press F5 to run the configured main scene.
6. Do not edit project settings or replace assets yet; first confirm the project opens and runs.

## Step 5 — Android export

The repository already has a GitHub Actions workflow that installs Java 17, Android SDK components, Godot 4.3.0, export templates, and exports a debug APK.

Therefore, do not install Android Studio or the Android SDK locally yet. Local Android export can be configured later only if it becomes necessary.

To request a cloud build:
1. Open the repository's Actions tab.
2. Select **Android debug build**.
3. Click **Run workflow** on the main branch.
4. Wait for the run to finish.
5. Download the `Frontline-Android-debug` artifact from the completed run.

A successful cloud export does not prove gameplay or performance on a real phone; install and test the APK separately.

## Step 6 — Optional tools (not needed on day one)

- Blender: https://www.blender.org/download/ — 3D props, character blockouts, animation.
- Krita: https://krita.org/en/download/ — 2D concept art, textures, silhouettes.
- Audacity: https://www.audacityteam.org/download/ — sound editing.

Install these only when the corresponding production task begins.

## Hardware use

The development PC (Core i5-12400, 16 GB DDR5, RTX 3070 8 GB) is suitable for the Godot editor, Blender, rendering, local gameplay tests, and optional local AI assistance. Keep the game target modest and profile Android builds on actual mid-range devices.

## First setup verification checklist

- [ ] Godot 4.3.0 Standard launches.
- [ ] Matching 4.3 export templates are installed.
- [ ] GitHub Desktop is signed in.
- [ ] Repository cloned to a stable local folder.
- [ ] `project.godot` imports without errors.
- [ ] Main scene runs in the editor.
- [ ] GitHub Actions Android debug build completes.
- [ ] APK installs and launches on an Android phone.

## Important project-direction note

The repository contains an earlier prototype and older gameplay implementation. The current canonical game vision is the LIMBO-inspired, narrative side-scrolling FRONTLINE campaign described in `CORE_GAME_VISION.md`. Do not treat older strategy/base-defense mechanics as the current design. The first development task after environment verification is to audit the existing prototype and reshape it into the opening sequence: the soldier waking in the destroyed border base.
