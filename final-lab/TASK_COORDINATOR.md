# Unassigned task — coordinator and integration

Owner: not yet assigned. This may be allocated to an existing contributor after explicit team agreement. It is not automatically part of John's communications assignment.

Read SHARED_TECH_BRIEF.md, INTERFACES.md, and example/contracts.py from the agent-project folder. Own the encounter state machine, system-level config, event ordering, sensor freshness checks, calling/listening turns, search/approach limits, readiness, dance start scheduling, cancellation, and final integration.

Use the communications owner's event/connection interface, Motion, Vision, and Performance adapters. Develop against fakes while these are unfinished. Readiness and stop messages must stay responsive during actions. Coordinate exclusive motion ownership for the performance adapter. The performance owner wraps existing dance/music; the coordinator invokes that adapter and does not rewrite choreography.

## Independent tests and acceptance

Cover a normal encounter; target missing/lost; blocked or invalid range; wrong-state events; timeout; STOP during step and dance; lost connection; duplicate start; failed/late start acknowledgment; and no automatic replay after reconnect. All are possible with fake collaborators. Supply one encounter runner and class integration instructions; physical acceptance remains separate.

## Copyable agent prompt

> I am explicitly assigned coordinator/integration. Read the shared brief, interface contract, and example. Build the encounter state machine against fake communications, Motion, Vision, and Performance components, preserving their interfaces. Do not assume John owns this task or the dance/music adapter. Integrate each owner's component progressively and report software and physical evidence separately.
