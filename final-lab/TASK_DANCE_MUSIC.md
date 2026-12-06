# Unassigned task — dance and music adapter

Owner: not yet assigned. John can provide old dance/music scripts, but is assigned communications only. Do not assume that providing code makes him responsible for adapting, integrating, testing, or maintaining this component.

Read the shared brief and interface contract. Obtain the existing code and assets when available. Inventory callable entry points, dependencies, initial pose, duration, playback behavior, movement envelope, and cancellation support. Preserve existing choreography and music; do not rewrite it to fill missing information.

Implement Performance.dance(play_music) and Performance.stop using an injected shared robot instance. Only the designated music dog plays audio. Accept exclusive servo ownership from the coordinator; return completion after the real actions finish. Ensure supported stop APIs actually cancel playback/motion rather than merely cancelling an async wait.

## Independent tests and acceptance

With fake robot/audio drivers, verify one invocation per start, music enabled on only the designated peer, completion/failure reporting, and stop during playback/dance. Do not initialize hardware in imports or tests. Provide a standalone performance check and give the coordinator owner the adapter entry point, dependencies, and physical spacing requirements. Measure real duration/clearance and synchronization during class; do not claim the fake implementation verifies them.

## Copyable agent prompt

> I am explicitly assigned dance/music adaptation. Obtain the existing scripts John can provide, then wrap them behind the shared Performance interface without rewriting the routine. John owns communications, not this task. Test the adapter using fake drivers, coordinate exclusive motion ownership, and prepare a standalone hardware check. If source/assets are absent, keep a clearly labeled placeholder and list the exact missing inputs.
