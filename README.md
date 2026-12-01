# DIY Bluetooth RC Car

A two-wheel-drive RC car I designed and built from scratch in July 2025. It is driven from a phone over Bluetooth, using an Arduino Uno and an L298N motor driver on a birch-plywood chassis.

![DC motors connected](images/DC%20Motors%20Connected.jpeg)

## Goals

- Build a remote-controlled car from scratch, sizing the chassis around the motors, battery and electronics
- Learn how to control DC motors from a microcontroller through a motor driver
- Send commands wirelessly from a phone to the Arduino over Bluetooth

## Components

| Part | Purpose |
| --- | --- |
| Arduino Uno R3 | Reads Bluetooth commands and controls the motor driver |
| L298N dual H-bridge motor driver | Drives the two DC motors forward and backward |
| HC-05 Bluetooth module | Receives commands from a phone app over serial |
| 2 x DC motors with wheels | Drive the car |
| LiPo battery (5200 mAh) with XT60-to-Deans adapter | Powers the Arduino and the motor driver |
| Birch plywood | Chassis |

The full parts list with links is in [Items For Purchase](Items%20For%20Purchase).

## How it works

A Bluetooth terminal app on the phone sends single-character commands to the HC-05 module, which passes them to the Arduino over serial (9600 baud). The Arduino sets the L298N inputs to drive each motor:

| Command | Action |
| --- | --- |
| `F` | Both motors forward |
| `B` | Both motors backward |
| `L` | Left motor backward, right motor forward (turn left) |
| `R` | Left motor forward, right motor backward (turn right) |
| `S` | Stop |

### Steering

The car has no steering axle. It turns with **differential steering**: spinning the two wheels in opposite directions makes the car rotate in place.

## Wiring

![L298N and Arduino powered by the LiPo battery](images/Powering%20l298n%20and%20Arduino%20Uno%20R3%20Using%20LiPo%20Battery.jpeg)

| From | To |
| --- | --- |
| LiPo battery (through adapter) | L298N 12V input and Arduino barrel jack |
| Arduino VIN | L298N 12V |
| Arduino GND | L298N GND (shared ground) |
| Arduino pins 4, 5 | L298N IN1, IN2 (left motor) |
| Arduino pins 6, 7 | L298N IN3, IN4 (right motor) |
| L298N OUT1 to OUT4 | Left and right DC motors |

Step-by-step build notes are in the [procedure](procedure) folder:

1. [Step 1](procedure/step1.md): powering the Arduino and L298N from the LiPo battery
2. [Step 2](procedure/step2.md): connecting the DC motors and the L298N control pins

## Code

- [`logicforbluetoothmodule`](logicforbluetoothmodule): main program. Reads Bluetooth commands and drives the motors.
- [`codeforcircuit`](codeforcircuit): wiring test that spins both motors forward.

## What I learned

- Planning dimensions before ordering parts so everything fits on the chassis
- Wiring a motor driver with a shared ground between the battery, Arduino and driver
- Using differential steering to turn a car that has no steering axle

## Next steps

- Add speed control with PWM on the L298N enable pins (ENA and ENB)
- Add a wiring diagram
