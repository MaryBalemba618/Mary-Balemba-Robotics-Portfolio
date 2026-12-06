# Runnable interface example

Python 3.10+, standard library only. No installation or robot needed. From the handoff folder:

```sh
python3 example/demo.py
python3 example/demo.py --scenario blocked
python3 example/demo.py --scenario not-found
python3 example/demo.py --scenario disconnect
python3 -m unittest discover -s example -p 'test_*.py' -v
```

Both dog tasks use a real loopback TCP connection and the same frame format. Sensors, movements, dance and music are deterministic placeholders. Normal finishes both peers; failure scenarios stop both and do not dance. A zero exit status means the selected scenario produced its expected outcome.

- contracts.py: fixed local interface signatures; everyone receives this file.
- wire.py: working bounded newline JSON exchange and envelope checks; Person 1 extends it.
- fakes.py: independent component substitutes; all owners retain fake tests.
- demo.py: small fixed exchange showing how the interfaces connect.
- test_demo.py: tests normal/failure paths and TCP stream framing/identity checks.

This is a teaching/contract skeleton, not a deployable robot application. Do not insert Pidog construction into imports or the fake runner. Hardware mode must be an explicit separate entry point once adapters exist. The final implementation needs background message dispatch, heartbeat, retry handling, complete payload/state validation, clock checks and continuous stop handling as specified in INTERFACES.md. The sample's short shared-host start timer is not a demonstrated two-Pi synchronization solution.
