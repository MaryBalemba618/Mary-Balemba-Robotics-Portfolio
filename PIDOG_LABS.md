# PiDog build, motion, and sensor labs

## Problem and approach

I worked with Group Three to take PiDog from separate parts to a robot we could control and test. We assembled the servos and chassis around a Raspberry Pi and Robot HAT, prepared Raspberry Pi OS, installed the robotics libraries, and used a speaker test and basic motion commands to check the setup.

The [timestamped course walkthrough](COURSE_WALKTHROUGH.md) connects the six lab sessions to the SunFounder build tutorial. The [lab journal](lab-journal.html) includes build photos and notes on sensor feedback, remote control, and multi-sensor navigation.

## Group Three midterm

We practiced standing, sitting, lying down, barking, and tail wagging, then used PiDog's face-tracking and patrol examples. The [original midterm report](group-3-midterm-report.docx) records the practice and observations. The work showed how testing one action at a time helped us catch setup and timing issues early. The report records classroom observations. The runnable simulation for the two-robot project is in [final-lab](final-lab/).

## Reproduce the hardware exercises

Use a SunFounder PiDog and Raspberry Pi with the appropriate Robot HAT. Follow the [official assembly and software instructions](https://docs.sunfounder.com/projects/pidog/en/latest/) for the kit version. The [vendor Python examples](https://docs.sunfounder.com/projects/pidog/en/latest/python/play_with_python.html) provide the code for basic motions and sensor exercises. Start with the speaker and isolated motion tests before working through the walkthrough in lab order.

## Data and next steps

The labs use live input from the robot rather than a downloaded dataset. The [sensor summary](pidog-sensors.pdf) explains the inputs and corresponding responses. My next step would be to record repeated distance and camera observations and measure how consistently the robot stops when conditions change.
