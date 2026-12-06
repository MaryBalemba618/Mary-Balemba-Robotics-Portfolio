# PiDog course walkthrough

The [SunFounder PiDog V2 YouTube tutorial](https://youtu.be/nF2B75uMxYI) shows the build and software setup. The lab activities below build on the hardware shown in each chapter.

| Lab | Tutorial starting point | Lab process |
| --- | --- | --- |
| Lab 1 · Hardware and software | [00:55](https://youtu.be/nF2B75uMxYI?t=55) | Set up the Raspberry Pi and Robot HAT, assemble the chassis, then use the software setup chapter at 22:32 to connect the hardware to Raspberry Pi OS and the PiDog libraries. Verify the speaker with a sound test. |
| Lab 3 · Motion and action control | [10:53](https://youtu.be/nF2B75uMxYI?t=653) | Use the servo connections chapter to trace a motion command to a wired joint. In the lab, run wake, stand, sit, and tail actions one at a time and check that each action finishes before starting the next. |
| Lab 4 · Sensors, lights, and the Python shell | [12:40](https://youtu.be/nF2B75uMxYI?t=760) | Locate the RGB board and IMU, then use the interactive shell to read an input and verify a visible or audible response. The camera, ultrasonic module, and touch switch are shown later in the assembly tutorial. |
| Lab 5 · Sensor-driven behavior and remote control | [19:46](https://youtu.be/nF2B75uMxYI?t=1186) | Use the ultrasonic module to connect a distance reading to a stop rule. Test distances near the cutoff, then map remote controls to actions and verify that a stop command takes effect. |
| Lab 6 · Web-based remote control | [22:32](https://youtu.be/nF2B75uMxYI?t=1352) | Start from a working software setup. In the web-control lab, trace a command from the browser over Wi-Fi to the robot, check the action and feedback, and review what happens if the connection drops. |
| Lab 10 · Autonomous navigation and sensor fusion | [19:09](https://youtu.be/nF2B75uMxYI?t=1149) | Use the camera and ultrasonic chapters alongside the IMU chapter at 12:40. In the lab design, combine target direction, obstacle distance, and orientation to decide when to move or stop. |

## Two-group final demo

The handoff starts with a TCP connection and bark cue. The approach design uses sound direction, a camera color marker, and distance checks. Both robots exchange readiness before the coordinated dance, with music assigned to Robot B. The [final lab files](final-lab/) include the command contract, test plan, simulation, and validation notes. The [physical demo recording](pidog-two-robot-final-demo.mp4) shows both groups’ PiDogs in motion.
