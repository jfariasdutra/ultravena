---
title: Updates
nav: Updates
order: 8
summary: What changed and when, newest first.
updated: 2026-12-02
---

## 2 Dec 2026 · Version 8, the probe measures the arm itself

Version 8 changes how the machine learns the shape of the arm and fixes a list of details found in a last review before the build, with the estimated cost unchanged at about $1,390. Every page, the 3D model and the downloads now show version 8.

- The probe now touches the skin very lightly every 20 mm, and the heights of those touches give it the height and slope to hold along the arm. Tilt across the arm is corrected from the ultrasound image itself, by keeping the skin layer equally bright on both sides.
- Gel goes onto the probe face before the touches, so nobody handles the arm once it has been measured.
- The tracking markers on the probe head now face upward on two opposite corners, because the overhead webcam saw the old front marker almost edge-on.
- The distance sensors are drawn at their real size on shelves under the holder, and their job is now only to find the skin and the arm's edges.
- The head sensor board is a larger one with pins to spare, the hand grip slides to suit different arms, and the probe cable is clipped above the load cell so its drag is not mistaken for contact.
- On safety, the Teensy can now cut motor power by itself through a stop switch on the relay, the supply terminals are covered and the frame is earthed, and servo torque and motor current are turned down so nothing can push hard sideways on the arm.

## 26 Nov 2026 · Design version 7 after the team review

The design was reworked after the team's design review, and the estimated cost fell from about $2,155 to about $1,390. Every page, the 3D model and the downloads now show version 7.

- The touchscreen and the phone are replaced by one iPad mini that drops into a printed slot on the front panel. The team's own app runs on it, the Butterfly probe plugs into it, and it talks to the Jetson over Wi-Fi.
- The two depth cameras are replaced by two webcams that track printed markers on the arm and on the probe head, plus four small distance sensors around the probe face.
- The $103 marker actuator is replaced by a pen lifted by a micro servo.
- The wrist band is dropped in favour of a hand grip, a forearm cradle and pressure pads laid out in two columns of three.
- Each tilt joint gets a spring to take up gear slack, and a small sensor board on the head gathers the head's sensors onto one cable.
- The emergency stop is now a normally-closed button that holds a relay in, so a press or a broken wire both cut motor power. The earlier button was the wrong type.

## 24 Nov 2026 · Project site goes up

This site now holds the hardware brief, the wiring and software plan, the parts list, the parts research brief, the vessel model page and a live 3D view of the CAD model.
