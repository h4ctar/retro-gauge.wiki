# Requirements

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
- **Clock**

Total of 9 input lines

## Outputs

- Stepper - 4 lines
- LCD - 2 lines
- Oil pressure - 1 line
- Turn signal - 1 line
- Neutral - 1 line
- High beam - 1 line
- LCD backlight - 1 line

Total of 11 output lines

# Selected Components

## Microcontroller

- **ATmega328P**
- 23 programmable lines
- 2.7 - 5.5V
- TQFP package
- [Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)

## Programmer

I'll just use an Arduino Uno to program it.

# Clock

An external 16MHz crystal for the clock with two 22pF caps.

# Fuses

# Prototype

The prototype is using the DIP version of the ATMega328P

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

# References

- [How to burn the bootloader](https://www.circuito.io/blog/atmega328p-bootloader/)
- [Program without Arduino IDE](https://daniellethurow.com/blog/2021/6/8/programming-an-atmega328p-without-the-arduino-ide)
- [Getting started with the ATMega328P](https://www.instructables.com/Getting-Started-With-the-ATMega328P/)
- [Programming ATMega328P Barebone](https://ezcontents.org/programming-atmega328p-barebone)
