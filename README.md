<div align="center">

![Polygon Jumper](docs/Postershot.png)

# Polygon Jumper

**A puzzle platformer made entirely of polygons, where you play a triangle that can stick to any surface at any angle.**

A solo summer project built in Unity 6 (May to August 2026).

[![Play on itch.io](https://img.shields.io/badge/Play%20on-itch.io-fa5c5c?logo=itchdotio&logoColor=white)](https://typevoidgames.itch.io/polygon-jumper)
![Unity](https://img.shields.io/badge/Unity-6%20(URP)-black?logo=unity)
![Genre](https://img.shields.io/badge/Genre-Puzzle%20Platformer-orange)
![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Mac%20%7C%20Linux-blue)
![Team](https://img.shields.io/badge/Team-Solo-green)

</div>

---

## Table of Contents

- [About the Game](#about-the-game)
- [Features](#features)
- [Controls](#controls)
- [Technical Overview](#technical-overview)
- [Technical Challenges and Solutions](#technical-challenges-and-solutions)
- [What I Learned](#what-i-learned)
- [Running the Project](#running-the-project)
- [Credits and Acknowledgements](#credits-and-acknowledgements)
- [Licence](#licence)

---

## About the Game

Polygon Jumper is a puzzle platformer set in a world built from regular polygons. You play as a triangle making its way through 16 levels, jumping from one polygon to the next, avoiding spiked hazards and chaining together tricky jumps until you reach the portal at the end of each level.

What makes it unusual is how the triangle moves. It can **attach itself to any surface, at any angle**, and travel freely around the perimeter of any polygon, over corners and onto the underside, like a magnet. Jumping is the only way to leave a surface, and the jump always launches perpendicular to the surface you are standing on. That means the angle of the surface you jump from is part of every puzzle.

![Gameplay: spiked polygons](docs/Screenshot%202026-09-11%20134222.png)

As you progress you unlock new abilities that expand how you move:

| Ability | Unlocked after |
| --- | --- |
| **Air dash** | Level 4 |
| **Double jump** | Level 8 |
| **Rotation** (and with it, redirection pads) | Level 12 |

The visuals were driven by a limitation. I am not an artist, so rather than hand-drawn assets I chose a style built from regular polygons and custom shaders, and the look of the game (and a good deal of its gameplay) grew out of that decision.

## Features

- **Stick-anywhere movement.** Walk around any polygon's perimeter, wrap around its corners and keep going with a single held input.
- **Perpendicular jumps.** Jump direction depends on the surface you are standing on, so some jumps are only possible from certain faces.
- **Three unlockable abilities:** air dash, double jump and rotation.
- **Redirection pads.** Enter a pad and all of your incoming momentum is captured. Rotate to aim it, then release to be fired out in the new direction. For example, a pad can turn sideways momentum into vertical momentum.
- **Checkpoints and spikes.** Spikes kill on touch, shattering the triangle into small fading pieces before a prompt respawn. Some levels have checkpoints to make progress easier.
- **16 levels**, with no timer and no collectibles, so the focus stays on movement.
- **Keyboard and controller support** using Unity's new Input System.
- **Custom visuals.** Everything in the foreground is a procedurally generated polygon with custom shaders, including fiery crystalline spikes, electricity, mist and a swirling portal.

![Redirection pad powered, with its aiming arrow](docs/Screenshot%202026-09-11%20134549.png)

## Controls

| Action | Keyboard | Controller |
| --- | --- | --- |
| Move along a surface / in the air | **W A S D** | Left stick |
| Air dash (once unlocked) | **Left Shift + A / D** | Left trigger + left stick |
| Jump, and release from a redirection pad | **Space** | South button |
| Rotate (once unlocked) | **Q / E** | Bumpers |
| Move the camera | **Arrow keys** | Right stick |

Holding jump gives a higher jump, and releasing it early ends the jump sooner. Air dash and double jump each reset when you land on a surface.

![Checkpoint](docs/Screenshot%202026-09-11%20134738.png)

## Technical Overview

| | |
| --- | --- |
| **Engine** | Unity 6, 2D gameplay in the Universal Render Pipeline |
| **Language** | C# |
| **Input** | Unity's new Input System (keyboard and gamepad) |
| **Visuals** | Procedural polygon meshes and Shader Graph shaders |
| **Platforms** | Windows, Mac and Linux builds (tested on Windows only) |
| **Team** | Solo project |
| **Development time** | May to August 2026 |

### Architecture

The player is driven by a **state machine**. Each state is a class deriving from an abstract `PlayerState` with two responsibilities: decide whether to hand over to another state (`CheckConditions`), and compute this frame's movement (`UpdatePlayer`). The states are `Grounded`, `Sticking`, `Jumping`, `Falling`, `AirDash`, `DoubleJump`, `Redirection` and `Completion`.

Every physics tick, the active state runs and the resulting vectors are combined into the body's velocity:

```csharp
private void HandleMovement()
{
    playerState.CheckConditions();
    playerState.UpdatePlayer();
    rb.linearVelocity = verticalVector + horizontalVector + additionalVector;
}
```

Unity physics is used for contact detection, while the behaviour of every state is authored explicitly. Global happenings such as player death, level reset, pausing and portal entry are communicated through a **ScriptableObject event channel** (`GameEvent`), so the player, UI and level logic stay decoupled. A global player-state object stores the respawn point and which abilities have been unlocked, so progress persists across respawns.

## Technical Challenges and Solutions

### 1. Sticking to and walking around polygons

**Challenge.** The signature mechanic is that the triangle sticks to any surface like a magnet and can walk around the whole perimeter of a polygon. I first tried to build it on Unity's existing physics architecture, but it never felt right. The triangle either over-rotated, bounced or recoiled on contact, or, when I froze certain rotations to stop that, it either got stuck in one place with no way to move or could move but could no longer rotate. What I wanted was a clean magnetic stick that is not only numerically accurate but also behaves the way a player expects.

**Solution.** I replaced the physics reaction with a **custom sticking state** and a hand-written collision resolver. The approach is not exotic. It is a careful decision tree:

1. **Detect contact.** Each of the triangle's faces casts a box outward. The closest hit gives the surface normal (which becomes the new gravity direction), the contact point and the polygon being touched.
2. **Classify the collision.** There are four cases, depending on whether the triangle hit with a corner or with a face, and whether it hit a corner or a face of the polygon.
3. **Resolve each case separately.** Each case compares vectors and dot products to decide which triangle face should align with which polygon face, then runs a verification step that depends on the case. Typically that means checking for edge cases (such as landing almost exactly on a corner) and correcting based on the outcome.
4. **Snap with a pivot.** The triangle rotates around the contact point until its face normal matches the target normal, then hands over to the grounded state.

```csharp
// Rotate around the sticking point at a capped speed until the faces align
Vector2 desiredNormal = -targetNormal;
float angleDelta = Vector2.SignedAngle(currentNormal, desiredNormal);
float step = 720f * Time.deltaTime;
float rotationThisFrame = Mathf.Clamp(angleDelta, -step, step);

Vector2 offset = (Vector2)transform.position - stickingPoint;
Vector2 rotatedOffset = Quaternion.Euler(0f, 0f, rotationThisFrame) * offset;
transform.Rotate(0f, 0f, rotationThisFrame);
transform.position = stickingPoint + rotatedOffset;
```

Landing near a corner is the hardest case, because either neighbouring face is a plausible target. For those ambiguous situations, one case **pre-computes the final result**: it simulates the rotation for each candidate face and raycasts from where the triangle would end up. If only one candidate would leave the triangle properly supported by the surface, that candidate wins. This stops the triangle rotating one way and then immediately correcting the other way.

```csharp
// Simulates where the face midpoint will be after rotating to a candidate face
private bool PredictPosition(Vector2 cornerPoint, Vector2 midpoint, Vector2 currentNormal, Vector2 candidateTargetNormal)
{
    float angle = Vector2.SignedAngle(currentNormal, -candidateTargetNormal);
    Vector2 predictedMidpoint = RotatePointAroundPivot(midpoint, cornerPoint, angle);
    RaycastHit2D hit = Physics2D.Raycast(predictedMidpoint, -candidateTargetNormal, 1f, groundLayer);
    if (!hit) return false;
    return hit.collider == currentSurface;
}
```

**Walking around corners.** While grounded, the triangle checks that the midpoint of its face is still supported by the surface. When it walks past a vertex and loses support, it finds the nearest corner, works out which neighbouring face is the new floor from the normals, and rotates around that corner. It then recalculates the travel direction so a single held input carries the triangle all the way around the polygon. A short post-correction window and a safety fallback to the sticking state keep edge transitions stable.

**Result.** A robust system that works with any regular polygon (the resolver relies on the target being regular), and the mechanic that gives the game its identity. It was one of the most time-consuming parts of the project and required many rounds of tuning.

### 2. Building a game with no art assets

**Challenge.** I chose polygons because I do not have a lot of artistic talent, especially for non-pixel-art assets. But that meant leaning on systems I had never used before: Unity's mesh creation API and Shader Graph. The game uses a large number of custom shaders, and not just for the coloured polygons. Spikes, electricity, mist, the redirection pad and a spinning, wobbling portal all needed their own.

**Solution.** Two parts:

- **Procedural polygons.** A `PolygonGenerator` component builds a regular polygon mesh from three inputs: number of sides, radius and rotation. It places points around a circle, builds a triangle fan from a centre vertex, generates UVs so shaders can work in normalised space, and writes the same points into a `PolygonCollider2D`. Visuals and collision therefore always match exactly, and a level designer can change a polygon by editing three numbers.
- **Shader Graph.** I learned Shader Graph from scratch and used it to build the whole look of the game.

```csharp
// Triangle fan: vertex 0 is the centre, the rest sit on the circumference
for (int i = 0; i < points.Length; i++)
{
    newTriangles.Add(0);
    newTriangles.Add(i + 1);
    newTriangles.Add((i + 1) % points.Length + 1);
}
```

**Portal shader.** The effect I am proudest of is the portal border, which I built entirely myself. I take two copies of the same oval template, one larger than the other. The larger one is multiplied by spinning Voronoi noise that has had some light pre-processing, and the result is added to the smaller oval. That gives an oval with a spinning, wavy edge, which I feed into the shader's alpha. A separate spiral feeds the colour. Because both the spiral and the border move over time, the portal feels magical.

Learning a new toolchain this deep took a very long time, but it was the biggest takeaway from the project, and the limits of the polygon style shaped the gameplay too.

### 3. Redirection pads (preserving momentum)

A redirection pad captures the player's momentum and lets them aim it. The `Redirection` state runs in three stages:

1. **Correction.** The triangle is smoothly pulled to the centre of the pad.
2. **Player control.** Momentum is frozen and stored. Rotating spins both the triangle and the stored momentum vector, and the pad's arrow shows where you will be sent.
3. **Ejection.** On release, the momentum is restored in the new direction and then decays. The following fall is flagged so that this boosted momentum is not clamped by normal air-speed limits.

```csharp
// While aiming: rotate the stored momentum, not just the sprite
preservedMotion = Quaternion.Euler(0, 0, rotationSpeed * Time.deltaTime) * preservedMotion;
float angle = Mathf.Atan2(preservedMotion.y, preservedMotion.x) * Mathf.Rad2Deg;
redirectPad.UpdatePointer(angle);
```

![Spiked polygon and the triangle's motion trail](docs/Screenshot%202026-09-11%20134127.png)

## What I Learned

**Seeing a long project through.** Polygon Jumper was my first long-term coding project, and the first game I made and published entirely myself. I had to plan the game out and carry it from start to finish: design, systems, levels, visuals, audio, polish and release. Finishing something of that size taught me far more than a series of small prototypes would have.

**Little and often.** The most valuable lesson for my productivity was to do at least a little bit every single day. Over a few months, small consistent sessions added up to a complete game, and they were far more effective than waiting for large blocks of free time.

**Shaders and procedural meshes.** This was my biggest technical takeaway. I went from never having used Shader Graph or the mesh API to building every visual in the game with them, including the portal, spikes, electricity and mist.

**Turning a limitation into a design.** I had no artistic talent to lean on, so I had to be creative with the visuals. That constraint led to the polygon world, which in turn led to the gameplay the game ended up with. The most distinctive part of the game came from working around something I could not do.

**State machines and custom collision handling.** Building the movement as an explicit state machine, and writing a custom collision resolver instead of fighting the physics engine, gave me a clear understanding of when to take control of a system rather than tune around it.

**Working with AI tools responsibly.** I used ChatGPT for debugging, for some debug visualisation scripts and for a few small functions inside the collision resolver (for example, finding which corner is closest to a collision point), and I learned much of Shader Graph by asking which nodes to combine to get a particular effect. In each case I decided what a function should do and how, I modified many of the lines I was given, and I corrected some that were wrong, which is why I read every line myself. The larger functions, where several others are called and bigger decisions are made, are entirely mine.

**What I would change.** At this stage of my Unity journey I had already settled on my workflow and preferred architecture, so there is nothing I would do differently on this project.

## Running the Project

**Play the game:** download a build from [itch.io](https://typevoidgames.itch.io/polygon-jumper). Windows, Mac and Linux builds are available, though the game has only been tested on Windows.

**Open the project:**

1. Install a Unity 6 editor through Unity Hub (the project uses the Universal Render Pipeline and the new Input System).
2. Clone this repository: `git clone https://github.com/MateuszGolebiewski591/PolygonJumper`
3. Add the project in Unity Hub and open it.

## Credits and Acknowledgements

Designed and developed by **[Mateusz Golebiewski](https://github.com/MateuszGolebiewski591)** (TypeVoidGames). The foreground visuals, shaders and most of the code were made by hand. The game was made possible by the following Unity Asset Store packs:

**UI and fonts**

- 2D Casual UI HD by MiMU STUDIO
- Bubble Font (Free Version) by Jazz Create Games

**Background**

- Night Mountain lake [SEAMLESS] by Pathway

**Sound and music**

- FREE Casual Game SFX Pack by Dustyroom
- Free Casual Music Pack by mk.matheusklein
- RPG Essentials Sound Effects - FREE! by leohpaz
- SoundBits Z Free Sound FX Collection by SoundBits | Sound Effects

**AI assistance**

- ChatGPT was used for debugging, some debug visual scripts and a few small snippets in the collision resolver, as described in [What I Learned](#what-i-learned).

## Licence

This project has no formal licence. It is open source for others to look at and learn from.
