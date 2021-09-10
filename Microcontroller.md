A microcontroller is needed to run the code.

# Requirements

The microcontroller needs to be fast enough to process the tachometer and speedometer signals and it needs to have enough IO pins to support all the sensors and indicators.

## Inputs

- Tacho
- Speedo
- Oil pressure
- Left turn signal
- Right turn signal
- Neutral
- High beam
- Button
- Battery voltage

Total of 9 input lines

## Outputs

- Stepper - 4 lines
- LCD - 3 lines
- Oil pressure - 1 line
- Turn signal - 1 line
- Neutral - 1 line
- High beam - 1 line
- LCD backlight - 1 line
- ISP - 3 lines (can be shared with other outputs)

Total of 12 output lines

# Selected Components

## Microcontroller

- **ATmega328P**
- 23 programmable lines
- 2.7 - 5.5V
- TQFP package
- [Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)

## Programmer

The Arduino Uno can program it by ISP.

# Clock

An external 16MHz crystal for the clock with two 22pF caps.

# Fuses

## Low Byte Fuses

| Bit | Name   | Description                                | Value |
| --- | ------ | ------------------------------------------ | ----- |
| 7   | CKDIV8 | When set, divides the clock speed by 8     | 1     |
| 6   | CKOUT  | When set, the clock pulse is output on PB0 | 1     |
| 5   | SUT1   | Sets start up delay time                   | 1     |
| 4   | SUT0   |                                            | 1     |
| 3   | CKSEL3 | Sets the clock source                      | 0     |
| 2   | CKSEL2 |                                            | 1     |
| 1   | CKSEL1 |                                            | 1     |
| 0   | CKSEL0 |                                            | 1     |

0b11110111

## High Byte Fuses

0b11010110

## Extended Fuse Bits

0b11111101

# Prototype

The prototype is using the DIP version of the ATMega328P on a solderless breadboard to run the blink sketch.

TODO: link to code

1. Install AVR dude

```
sudo pacman -S avrdude avr-libc
```

2. Wire up according to [How to burn the bootloader](https://www.circuito.io/blog/atmega328p-bootloader/) but include a LED off pin 4 (D2).

3. Flash programmer onto the UNO (just use the Arduino IDE)

4. Set fuses

```
avrdude -v -patmega328p -cstk500v1 -P/dev/ttyACM0 -b19200 -e -Ulock:w:0x3f:m -Uefuse:w:0b11111101:m -Uhfuse:w:0b11010110:m -Ulfuse:w:0b11110111:m
```

5. Compile code and link code (this produces blink.o)

```
avr-gcc -mmcu=atmega328p -DF_CPU=16000000 -oblink.o blink.c
```

6. Convert to hex

```
avr-objcopy -Oihex -j.text -j.data blink.o blink.hex
```

7. Burn it to the ATMega328

```
avrdude -v -patmega328p -cstk500v1 -P/dev/ttyACM0 -b19200 -Uflash:w:blink.hex
```

![MCU prototype](mcu-prototype.jpg)

# References

- [How to burn the bootloader](https://www.circuito.io/blog/atmega328p-bootloader/)
- [Program without Arduino IDE](https://daniellethurow.com/blog/2021/6/8/programming-an-atmega328p-without-the-arduino-ide)
- [Getting started with the ATMega328P](https://www.instructables.com/Getting-Started-With-the-ATMega328P/)
- [Programming ATMega328P Barebone](https://ezcontents.org/programming-atmega328p-barebone)
- [Fuses](http://www.martyncurrey.com/arduino-atmega-328p-fuse-settings/)
