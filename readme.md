# CARLA Motion Planning Project

A Python-based autonomous driving motion planning project built for the CARLA simulator. The planner follows a global waypoint path while handling static obstacles, stop signs, and lead-vehicle behavior through behavior planning, local trajectory generation, collision checking, path selection, and velocity profile generation.

## Project Overview

This project implements a complete local motion planning stack for an ego vehicle in CARLA. The planner generates multiple candidate paths, checks them for collisions, selects the safest path closest to the lane centerline, and computes a velocity profile for lane following, stopping, and lead-vehicle handling.

## Key Features

- Behavior planning state machine for lane following, stop-sign deceleration, full stop, and resume behavior.
- Local path generation using spiral optimization and lateral goal-state sampling.
- Circle-based static collision checking with path selection based on safety and centerline tracking.
- Velocity profile generation for nominal driving, stop signs, and lead-vehicle following.

## Main Files

- `behavioural_planner.py` — behavior planning and stop-sign state machine logic
- `local_planner.py` — goal-state sampling and candidate path generation
- `path_optimizer.py` — spiral path optimization and sampling
- `collision_checker.py` — collision checking and best-path selection
- `velocity_planner.py` — speed profile generation
- `module_7.py` — CARLA client entry point
- `controller2d.py` — low-level vehicle controller

## How to Run

Start the CARLA simulator, then run the Python client from the project folder:

```bash
python module_7.py
```

On Ubuntu, use:

```bash
python3 module_7.py
```

## Outputs

After a successful simulation run, the client generates output files such as:

- `controller_output/trajectory.txt`
- `controller_output/collision_count.txt`
