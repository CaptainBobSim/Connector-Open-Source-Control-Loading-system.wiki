**Minimum Viable Product (on release):**
_Simple spring effect - The farther you de-center, the more torque is produced..._
* Pot Calibration
* Null Zone
* Gain

Things to replicate later:
* Linear vs log. vs parabolic
* Centring forces based on surface deflection and airspeed (7) [(A:AILERON AVERAGE DEFLECTION,Radians)], [(A:ELEVATOR DEFLECTION,Radians)], [(A:RUDDER DEFLECTION,Radians)], [(A:AIRSPEED SELECT INDICATED OR TRUE,Knots)]
* Angle of attack stability (10)
* Engine RPM (vibrations) (
* Prop wash effect (elevator weight)
* Runway vibrations and touchdown effect
* Stall Rumble
* Stick Shaker?
* Independent trim system
* Dumping/Friction
* Wind Direction and velocity

Sim Data Needed:
* Airspeed (To determine elevator weight)
* Angle of Attack
* Wheel speed while taxiing
* Trim position
* Flaps position (and when they change)
* Ground Surface Type (for taxiing)
* Engine RPM (for vibrations)
* Touchdown Bumps
* Control positioning


Advanced (Not part of MVP)
* Landing Gear Position (Small Yoke vibrations to simulate turbulence off of wheels)


Things you adjust:
* Friction
* Motor Specs
* Master Amount Motor (how much of this do you want it to be force effected?)
* Yoke Rotation Degrees
* Yoke Pitch Amount
* Calibration


Constant Force: Single Direction, constant

Ramp Force: Increasing/Decreasing in magnitude

Periodic Effect: Wave Pattern

Conditional Force: Pushes joystick back to center




Features:
E-Stop
Low/High Torque Mode (safe mode)
Enable/Disable mode
Position readout with UI
Set the Center
Profiles export/import for different aircraft
Bump Stops
Soft Stops
Overall strength shown in newton meters
Spring force
Motor Specs: RPM, Torque
Damper
Spring
Friction
Gain
Inertia (Make it want to keep spinning)
Jerk limit (make sure it doesn't make any sudden moves)
Undo :)
Duplicate Profiles.


Eventually-
Compatible with: X-Plane, FS2020, DCS, Prepar3d