# Song of the Dead

A third-person action game in Unity 6 and C#, set in the Norse realm of the dead. Ten missions are planned.

This page shows what has been built and how four hard problems were solved, with pictures and measurements. The source code is private because the game is headed for commercial release.

[![Watch the trailer: Hallvard holds his shield against the Shore Warden's cleaver](images/film.jpg)](https://youtu.be/JFiDD_-Y0l4)

**[Watch the trailer on YouTube](https://youtu.be/JFiDD_-Y0l4)** (51 seconds). Its fights were staged in the game, using moves from a library of 187 sword and shield animations that is not in the playable build yet.

## At a glance

| | |
| --- | --- |
| Combat | Three-hit chain, heavy attack, block, shield bash, dodge roll, target lock |
| Enemies | Axe and spear skeletons, a ghost that fades and flanks, a two-phase boss |
| Tests | 319 automated tests passing on 25 December 2026, plus a run that plays the whole mission |
| Performance | 57 to 75 fps on average in fights and crowds, 1080p, Apple M1 Pro (30 November 2026) |
| Platforms | Windows and macOS |

![Four places in the first mission](images/level.jpg)

## Tools

| Tool | Used for |
| --- | --- |
| Unity 6.3 (URP) | Game engine: levels, lighting, physics and builds |
| C# | Combat, enemies, camera, interface and automated tests |
| Pixal3D | AI image-to-3D: the first version of each character, generated from a four-view drawing |
| Blender 5.3 | Rigging, rebuilding hands, clean-up, reducing the models and export to Unity |

## Four problems, and how they were solved

### 1. Feet that slid across the ground

When several actions were pressed quickly, the hero glided. It looked like one bug. Measuring his drawn feet through 29 quick combinations showed four:

- A roll pressed at the end of a roll was never played. The animation compared actions by name, so "roll" after "roll" looked like nothing new.
- The roll moved him at one speed throughout, but its animation had almost stopped by the time he stood up.
- Animations that should start part-way through started too far in.
- Feet were dragged from one stance to the next.

**Fix:** every start of an action is counted, not just named. The roll travels as its animation does. One rule covers the rest: a foot that is down stays where it is, and takes a step when it is left out of place.

| Metres of gliding | Before | After |
| --- | --- | --- |
| Roll, then roll | 7.6 | 0.5 |
| Run, then attack | 1.9 | 0.2 |
| All 29 combinations | 74.2 | 7.9 |
| One minute of button mashing | 180.8 | 17.2 |

Nine new tests hold it. All nine fail on the old build.

![Twelve frames of the same key presses, before and after](images/feet-before-after.jpg)

The before pictures here and in the next section are the current game with only that fix taken out. In all of them the shield follows a newer rule that keeps it clear of the arm and the ground; that rule is not in the playable build yet.

### 2. Fighters standing inside each other

Shields and arms passed through opponents at close range. The obvious fix was to enlarge each character's collision shape. That was ruled out, because attacks are measured to that shape, so every enemy would have become easier to hit.

**Fix:** a separate personal space, kept by whoever moves. It is wide enough for two shields and still inside every weapon's reach.

**The first measurement was wrong.** It reported success, but the enemies in it stood still and characters off camera were not animated. Repeated with both sides fighting, it found shields overlapping in 37 of 73 samples as the player pressed in. After a wider spacing: 0 of 73. Shields can still brush for a moment during light attacks and rolls.

The test now checks the two shields against each other during a fight. A test that only compared distances could not have seen the fault.

![Close combat before and after](images/spacing-before-after.jpg)

### 3. Scenery the hero could walk into

He could stand inside rocks, trees and dropped gear. Collision shapes had been typed by hand, separately from the visible ones, and 21% of the visible surface at body height was not solid.

**Fix:** one rule for the whole game: what is seen is solid. The level builder now makes each collision shape from the visible faces, so new scenery gets it without extra work.

| | Before | After |
| --- | --- | --- |
| Points on visible surfaces that are not solid, of 457,361 | 97,688 | 742 |
| Samples with his legs inside dropped gear | 173 of 182 | 1 of 181 |

The remaining 742 points are hanging cloth and places he cannot reach.

![A dropped shield before and after](images/solid-before-after.jpg)

### 4. A beard that passed every still picture

The hero's braided beard sank into his fur collar whenever he turned his head. It was given five joints, turned each frame by as little as keeps it on top of his clothes.

The first version looked right in every still pose. In motion it twitched: a joint reversed direction 12,189 times across the 29 combinations, because each frame was solved from scratch. Continuing from the previous frame brought that down to 145.

| | Before | After |
| --- | --- | --- |
| Poses with the beard more than 2 cm inside his clothes | 130 of 208 | 1 of 208 |

![The beard and collar before and after](images/beard-before-after.jpg)

## How combat fits together

```mermaid
flowchart LR
    A[Input] --> B[Hero combat]
    E[Enemy brains] --> C
    B --> C[Attack in progress]
    D[(Attack data)] --> C
    C --> F[Hit result]
    F --> G[Health and stagger]
    F --> H[Hit-stop, camera shake, sound]
    B -. watched by .-> I[Animation]
```

Timing comes from attack data, never from the animation. Damage, reach and the moment a blow lands can be tuned without touching a clip, and each animation is fitted to its attack. Animation only watches combat, so it cannot change who gets hit.

A separate test scene runs fixed fights with the frame rate held at 30, 60 or 120 per second.

## How each fix is made

1. Reproduce the fault and measure it on what the player sees.
2. Find the cause, and check that the measurement itself is sound.
3. Prefer one general rule over a patch for each object.
4. Add a test that fails on the old build.
5. Record what was left unfixed, and why.

## Contact

Louis Obi, Manchester, UK · [LinkedIn](https://www.linkedin.com/in/louis-obi/)

I am happy to walk through the code on a call.

© 2026 Louis Obi. All rights reserved. The text and pictures may not be reused without permission.
