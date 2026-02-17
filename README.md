# Red Limit: Fighter Mission Simulator

A browser-based 3D fighter jet simulation game built with `Three.js`, featuring dynamic missions, weather systems, fuel management, flight warnings, and immersive jet audio.

## Features

- Fighter jet model with afterburner visuals
- Mission mode with waypoint objectives
- Weather system (`CLEAR`, `WINDY`, `STORM`)
- Adventure events (`CANYON RUN`, `MAGNETIC STORM`, `FUEL LEAK`)
- Fuel system with supply drops and fuel depletion failure
- Dynamic HUD panels (flight, mission, systems, controls)
- Live control panel with active key highlights
- Collision/crash effects with damage animation
- Score/value system with combo rewards
- Flight logs saved in `localStorage`

## Controls

- `W` / `S`: Increase or decrease throttle
- `Arrow Keys`: Fly and steer
- `Shift`: Afterburner boost
- `Space`: Reboot after crash
- `Click`: Start audio engine / controls
- `Menu`: Toggle sound and view flight logs

## Run

Because this project uses ES Modules and `importmap`, run it from a local server (not directly via `file://`).

Example:

```bash
npx serve .
```

Then open the local URL in your browser and launch `flightSimulation.html`.

## Main File

- `flightSimulation.html`

## Roadmap

- More mission variety and boss encounters
- Better atmospheric effects (cloud layers, fog volumes)
- Optional joystick/gamepad support
- Checkpoint save system

---

Built for immersive, high-speed arcade simulation gameplay.
# FlightSimulationGame
