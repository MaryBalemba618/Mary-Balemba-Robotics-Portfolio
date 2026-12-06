# Mary Balemba · Robotics Coursework Portfolio

**Houston Community College**  
Robotic Operating & Autonomous Systems & Platforms

This is my individual portfolio for the course. I used the SunFounder PiDog to connect the work I did on hardware, sensors, Python, and robot movement. The lab work was done with Group Three, which included Kim and Camila.

## Featured work

| Project | Focus | Evidence |
| --- | --- | --- |
| [PiDog build and lab progression](PIDOG_LABS.md) | Raspberry Pi OS, Robot HAT, servo control, sensors, and browser-based commands | [Timestamped course walkthrough](COURSE_WALKTHROUGH.md), [lab journal](lab-journal.html), [sensor summary](pidog-sensors.pdf) |
| [Group Three motion and behavior midterm](PIDOG_LABS.md#group-three-midterm) | Python motion practice, face tracking, and patrol | [Midterm report](group-3-midterm-report.docx) |
| [Two-group PiDog final project](final-lab/) | TCP messaging, simulated sensor inputs, command coordination, and fault handling | [Python demo](final-lab/demo.py), [test suite](final-lab/test_demo.py), [validation](final-lab/VALIDATION.md) |

**Skills and tools:** Python, Raspberry Pi 5, Linux, Robot HAT, servo control, ultrasonic distance sensing, computer vision, TCP and JSON, and Python unittest.

**Contact:** [Mary Balemba on GitHub](https://github.com/MaryBalemba618)

## Portfolio pages

For the interactive portfolio and embedded videos, [download the ZIP](https://github.com/MaryBalemba618/Mary-Balemba-Robotics-Portfolio/archive/refs/heads/main.zip), extract it, and open `index.html` in your browser. GitHub displays the HTML source in its file viewer.

- [Portfolio home](index.html) · coursework and Raspberry Pi 5 hardware
- [Lab journal and reflection](lab-journal.html) · six labs, build photos, a silent video, and my Group Three contributions
- [Illustrated glossary](glossary.html) · 26 terms with examples and credited photographs, screenshots, or published diagrams
- [Image credits](IMAGE_CREDITS.md) · image sources and reuse terms

## Coursework

| Assignment | What I worked on |
| --- | --- |
| [Robotics glossary](robotics-glossary.pdf) | Defined 26 terms, with examples and sourced images covering perception, movement, control, and autonomy. |
| [PiDog sensor one-pager](pidog-sensors.pdf) | Connected five sensor inputs to PiDog's decisions and its servo, light, and sound responses. Discussed semi-autonomy and basic testing precautions. |
| [Raspberry Pi 5 hardware](index.html#hardware) | Explained the Pi 5 processor, camera interfaces, GPIO, Robot HAT, connectivity, power, and cooling using PiDog V2 as an example. |

## Lab journal

| Lab | Focus | Work and takeaways |
| --- | --- | --- |
| 1 | Hardware and software | Helped prepare the OS and robotics libraries. The group verified setup and sound playback. |
| 3 | Motion and action control | Practiced wake, sit, stand, tail movement, and basic actions. Observed timing between commands. |
| 4 | Sensors, lights, and interactive shell | Examined how to test sensor input and light or audio output one piece at a time. |
| 5 | Sensor-driven behavior and remote control, part 1 | Worked through an obstacle stop threshold and how to map remote commands to actions. |
| 6 | Remote control, part 2 — web apps | Studied browser-to-robot commands, feedback, and what should happen if the connection drops. |
| 10 | Autonomous navigation and multi-sensor fusion | Described a design using distance, camera input, and orientation, with a stop condition for missing or conflicting readings. |

## Group Three midterm

[Group Three midterm report (Word)](group-3-midterm-report.docx) documents our Python practice with standing, sitting, lying down, barking, tail wagging, and PiDog’s built-in face-tracking and patrol routines.

## Two-group final lab

- [Course walkthrough](COURSE_WALKTHROUGH.md) · six lab descriptions with timestamped YouTube chapters
- [Final lab files](final-lab/) · browse the briefs, command contract, test plan, validation, and Python code individually
- [Download the two-robot final demo](https://github.com/MaryBalemba618/Mary-Balemba-Robotics-Portfolio/raw/refs/heads/main/pidog-two-robot-final-demo.mp4) · 3:33 MP4 with original audio
- [Download the classroom demo](https://github.com/MaryBalemba618/Mary-Balemba-Robotics-Portfolio/raw/refs/heads/main/pidog-lab-demo-muted.mp4) · silent MP4
- [SharePoint copy](https://houcomcol-my.sharepoint.com/:v:/r/personal/w1419143_student_hccs_edu/_layouts/15/stream.aspx?id=%2Fpersonal%2Fw1419143%5Fstudent%5Fhccs%5Fedu%2FDocuments%2Fngocbaokim%2Enguyen%2C%20camila%2Eferreiradasilva%2C%20marynyando%2Ebalemba%2C%20peter%2Efasipe%2C%20grace%2Enkazi%2C%20king%2Eowusu%2C%20John%20Nguyen%2EMOV&share=cQpjgw5T429hQLQZgGfvmOFgEgUDVlCQqvXMvoTIHTb5hDCLsA) · HCC SharePoint recording
- [Final lab handoff (ZIP)](pidog-final-lab-handoff.zip) · overview, roles, interface contract, test plan, validation notes, and runnable Python example

## My part in the group work

I helped set up the PiDog software, tested speaker output, and practiced the robot's basic movements with the group. Those separate tests gave us a way to track down problems. I treated camera-based greeting and following, voice requests with Ollama, and autonomous navigation as designs that need individual tests before I could call them finished. Our group planned to pair with another team during finals.

The [build photo sequence and silent demo](lab-journal.html#lab-media) show our PiDog in the classroom. The [Raspberry Pi 5 group report](raspberry-pi-5-group-report.pdf) is credited to Kim Nguyen, Mary Balemba, and Camilla Ferreira.

## References

- [SunFounder PiDog documentation](https://docs.sunfounder.com/projects/pidog/en/latest/)
- [Raspberry Pi 5 specifications](https://www.raspberrypi.com/products/raspberry-pi-5/)
