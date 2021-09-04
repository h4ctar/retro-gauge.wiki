# Selected Components

## LCD display

- **VIM-878-DP-FC-S-LV**
- 8 digit 14 segment
- transflective LCD (this is a good balance between daytime and nightime with backlight)
- 52mm \_ 22mm
- 4 backplanes
- total of 8 \_ 16 = 128 segments
- 3 to 4.6V
- $2.05
- [Datasheet](https://media.digikey.com/pdf/Data%20Sheets/Varitronix%20PDFs/VIM-878.pdf)

![LCD display](VIM-878-DP-FC-S-LV.webp)

## LCD driver

<!-- - **PCF8562**
- up to 4 backplanes
- 32 segments per backplane
- total of 4 \* 32 = 128 segments
- I<sup>2</sup>C communication
- 1.8 to 5.5V
- $6.50
- [Datasheet](https://www.nxp.com/docs/en/data-sheet/PCF8562.pdf)

![LCD driver](48-TSSOP.webp) -->

- **HT1621**
- [Datasheet](https://www.holtek.com/documents/10179/116711/HT1621v321.pdf)
- 2.4 - 5.2V

# Circuit

<!-- The circuit will be identical to the one in the datasheet notes of the PCF8562. -->

# Code

# Segment mapping

The wiring of the driver to the display is optimised for the PCB layout.

Here we'll figure out the mapping between characters and the memory of the driver.

# Prototype

# References

- https://stepp-ke.de/wp-content/uploads/2016/08/oshpark_elecrow.jpg
