The analogue needle is controlled by a stepper motor.

# Selected Components

The X27.168 stepper motor will be used, it is designed for gauges and can be directly driven from a microcontroller.

- [Datasheet](https://au.mouser.com/datasheet/2/737/2424-1915437.pdf)
- [Datasheet for X25](https://guy.carpenter.id.au/gaugette/resources/switec/X25_xxx_01_SP_E-1.pdf)

![X27.168](./x27-168.jpg)

# Clamping

People on the internet say that clamping diodes are required, so they will be added.

# Step Pattern

The X25 datasheet shows the required pattern to step the motor.

![Step Pattern](./stepper-pattern.png)

# Spike

A [spike](https://github.com/bensmith87/motorcycle-tacho/tree/main/spikes/stepper) has been done to test direct drive of the stepper motor with the clamping diode circuit.

![Stepper motor spike](./stepper-spike.jpg)

# References

- [Direct drive stepper with arduino](https://arduining.com/2012/04/22/arduino-driving-a-micro-stepper-motor/)
- [Stepper breakout with direct drive](https://www.tindie.com/products/TheRengineer/analog-gauge-stepper-breakout-board/)
