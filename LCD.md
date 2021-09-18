An LCD will be used to display the speed, ODO, trip, battery voltage and time.

# Requirements

It needs to support alpha numeric characters and have enough characters to display text without too much scrolling.
It needs to be readable during the day and night.

# Selected Components

## LCD display

The VIM-878-DP-FC-S-LV transflective LCD display will be used.
It can be bought from Digi-Key.
A transflective LCD is best as it works well in both bright sunlight and at night with a backlight.

Some specs:
- 8 digit 14 segment
- Transflective
- 52mm * 22mm big
- 4 backplanes
- Total of 8 * 16 = 128 segments
- 3 to 4.6V
- [Datasheet](https://media.digikey.com/pdf/Data%20Sheets/Varitronix%20PDFs/VIM-878.pdf)

![LCD display](vim878.png)

## LCD driver

The HT1621B will be used to drive the LCD.
There are some Arduino libraries to interface with it.

- 2.4 to 5.2V
- SSOP package
- 32 segments by 4 commons = 128 segments (exactly what is needed)
- [Datasheet](https://www.holtek.com/documents/10179/116711/HT1621v321.pdf)

# Segment mapping

The wiring of the driver to the display is optimised for the PCB layout.

Here we'll figure out the mapping between characters and the memory of the driver.

This table has the LCD segments from the datasheet and what memory address they are according to the PCB layout.

| LCD Pin | COM0 | COM1 | COM2 | COM3 | Memory address |
| ------- | ---- | ---- | ---- | ---- | -------------- |
| 1       | 1D   | 1E   | 1F   | CA1  | 4              |
| 2       | 1L   | 1K   | 1J   | 1I   | 2              |
| 3       | 2D   | 2E   | 2F   | CA2  | 0              |
| 4       | 2L   | 2K   | 2J   | 2I   |                |
| 5       | 3D   | 3E   | 3F   | CA3  |                |
| 6       | 3L   | 3K   | 3J   | 3I   |                |
| 7       | 4D   | 4E   | 4F   | CA4  |                |
| 8       | 4L   | 4K   | 4J   | 4I   |                |
| 9       | 5D   | 5E   | 5F   | CA5  |                |
| 10      | 5L   | 5K   | 5J   | 5I   |                |
| 11      | 6D   | 6E   | 6F   | CA6  |                |
| 12      | 6L   | 6K   | 6J   | 6I   |                |
| 13      | 7D   | 7E   | 7F   | CA7  |                |
| 14      | 7L   | 7K   | 7J   | 7I   |                |
| 15      | 8D   | 8E   | 8F   | CA8  |                |
| 16      | 8L   | 8K   | 8J   | 8I   |                |
| 17      | COM0 |      |      |      |                |
| 18      |      | COM1 |      |      |                |
| 19      |      |      | COM2 |      |                |
| 20      |      |      |      | COM3 |                |
| 21      | DP8  | 8C   | 8B   | 8A   |                |
| 22      | 8M   | 8N   | 8G   | 8H   |                |
| 23      | DP7  | 7C   | 7B   | 7A   |                |
| 24      | 7M   | 7N   | 7G   | 7H   | 30             |
| 25      | DP6  | 6C   | 6B   | 6A   | 28             |
| 26      | 6M   | 6N   | 6G   | 6H   | 26             |
| 27      | DP5  | 5C   | 5B   | 5A   | 24             |
| 28      | 5M   | 5N   | 5G   | 5H   | 22             |
| 29      | DP4  | 4C   | 4B   | 4A   | 20             |
| 30      | 4M   | 4N   | 4G   | 4H   | 18             |
| 31      | DP3  | 3C   | 3B   | 3A   | 16             |
| 32      | 3M   | 3N   | 3G   | 3H   | 14             |
| 33      | DP2  | 2C   | 2B   | 2A   | 12             |
| 34      | 2M   | 2N   | 2G   | 2H   | 10             |
| 35      | DP1  | 1C   | 1B   | 1A   | 8              |
| 36      | 1M   | 1N   | 1G   | 1H   | 6              |

From this table we can see that each digit is powered by 4 LCD pins that map to 4 memory addresses.

The font maps ASCII characters to the segments in order CA,F,E,D,I,J,K,L,A,B,C,DP,H,G,N,M.
The segments are in this order so the nibbles match the memory layout of the driver.
This gives us one unsigned short for each character so the entire font takes up 512 bytes.

| Character | Segments    | Segments           |
| --------- | ----------- | ------------------ |
| 0         | A,B,C,D,E,F | 0b0111000011100000 |

The address mapping maps digits to the 4 memory addresses that the font nibbles should be written to.

| Digit | Address'   |
| ----- | ---------- |
| 1     | 4, 2, 8, 6 |
| 2     | 0, 1,12,10 |
| 3     | 1, 1,16,14 |
| 4     | 1, 1,20,18 |
| 5     | 1, 1,24,22 |
| 6     | 1, 1,28,26 |
| 7     | 1, 1,30,28 |
| 8     | 1, 1, 1, 1 |

This font table and address mapping should be enough to display text on the LCD.

# Spike

The [spike](https://github.com/bensmith87/motorcycle-tacho/tree/main/spikes/lcd) will use the HT1621D chip witch has less segments and only 3 commons but is a DIP package so a solderless breadboard can be used.

It'll also test that the ISP pins can also be used for LCD control.

![LCD prototype](lcd-prototype.jpg)

# References

- [PCB Design](https://stepp-ke.de/2016/08/02/vim878-ht1621b-display-teil-1/)
- [Arduino Library](https://github.com/valerionew/ht1621-7-seg)
