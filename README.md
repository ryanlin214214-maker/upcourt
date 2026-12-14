# Upcourt After Hours

**A 3D basketball game by Ryan Lin** · Godot 4.7.2 · GDScript · v0.3.0

I made Upcourt around a simple play. Get the defender to lean one way, cross over, then time the release on an open jumper. In After Hours, you can take that same shot from five spots around the arc and try to go 25 for 25.

[Download the Mac game](https://github.com/ryanlin214214-maker/upcourt/releases/download/v0.3.0/Upcourt-After-Hours-macOS.zip) · [Get the Godot project](https://github.com/ryanlin214214-maker/upcourt/raw/main/Upcourt-Godot-Project.zip) · [Controls](#controls)

![Upcourt After Hours title and team selection screen](title.png)

## Pick a game

| Mode | How to win |
| --- | --- |
| **3-on-3 pickup** | First to 11. Shots inside the arc count for one, outside for two. Clear the ball beyond the arc after a defensive rebound or steal. |
| **5-on-5 exhibition** | Play four one- or two-minute quarters with a 24-second shot clock. Pause to substitute players. A tie sends the game to overtime. |
| **Three-point contest** | Shoot five racks in 60 seconds. Every fifth ball is worth two. The meter gets faster with each rack. A perfect round earns 30 points. |

![Three-point contest with the shot meter near the green window](contest.png)

## Play on Mac

1. Download and unzip **Upcourt-After-Hours-macOS.zip**.
2. Open **Upcourt After Hours.app**. Choose a mode and a team.
3. Hold **Space** to start your shot. Release when the white marker reaches green.

In the contest, a green release always goes in. In a match, distance, player ratings and defensive pressure also matter. For a dunk, drive within 2.45 metres of the rim with at least 12 energy and tap **Shift + Space**.

The Mac build is ad-hoc signed and has not been notarized by Apple. The game has been tested on Apple Silicon. Intel performance and physical gamepad feel are unverified.

## Controls

| Action | Keyboard | Controller |
| --- | --- | --- |
| Move | WASD or arrows | Left stick |
| Sprint | Shift | RT |
| Shoot or lay up | Hold and release Space | Hold and release X |
| Dunk near the rim | Shift + Space | RT + X |
| Pass, request the ball or steal | E | A |
| Switch player | Q | LB |
| Block or rebound | R | Y |
| Crossover | F | B |
| Between the legs | C | RB |
| Behind the back | V | Right stick click |
| Switch cameras during play | Tab | D-pad up |
| Pause or resume | Esc | Start |

Aim a pass with the movement controls. With no direction held, the passer favours an open teammate. Opponents can contest, block and rebound. Only your team can steal and intercept passes.

| Half-court pickup | Full-court exhibition |
| --- | --- |
| ![Three-on-three on the After Hours court](pickup.png) | ![Five-on-five in the sideline broadcast view](exhibition.png) |

## Inside the project

I built the court and players from 3D geometry in Godot. The game uses a shared movement model, a timed shot meter and a ball trajectory calculated from the release point to the rim. After Hours adds a tracking camera, a maple floor shader, power dunks, original music and a local contest record.

- **Run it** — Extract the Godot project ZIP, import `project.godot` in Godot 4.7.2, then press F5. No add-ons are required.
- **Gameplay** — `scripts/game.gd` handles possession, shot timing, scoring and the camera. The player, arena and HUD scripts handle motion and presentation.
- **Rosters** — Edit four fictional teams through **Rosters / Create player** or change the defaults in `data/rosters.json`. Custom rosters and the contest record save under `~/Library/Application Support/Upcourt After Hours/` on Mac, separate from older versions.
- **Tests** — 85 automated checks passed, including complete 3-on-3 and 5-on-5 matches, a 30-point contest, buzzer shots and camera clearance.

Run the checks from the project folder with Godot on your PATH.

```sh
godot --headless --import
godot --headless --path . --script res://tests/match_checks.gd
```

Upcourt is local single-player. It uses simplified contact and rebound rules. Fouls, free throws and online multiplayer are outside this version.

Built with [Godot Engine](https://godotengine.org/license/).
