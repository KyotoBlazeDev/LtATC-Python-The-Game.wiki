# Gameplay Guide

LtATC uses simplified simulation rules for an educational game. Its distances, decisions, and clearances are not operational air traffic control guidance.

## Modes

**Story Mode** has four chronological, source-labeled decision studies. Use **Story objective** buttons to review evidence, choose a safety response, and read the documented outcome. **Next dialogue** advances narration; **Retry checkpoint** restores the latest decision stage. Standard clearance buttons are reserved for Lesson and Sandbox modes. See [[Incident Studies]].

**Lesson Mode** has three guided exercises covering departure, heading, and separation. Lesson 3 pauses at the training safety boundary and offers a safe retry.

**Sandbox Mode** allows free experimentation with traffic, weather, time, and simulation speed. Spawn or remove aircraft, pause or resume, and adjust scenario labels. Up to 30 unique aircraft can be active. Safety checks block invalid transmissions; predicted separation warnings appear on radar.

Sandbox separation alert settings are **Warn px** (predicted horizontal warning distance), **Critical px** (current horizontal critical distance), and **Vertical ft** (vertical filter for both). Critical distance cannot exceed warning distance. **Defaults** restores 80 px, 40 px, and 1,000 ft. These are game values, not operational minima.

## Select aircraft

- Click an aircraft marker.
- Press **Tab** or **Shift+Tab** to cycle through aircraft.
- Press **1–9** to select the matching numbered aircraft; **0** clears selection.
- Press **Ctrl+Tab** or **Ctrl+Shift+Tab** to move keyboard focus among controls.

These shortcuts work in all three modes.

## Pause and safety

Minimizing the game or switching to another app pauses gameplay. Click **Resume** when you return. Moving focus among controls inside LtATC does not pause it.

Training safety pauses critical traffic in Lesson and Sandbox modes. With training safety off, an airborne collision ends the session and offers **Retry** or **Main menu**. Retry begins a new session with safety on. Story Mode uses static, schematic aircraft positions and retains documented outcomes.

To see the game-over sequence, open Sandbox, click **Collision demo**, then **Resume**. The demo replaces current traffic and switches training safety off.

## Retro displays

**View → Teletext Display** opens a 40 × 25 character display with P100 Radar, P101 Traffic, P102 Runway, and P103 Alerts. Aircraft remain clickable on P100.

**View → DOS Console** opens an 80 × 25 tactical display. Enter `HELP` at the `C:\LTATC>` prompt for in-game commands. `DIR`, `TYPE`, `STATUS`, `SELECT <callsign>`, `PAUSE`, and `RESUME` are examples. These are game commands, not operating-system commands. DOS and Teletext displays are mutually exclusive.
