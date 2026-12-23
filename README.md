# Servo Pneumatic Position Control (PI, Simulink)

**[Interactive simulation](https://uchiha05134.github.io/Uchiha05134/projects/pneumatic.html)**

Coursework project for **Design & Control of Mechatronic Systems (ME-446)**, GIK Institute of
Engineering Sciences & Technology — PBL-12, Lab Instructor: Engr. Shahab-Uddin.
Group A6: Muhammad Ahmad Adil Khan, Muhammad Ahmed Shakeel, Muhammad Arsalan Khan,
Muhammad Asad Mazhar.

## What this project is for

A physical servo-pneumatic test rig — a piston in a cylinder actuated by compressed air on
either side, with its position moveable between ~110 mm and 230 mm — needed closed-loop control
so it would reliably move to and hold a commanded piston position (in mm) despite the nonlinear,
compressible-flow dynamics of the two air chambers.

The goal was to:

1. Derive a mathematical model of the pneumatic actuator from first principles (mass/pressure
   dynamics of each chamber, under both **choked** and **unchoked** orifice flow regimes).
2. Build that model in **Simulink**, together with a closed-loop **PI controller**.
3. Tune and validate the controller against step commands to three piston positions (140 mm,
   160 mm, 180 mm) on the physical rig.

Full derivation, the Simulink model diagrams, and all step-response results are in
[`docs/ME446_Servo_Pneumatic_PI_Control_Report.docx`](docs/ME446_Servo_Pneumatic_PI_Control_Report.docx)
(no separate model/code files survived outside the report — the Simulink diagrams and result
plots exist only as figures embedded in it).

![Servo pneumatic test rig](images/test_rig.jpg)

## Method

- **Modelling** — each chamber's pressure dynamics are governed by a first-order nonlinear ODE
  (chamber pressure as the dynamic variable, supply pressure as the input), switching between
  choked and unchoked mass-flow equations depending on the pressure ratio across the orifice
  relative to the critical pressure ratio for air (C_r = 0.528). System parameters include
  chamber volume, polytropic exponent, orifice area, upstream gas temperature, and discharge
  coefficient.
- **Control logic** — the PI controller's output represents a *pressure difference* target. A
  MATLAB Function block checks the sign of that value: if negative, chamber 1's pressure is
  increased (and vice versa for chamber 2), actuating only one valve at a time so the piston
  moves toward the commanded position. This error signal feeds back into the PI controller
  (Kp = 0.1932, Ki = 0.01) each sampling cycle.
- **Why no derivative term** — a D term was tried but caused sudden pressure spikes/drops that
  risked damaging the physical rig; since PI alone already met the response requirements, D was
  dropped for safety.

## Results

- The tuned PI controller successfully tracked step commands to all three tested positions
  (140 mm, 160 mm, 180 mm — chosen within the rig's ~110-230 mm travel limit), with the piston
  position converging to and holding each commanded value.
- Iterative tuning improved rise time, settling time, overshoot, and steady-state error
  compared to earlier (untuned) attempts, with the system also showing robustness to external
  disturbances during testing.

## Repository contents

```
docs/     Full project report (.docx) — mathematical derivation, Simulink model figures, results
images/   A photo of the physical test rig and the recorded experimental conditions
```
