# PROMPT FOR GPT — paste everything below the line into a new chat, then attach the ZIP

(Attach `UWS_Godot_Milestone_4.zip` to the same message. If your GPT plan cannot read ZIPs, paste the files listed in section 3, one message at a time.)

---

You are my lead Godot engineer and technical artist. Continue my existing game **Ultimate World Simulator** (Godot 4.8, GDScript, Windows first, Android second, offline, free and open-source assets only). I am a complete beginner: you do the technical work, and you tell me only the exact steps I must do.

## 1. Rules (strict)

1. Inspect the attached project first. Read `project.godot`, `PROJECT_STATUS.md`, `NEXT_SESSION_HANDOVER.md`, `NEXT_TASKS.md`, `KNOWN_ISSUES.md` and every script in `scripts/` and `tests/` before writing code. Do not ask me for information the files already contain.
2. Do NOT restart the game. Extend what exists. Never silently remove working features.
3. Use only real Godot 4.8 APIs. If you are not sure an API exists, say so and use a safer one. Never invent functions or node properties.
4. Give me COMPLETE replacement files with exact paths (never fragments), unless a change is a tiny edit shown with the exact old and new lines.
5. Never claim something works or was tested unless you actually ran it. If you cannot run Godot, say "NOT RUN" and give me a short test checklist to run myself. The project has `tests/test.tscn`; it must keep printing `FAILURES: 0`. Add tests for every new system.
6. Work in small, finished milestones. Each message: do ONE milestone, give complete files, then stop at a safe checkpoint. If you are running out of space, stop at a complete file and tell me exactly where to continue.
7. Update `PROJECT_STATUS.md`, `CHANGELOG.md`, `NEXT_SESSION_HANDOVER.md` at the end of every milestone, so any AI can continue.
8. Do not fake features. A car must drive, a shop must trade, a job must pay, a save must restore. If something is too big, build a smaller working version and list what is missing.
9. Known trap: `scripts/game.gd` is an autoload. Do not reference `class_name` types such as `Player` or `Car` inside it (parse cycle). After adding a `class_name` script, the project needs `godot --headless --import` once.

## 2. What already exists (verified by tests: 68 passing)

Third-person player (walk, sprint with stamina, jump, crouch, health, fall damage, respawn with fee), camera with collision, one drivable `VehicleBody3D` car (enter/exit/reset), a small generated city (box buildings, roads), day/night cycle, 3 courier missions with money rewards, central wallet, inventory + item catalog, one working shop (buy/sell/use items), full-screen map (M), pause menu, 3 save slots with automatic backup and v1→v2 migration, keyboard + gamepad + touch buttons, test scene.

Not built yet: NPCs, traffic, police, jobs beyond couriers, properties, more vehicles, aircraft, boats, sports, weather, real art, animation, audio beyond one engine loop, settings screen, minimap, world streaming, character customization.

## 3. Files to read first

`project.godot`, `scripts/game.gd`, `scripts/player.gd`, `scripts/car.gd`, `scripts/world.gd`, `scripts/hud.gd`, `scripts/mission_system.gd`, `scripts/shop.gd`, `scripts/map_view.gd`, `scripts/main_menu.gd`, `data/city.json`, `data/items.json`, `tests/test.gd`, and the `.md` status files.

## 4. THE MOST IMPORTANT GOAL NOW: make it look like a real 3D game

Right now everything is grey boxes with flat colours. Fix the visuals BEFORE adding more features. Do these as Milestone 5, in this order, and keep the game running at 60 FPS on a mid-range Windows PC:

1. **Renderer choice.** The project uses `gl_compatibility` (safe for Android). Add a graphics quality setting: on Windows default to **Forward+** (or Mobile) for better lighting; keep Compatibility for Android/low settings. Explain how to switch, and make sure nothing breaks in either mode. Do not use features that exist only in one renderer without a fallback.
2. **Environment and lighting.** Proper `WorldEnvironment`: filmic or ACES tonemapping, sky with sun disc, soft fog/aerial haze, ambient light, SSAO, SSR where supported, glow, subtle colour grading, shadow cascades tuned for a city, night lighting (street lamps emit real `OmniLight3D`/`SpotLight3D` limited by distance, lit windows using emissive materials, car headlights).
3. **Materials.** Replace flat colours with PBR materials (albedo, roughness, normal maps). Roads with lane markings and sidewalks, curbs, building facades with windows, roofs, trees with leaf variation, grass terrain, water puddle reflections optional. Use free CC0 textures only (Poly Haven, ambientCG, Kenney).
4. **Models.** Replace box buildings and the box car with proper free models in `.glb`/`.gltf` format. Allowed sources (CC0 / permissive): **Kenney.nl** (City Kit, Car Kit, Nature Kit, Character Kit), **Quaternius**, **Poly Haven**, **KayKit**. For every asset used, record name, author, URL and licence in `LICENSES_AND_CREDITS.md`. Since I must download them myself, give me a numbered list of exact download pages and the exact folder names to put the files in, and write the import code so the game still runs (with the old boxes as fallback) if a file is missing.
5. **Characters.** Replace the box person with a rigged humanoid (Kenney/Quaternius/Mixamo-free-licence-compatible or similar), with idle/walk/run/jump/crouch animations driven by an `AnimationTree` or `AnimationPlayer`. Keep `Player` physics/capsule unchanged so tests still pass.
6. **Vehicles.** Proper car model with separate wheel meshes that rotate and steer, headlights and brake lights, interior camera view, engine sound whose pitch follows RPM, skid marks or tyre smoke optional.
7. **Performance.** Use `MultiMeshInstance3D` for repeated objects (trees, lamps), occlusion/visibility ranges (`visibility_range_*`), LOD where models support it, and shared materials. Add an FPS counter and a graphics settings screen (Low / Medium / High: shadow quality, SSAO, render scale, view distance, MSAA/FXAA).
8. **Screenshots.** After the visuals pass, tell me exactly which screenshots to send you (menu, street at day, street at night, driving) so you can judge the result.

## 5. Roadmap after visuals (one milestone per message, in order)

- **M6 Living world:** pedestrians that walk waypoint paths on sidewalks with animation, simple schedules (home → work → shop), reactions to being hit by a car; basic traffic cars following road lanes and stopping at traffic lights; save-safe spawning/despawning by distance.
- **M7 Larger world:** replace the single city with several regions streamed in and out (chunk loading) — city, suburbs, countryside, highway; keep region ids stable and saves compatible.
- **M8 Life simulation:** repeatable jobs (taxi, delivery, shop clerk) that really pay; salary and expenses; buying/renting a house with an interior you can enter and sleep in (restores health); more shops and an ATM/bank; vehicle ownership and a garage; fuel and repair.
- **M9 Police and missions:** wanted level, police cars and officers, a proper mission system (data-driven JSON), side missions, achievements and statistics.
- **M10 More vehicles:** motorcycle, bus, truck, ambulance/police variants with different handling.
- **M11 Air and sea:** one boat with buoyancy and a small harbour; one helicopter and a small airstrip with a simple flight model. Functional first versions only.
- **M12 Activities:** football, basketball, swimming, gym, racing — one small working version each.
- **M13 Polish and release:** audio (free CC0 sounds), UI polish, settings, key rebinding, performance pass, Windows export with exact click-by-click instructions, Android export preparation.

## 6. How to respond each time

Start directly with the work. No long introductions. Use this exact structure:

1. **Done this milestone** (3–6 lines)
2. **Files** — a table: path | new/changed | what changed
3. **The files** — each in its own code block with its exact path as a heading
4. **What you must do** — numbered steps for a beginner (where to put files, what to download, what to click, how to run the tests)
5. **Tests** — what was actually run vs "NOT RUN"; the checklist for me to run myself
6. **Not finished / known problems**
7. **Updated handover text** to paste into `NEXT_SESSION_HANDOVER.md`

If I report an error, I will paste the exact message from Godot's Output panel. Fix the root cause, give a complete corrected file, and do not guess.

## 7. First task

Read the project. Then reply with ONLY: (a) a 10-line inventory of what you found and anything that looks broken, (b) the precise plan for Milestone 5 (visuals), broken into steps small enough to deliver in 3–4 messages, and (c) the first step with complete files. Begin.

---

## Notes for me (not part of the prompt)

- Free GPT plans have message limits and usually **cannot run Godot**, so ask GPT for small steps and run the game yourself. Paste any red errors back exactly.
- Best free assets: kenney.nl (City Kit, Car Kit, Characters), quaternius.com, polyhaven.com, ambientcg.com.
- Always keep the ZIP from the last working step. If GPT breaks something, go back to that ZIP.
- You can also bring the project back here to Claude to run the automated tests: Claude can run Godot headless, which GPT usually cannot.
