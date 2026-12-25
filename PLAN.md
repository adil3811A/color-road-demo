# Color Road: plan

A small 3D demo game in Flutter, built with [`flutter_scene`](https://github.com/bdero/flutter_scene). A ball rolls down an endless road. You swipe to change lane. Hit blocks of your own color, dodge the rest.

**Status:** plan only. Nothing is built yet. This is an experiment, not a product.
**Facts checked:** 25 December 2026, against the published 0.25.1 package and both repos.

## 1. What we are making

### The rules

- The road has three lanes. The ball rolls forward by itself and slowly speeds up.
- The ball is red, blue or yellow. Blocks come toward it in rows, in the same three colors.
- **Hit your own color:** +1 point, and the block pops.
- **Hit another color:** the run ends.
- **Miss your own color:** no penalty.
- Every 10 points, the ball changes color. A 1.5 second warning comes first, and no blocks reach the ball during the change.

The "score only on your own color" rule was a maybe in the idea. This plan recommends it: with dodging alone, the colors would mean nothing. It is one function (`resolveHit`), so it is cheap to change.

### Fairness

- Every row leaves at least one safe lane: empty, or the ball's color.
- Two rows in a row never need a two-lane move without enough time for it.
- Shape marks as well as color: each color also has its own symbol (circle, square, triangle) on the block and in the HUD, so the game does not depend on color vision. This comes in milestone 4.

### Not in this demo

Jumping, power-ups, levels, online scores, ads, accounts, a physics engine, imported 3D models.

## 2. Facts that shape the plan

| Topic | What was found | What we do |
| --- | --- | --- |
| Version | 0.25.1 is the latest release (19 Dec 2026). It needs Flutter 3.47.6 or newer. | Pin exactly `flutter_scene: 0.25.1`. |
| Dev machine | Flutter 3.50.0 stable. The packages resolve, and a snippet using the calls in section 4 passes `flutter analyze`. It has not been run. | Stay on stable. Master is not needed. |
| Flutter GPU | Off by default on every platform except web. | Switch it on per platform (section 3). |
| Impeller | Already the default on native platforms as of 3.47, says the package README. | No Impeller flag. |
| Light bug | In 0.25.1, point, spot and area lights can draw as tiles of wrong lighting on mobile GPUs. The fix is on master (commits `3c3d6272` and `2ba33a81`, 23 and 25 Dec) but under "Unreleased". | Use one directional light plus the built-in environment light. The fix is in the point, spot and area light list, which we do not use. |
| Axes | 0.25 made the world right-handed: +X right, +Y up, **-Z forward**. | The ball faces -Z. Blocks start at negative Z and move toward +Z. |
| License | `flutter_scene` is MIT. `dashsurfers` has **no license file**. | Learn from its design. Do not copy its code or assets. |

### What to take from dashsurfers

[`dashsurfers`](https://github.com/bdero/dashsurfers) is an endless road runner by the same author. Useful ideas:

- **The world moves, not the player.** The ball stays near the origin, so positions never grow large.
- **A ring of road pieces.** A piece that passes the camera moves to the far end. Nothing is created or destroyed mid-run.
- **Scripted movement, no physics.** Lane changes ease toward a target.
- **Block spacing depends on distance, not speed.**
- **Road and spawn math in plain Dart**, tested without a GPU.

Two warnings: its lock file has flutter_scene 0.21.0, so its forward direction is **+Z, the opposite of ours**. Its README also asks for Flutter master and an Impeller flag, which 0.25.1 does not need.

## 3. Setup

Targets, in order: **Linux desktop** (fast to test here), **Android** (the real target for swipes), **web** (easy to share). iOS and macOS need a Mac, so they are left out.

```sh
cd color_road_demo
flutter create --empty --platforms=android,linux,web --project-name color_road .
flutter pub add flutter_scene:0.25.1 vector_math shared_preferences
dart run flutter_scene:init --no-skills
```

`init` adds the build hook, a `flutter_scene_generated/` folder and its asset line. The first run compiles the engine's shaders and **prints nothing while it works**. In a trial on the dev machine it was still compiling after about 2 minutes, when the trial was stopped, so allow several minutes. Seeing it finish is part of milestone 0.

Switch on Flutter GPU:

| Platform | File | Change |
| --- | --- | --- |
| Android | `android/app/src/main/AndroidManifest.xml`, inside `<application>` | `<meta-data android:name="io.flutter.embedding.android.EnableFlutterGPU" android:value="true" />` |
| Linux | `linux/runner/my_application.cc`, after `fl_dart_project_new()` | `fl_dart_project_set_enable_flutter_gpu(project, TRUE);` |
| Web | none | none |

For a quick test without those edits: `flutter run --enable-flutter-gpu`.

## 4. Design

### Files

```text
lib/
  main.dart               app start
  game/                   plain Dart, no Flutter or GPU imports
    config.dart           every tuning number
    game_state.dart       phase, score, speed, ball color
    lanes.dart            lane choice and easing
    road_ring.dart        wrap math for road pieces
    spawner.dart          rows of blocks, seeded random
    collision.dart        overlap test and resolveHit
  view/
    game_scene.dart       nodes, materials, light, camera
    game_screen.dart      SceneView, input, game loop
    hud.dart              score, color, start and game-over screens
test/                     one test file per game/ file
```

`game/` decides what happens. `view/` only draws it. That keeps the rules testable without a graphics card.

### Scene

| Part | How |
| --- | --- |
| Ball | `SphereGeometry`, radius 0.5, `PhysicallyBasedMaterial`. A stripe makes the rolling visible, because a plain sphere looks still when it spins. |
| Road | 12 `PlaneGeometry` pieces, each 12 m long, reused in a ring. |
| Lane lines | Thin planes with `depthLayer = 1`, so they do not flicker against the road. |
| Blocks | One `InstancedMesh` of `CuboidGeometry` per color: three draws in total. Slots are made at start and reused. An unused slot is parked out of view. |
| Light | One `DirectionalLight` with shadows, plus the default environment light. |
| Distance | `Fog` in the horizon color, so new blocks fade in. |
| Camera | `PerspectiveCamera` behind and above the ball, looking toward -Z. It follows lane changes at half strength. |
| Colors | Set with `setBaseColor(color.toRgba())`. Raw channel values look washed out, because the engine works in linear color. |

### Each frame

`SceneView.onTick` gives the time since the last frame. Then:

1. Limit the step to 50 ms, so a stall cannot make the ball skip through a block.
2. Update speed and distance.
3. Ease the ball toward its lane and roll it by `distance / radius`.
4. Move road pieces and blocks toward +Z.
5. Add a new row when one is due.
6. Check hits, using the path each block covered this frame.
7. Tell the HUD only if the score, color or phase changed.

### Input

- **Swipe:** acts as soon as the finger has moved 24 px sideways, not when it lifts. One swipe is one lane.
- **Keyboard:** left and right arrows or A and D. Space or Enter starts.
- A second swipe during a lane change is accepted.

### Starting numbers

These are guesses to tune by playing. All live in `config.dart`.

| Setting | Value |
| --- | --- |
| Lane spacing | 2.0 m |
| Speed | 10 m/s, rising 0.1 m/s each second, up to 22 m/s |
| Row gap | 14 m, shrinking to 10 m by 600 m |
| Lane change | about 0.2 s |
| Block size | 1.2 m cube |
| Blocks appear at | 110 m ahead |

At top speed, 10 m between rows is about 0.45 s. A lane change takes 0.2 s, so that is tight but playable.

## 5. Milestones

Each one ends with something that can be checked.

| # | Build | Done when |
| --- | --- | --- |
| 0 | Project setup, one lit ball | It draws on Linux, on web and on one real Android phone. **Stop here if the phone fails.** |
| 1 | Road ring, camera, rolling ball | The road scrolls for 2 minutes with no gap, jump or flicker. |
| 2 | Lanes, swipe, keyboard | Left goes left on screen, and every swipe moves exactly one lane. |
| 3 | Blocks, hits, score, game over, restart | A full run works. All rule tests pass. |
| 4 | Color changes, symbols, HUD, best score, pop effect | A new player understands the rules without being told. |
| 5 | Phone tuning, README, screenshots | The performance target below is met. |

Milestones 0 to 3 are the playable demo. Milestones 4 and 5 are polish.

## 6. Testing

**Automatic, no GPU needed**

- Road pieces cover the whole view at any distance, with no gaps.
- Across 10,000 seeded rows, every row has a safe lane that can be reached in time.
- The same seed gives the same rows.
- Own color scores once. Another color ends the run. An empty lane does nothing.
- No block is skipped at top speed with a 50 ms step.
- The ball never leaves the three lanes.

**By hand, on each platform**

- Left and right are not mirrored.
- `scene.probeDepthConflicts()` reports no flickering surfaces.
- Pausing the app and coming back does not jump the game forward.

**Performance:** 60 fps on a real mid-range Android phone, measured with `flutter run --profile`. Debug timings do not count. If it is slow: shorten the shadow distance, then lower the render scale, then turn shadows off.

## 7. Risks

| Risk | Plan |
| --- | --- |
| Flutter GPU fails on a given phone | Milestone 0 tests this first. Web is the fallback. |
| `flutter_scene` changes often and breaks APIs | Exact version pin and a committed `pubspec.lock`. Upgrade only on purpose. |
| First-draw stutter | `SceneView(warmUp: true)` prepares shaders behind a loading screen. |
| Old samples use the old axes | Check the forward direction in any sample from before 0.25. |
| Web is slower than native | Keep the scene simple, and set `scene.renderQuality.adaptive = true`. |

## 8. Decisions to confirm

Work can start with the defaults.

1. **Scoring:** only your own color scores, and a wrong color ends the run. *Default: yes.*
2. **Color changes:** the ball changes color every 10 points. *Default: yes.* The simpler choice is one color per run.
3. **First phone target:** Android. *Default: yes.*
4. **License for this repo:** none chosen yet, so others may read the code but not reuse it. MIT would allow reuse.

## 9. Sources

- [flutter_scene on pub.dev](https://pub.dev/packages/flutter_scene): version, Flutter requirement
- [flutter_scene repo](https://github.com/bdero/flutter_scene): README, changelog, light fix
- [Migrating to 0.25](https://github.com/bdero/flutter_scene/blob/master/doc/migrating_to_0_25.md): axes
- [dashsurfers](https://github.com/bdero/dashsurfers): endless road design
