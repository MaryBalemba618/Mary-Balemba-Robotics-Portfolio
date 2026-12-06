# Two-group PiDog final lab

See the [recording and command sequence](../README.md#two-group-final-lab) and [download the full handoff](../pidog-final-lab-handoff.zip). The files below document how the two groups planned and tested their coordinated demo.

| Area | Files |
| --- | --- |
| Start here | [Handoff homepage](Open-Me.html), [Overview](README.html), [Getting started](AGENT_START.md), [Implementation instructions](ASSISTANT_INSTRUCTIONS.txt) |
| Design and testing | [Technical brief](SHARED_TECH_BRIEF.md), [Interface contract](INTERFACES.md), [Classroom test plan](CLASS_TEST_PLAN.md), [Validation](VALIDATION.md), [Handoff data](handoff.json) |
| Roles | [Communication](PERSON_1_COMMUNICATION.md), [Sound and movement](PERSON_2_SOUND_MOVEMENT.md), [Vision](PERSON_3_VISION.md), [Coordination](TASK_COORDINATOR.html), [Dance and music](TASK_DANCE_MUSIC.md) |
| Simulation | [Run instructions](EXAMPLE_README.md), [Demo](demo.py), [Contracts](contracts.py), [Simulated devices](fakes.py), [Message transport](wire.py), [Tests](test_demo.py), [Code listing](CODE.html) |

## Problem, approach, and results

We needed two classroom PiDogs to coordinate an encounter and stop safely when an obstacle, missing target, or lost connection interrupted the sequence. The handoff defines a TCP/JSON message contract, assigns communications, sound and movement, and vision roles, and uses a bark cue, color marker, distance checks, and a readiness exchange to coordinate the planned routine.

The runnable example exchanges messages over local TCP and uses deterministic stand-ins for sensors and motion. The normal scenario completes and the three fault scenarios stop as expected. Nine automated tests cover scenario outcomes and message framing. See [validation notes](VALIDATION.md) for the simulation results and the [recorded classroom demo](../README.md#two-group-final-lab) for the physical robots.

## Run the simulation

From the repository root, use Python 3.10 or later. The simulation needs only the Python standard library.

```sh
cd final-lab
python3 demo.py
python3 demo.py --scenario blocked
python3 demo.py --scenario not-found
python3 demo.py --scenario disconnect
python3 -m unittest -v test_demo
```

## Data and next steps

The demo uses synthetic observations in [fakes.py](fakes.py) and demonstration messages defined in [contracts.py](contracts.py) and [wire.py](wire.py). No external dataset, account, or physical PiDog is needed for the simulation. The [classroom test plan](CLASS_TEST_PLAN.md) describes what to check on the hardware. Testing in stages made it easier to isolate communication, sensor, and motion problems. The next step is to test timing and stop behavior on two physical units with their real hardware adapters.

## Original handoff overview

# PiDog team handoff

Prepared November 9, 2026. Interface version 1.0.

For browser reading, open **../Open Me.html** at the package top level. Browser pages are inside `../documents/`. Keep the extracted folder together.

Two SunFounder PiDog V2 robots find each other, meet, and perform existing dance actions while one plays existing music. Use SunFounder implementations first. This is a planning and interface example package, not a hardware-ready application.

## Coding-agent entry

Any coding assistant can start by reading the ordinary text file `ASSISTANT_INSTRUCTIONS.txt` and the optional structured index `handoff.json`; no automatic instruction-file loading is assumed. `AGENT_START.md` contains a copyable assignment prompt. The user supplies their role number; agents must not choose a role automatically.

## Give everyone these files

- [Shared technical brief](SHARED_TECH_BRIEF.md)
- [Interface contract](INTERFACES.md)
- [Class test plan](CLASS_TEST_PLAN.md)
- [Runnable example](EXAMPLE_README.md) and all files in `example/`

Then give each person their own task brief:

1. [Person 1 — communications (John)](PERSON_1_COMMUNICATION.md)
2. [Person 2 — sound and movement](PERSON_2_SOUND_MOVEMENT.md)
3. [Person 3 — vision](PERSON_3_VISION.md)

Confirmed assignment: John handles communications only. Sound/movement and vision owners still need names. Coordinator/integration and dance/music adaptation are separate unassigned workstreams; see their task briefs below. These may be assigned to existing contributors by team agreement, but are not automatically John's responsibility. John can provide his old dance/music code to whoever takes that work.

- [Unassigned — coordinator and integration](TASK_COORDINATOR.html)
- [Unassigned — dance and music](TASK_DANCE_MUSIC.md)

## Start independently

Read the shared brief and contract, then use the copyable agent prompt at the end of your task brief. The supplied fake adapters allow everyone to work without another person's implementation or a real dog.

From this `agent-project` folder, with Python 3.10 or newer:

```sh
python3 example/demo.py
python3 example/demo.py --scenario blocked
python3 example/demo.py --scenario not-found
python3 -m unittest discover -s example -p 'test_*.py' -v
```

The example creates two simulated dog peers on a real local TCP connection. It is an executable contract illustration, not the final search algorithm. It neither imports SunFounder libraries nor claims to simulate physics, acoustic direction, or camera performance. Its fake dance and music stand in for your existing files, which have not been supplied.

Hardware adapters, automatic reconnection, heartbeat monitoring, continuous obstacle monitoring, dance clock synchronization, and the final deployment commands remain implementation tasks. The shared contract describes these requirements even where the example deliberately stops short.

See [validation record](VALIDATION.md) for what was actually checked.
