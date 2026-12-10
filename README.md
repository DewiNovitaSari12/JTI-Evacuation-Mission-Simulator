# JTI Evacuation Mission Simulator

Basic Physics Final Project 2026 · Group 2 · TI-1I · Jurusan Teknologi Informasi, Politeknik Negeri Malang

A web simulator that predicts how long a person needs to evacuate from floors 8 to 5 of the JTI building and which stairs are fastest. The map is a grid where 1 cell = 1 m. The A* algorithm compares the main stairs and the two emergency stairs by travel time, not only by distance.

## How to run

Open `JTI Evacuation Mission.html` in any web browser. No installation is needed.

## Physics used

| Concept | Formula | Used for |
| --- | --- | --- |
| Uniform linear motion (ULM) | s = v · t | walking at top speed, walking down the stairs |
| Uniformly accelerated linear motion (UALM) | v = v₀ + a·t, v² = v₀² + 2·a·s | speeding up from rest and after each corner, slowing down before a corner |
| Newton's second law | F = m · a | step force of each participant |
| Stair length | s = n · √(tread² + riser²) + landing | length of the stairs per floor |
| Percentage difference | \|A − B\| / B × 100% | manual vs program vs real time |

At every 90° corner the speed drops to half of v_max. The program calculates each route in two ways: with the formulas per straight segment (manual) and with a time-step simulation (Δt = 0.05 s), and shows the difference.

## Measured input data (trial 1)

| Participant | Mass (kg) | v_max (m/s) | a (m/s²) | F (N) |
| --- | --- | --- | --- | --- |
| Atha | 70.3 | 1.548 | 0.841 | 59.1 |
| Nabil | 65.0 | 1.176 | 0.754 | 49.0 |
| Cantika | 55.0 | 1.412 | 1.284 | 70.6 |

Stairs per floor: main stairs 11.00 m, emergency stairs 9.36 m (24 steps each). Full data: `Data_UAS_Physics_Group2` (Google Sheets).

## Features

- Start floor 8, 7 or 6 and target floor 7, 6 or 5
- Start room from the list or by clicking the map
- Closed stairs per floor and obstacles in the corridor
- Participant presets with measured data, or estimates from height and step force
- Playback at 1× to 50×, pause and skip to the end
- Hand calculation steps (Given → Formula → Substitution → Answer) for the fastest route
- Route table and time data as CSV

## AI use

The code was written with help from Claude (Anthropic). All measurements were made by the group, and every member can explain the code and the physics.
