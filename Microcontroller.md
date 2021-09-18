A microcontroller is needed to run the code.

# Requirements

The microcontroller needs to be fast enough to process the tachometer and speedometer signals.
It needs to have enough IO pins to support all the sensors and indicators.
It needs to have enough flash memory for the program.
And it should have some EEPROM to store the ODO and trip meter.

Here are all the required inputs and outputs:

| Function        | Type           | Number of pins             |
| --------------- | -------------- | -------------------------- |
| Tacho           | Digital input  | 1                          |
| Speedo          | Digital input  | 1                          |
| Oil pressure    | Digital input  | 1                          |
| Turn signals    | Digital input  | 2                          |
| Neutral         | Digital input  | 1                          |
| High beam       | Digital input  | 1                          |
| Mode button     | Digital input  | 1                          |
| Battery voltage | Analog input   | 1                          |
| Stepper motor   | Digital output | 4 (could be 3)             |
| RBG LEDs        | Digital output | 1                          |
| LCD Backlight   | Digital output | 1                          |
| LCD             | Digital output | 3                          |
| ISP             | Digital IO     | 3 (can be shared with LCD) |
| Real time clock | Digital IO     | 2                          |

For a total of 19 digital IOs and one analog input.

# Selected Components

The ATmega328P-PU will be used, it's used in the Arduino Uno.

Here are the interesting ATmega328P-PU specs:

* 32 kilobytes programmable memory
* 2048 bytes of RAM
* 1024 bytes of EEPROM
- 23 programmable lines
- 2.7 to 5.5 operating voltage
- TQFP package

# Clock

An external 16MHz crystal and two 22pF capacitors are required to get the fastest clock speed on the ATmega328P-PU.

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

(this seems wrong!) should be 0b11111111 to use the external crystal oscillator.

## High Byte Fuses

| Bit | Name     | Description                               | Value |
| --- | -------- | ----------------------------------------- | ----- |
| 7   | RSTDISBL | External reset disable                    | 1     |
| 6   | DWEN     | Debug wire enable                         | 1     |
| 5   | SPIEN    | Enable serial programming                 | 0     |
| 4   | WDTON    | Watchdog timer always on                  | 1     |
| 3   | EESAVE   | Preserve EEPROM memory through chip erase | 0     |
| 2   | EBOOTSZ1 | Sets the bootloder size memory            | 1     |
| 1   | EBOOTSZ0 |                                           | 1     |
| 0   | BOOTRST  | Select the reset vector                   | 0     |

0b11010110

## Extended Fuse Bits

| Bit | Name      | Description                       | Value |
| --- | --------- | --------------------------------- | ----- |
| 7   |           | Not used                          | 1     |
| 6   |           |                                   | 1     |
| 5   |           |                                   | 1     |
| 4   |           |                                   | 1     |
| 3   |           |                                   | 1     |
| 2   | BODLEVEL2 | Sets the brown-out detector level | 1     |
| 1   | BODLEVEL1 |                                   | 0     |
| 0   | BODLEVEL0 |                                   | 1     |

0b11111101

This sets the brown out voltage to 2.7V.

# Spike

A [spike](https://github.com/bensmith87/motorcycle-tacho/tree/main/spikes/mcu) has executed to investigate using the ATMega328P barebones.
The spike is using the DIP version of the ATMega328P on a solderless breadboard to run the blink sketch.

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
- [More fuses](https://www.allaboutcircuits.com/projects/atmega328p-fuse-bits-and-an-external-crystal-oscillator/)
