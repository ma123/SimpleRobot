# SimpleRobot

Arduino code for a simple robot that costs less than €10 to build: two continuous-rotation (360°) servos for wheels, plus either an ultrasonic sensor to avoid obstacles or an infrared sensor to follow a line.

Full build guide with photos: [Simple Arduino robot for less than $10 on Instructables](https://www.instructables.com/Simple-arduino-robot-for-less-than-10/)

## The three sketches

| Sketch | What the robot does | Extra hardware |
| --- | --- | --- |
| [`two_servo_360/`](two_servo_360/two_servo_360.ino) | Test: drives forward, turns right, turns left, in a loop, every 2 seconds | — |
| [`Ultrasonic_program/`](Ultrasonic_program/Ultrasonic_program.ino) | Obstacle avoidance: drives forward; when something is closer than 20 cm, turns right | HC-SR04 ultrasonic sensor |
| [`Line_follow_program/`](Line_follow_program/Line_follow_program.ino) | Line follower: drives forward while the sensor sees the line, otherwise searches right and then left | Analog IR reflectance sensor |

Start with `two_servo_360` to check that both wheels turn the right way, then load one of the other two.

## Parts

- Arduino Uno or Nano (any 5 V Arduino)
- 2× continuous-rotation servos (for example SM-S4303R, or SG90 servos modified for 360°)
- 2 wheels and a caster or skid
- HC-SR04 ultrasonic sensor *or* an analog IR line sensor (for example TCRT5000)
- Battery pack (4× AA works) and jumper wires
- A chassis: cardboard, plastic, or wood is fine

## Wiring

| Arduino pin | Connects to | Used by |
| --- | --- | --- |
| D9 | Left servo signal | all sketches |
| D10 | Right servo signal | all sketches |
| D7 | HC-SR04 TRIG | Ultrasonic_program |
| D8 | HC-SR04 ECHO | Ultrasonic_program |
| A0 | IR sensor analog output | Line_follow_program |
| 5 V / GND | Servo and sensor power | all |

Power the servos from the battery pack rather than the Arduino's 5 V pin if they stall or the board resets, and connect all grounds together.

## How the code works

The servos are driven directly with pulses instead of the `Servo` library. A continuous-rotation servo turns one way for a 1000 µs pulse and the other way for a 2000 µs pulse. Because the two servos are mounted facing each other, driving forward sends 1000 µs to one and 2000 µs to the other; turning sends the same pulse to both.

Tunable values at the top of each sketch:

| Constant | Sketch | Meaning |
| --- | --- | --- |
| `N` | all | Number of pulses per move, i.e. how far one step goes |
| `MIN_DISTANCE` | Ultrasonic | Distance in cm at which the robot turns away (default 20) |
| `MAX_DISTANCE` | Ultrasonic | Maximum range the sensor reports (default 200 cm) |
| `PIVOT` | Line follow | IR reading above which the sensor is over the line (default 200) |

Adjust `PIVOT` for your line and floor: open the Serial Monitor at 9600 baud, where the sketch prints the sensor value, and pick a number between the reading on the line and the reading off it.

## Uploading

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. For the ultrasonic sketch, install the **NewPing** library (Sketch → Include Library → Manage Libraries → search "NewPing").
3. Open the sketch folder, select your board and port, and press **Upload**.

If the robot drives backwards or turns the wrong way, swap the two servo signal wires (D9 and D10), or swap the 1000 and 2000 values in the sketch.
