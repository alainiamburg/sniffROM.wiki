These examples are taken from various devices. In most cases, the output is the result of bus captures taken during the first 30 seconds of the device boot process.

# Verbose (-vv)
### SPI
[[/images/verbose1.png]]
[[/images/verbose2.png]]
### I²C
<img src="https://github.com/alainiamburg/sniffROM/wiki/images/i2c_verbose.png" width="640"><br>
# Verbose (-vvv)
### SPI
<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose3.png" width="800"><br>
<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose4.png" width="600"><br>

# Flash Layout Visualization (--graph)
* Blue regions represent data obtained from reads <br>
* Red regions represent data obtained from writes <br>
* Black regions represent empty areas or unknown data <br> <br>
[[images/binaryvis1.png]]
Zoomed in closer to write bytes:
[[images/binaryvis2.png]]


# Summary (--summary)
### SPI
#### Spansion S25FL116K
```
$ python sniffROM.py spansion_spiflash_onboot.csv -o spiflash_out.bin --summary
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 794624 bytes (saved to spiflash_out.bin)
Captured data: 228580 bytes (28.77%) (46 bytes from Write commands)

Summary:

+------+-----------+-----------------------------------------------------------+
| Cmd  | Instances | Description                                               |
+------+-----------+-----------------------------------------------------------+
| 0x01 |         4 | Write Status Register 1                                   |
| 0x02 |        46 | Page Program                                              |
| 0x03 |     59216 | Read Data                                                 |
| 0x05 |        50 | Read Status Register 1                                    |
| 0x06 |        46 | Write Enable                                              |
| 0x50 |         4 | Write Enable for Volatile Status Register                 |
+------+-----------+-----------------------------------------------------------+
```

#### Winbond W25Q128FV
```
$ python sniffROM.py winbond_spiflash_onboot.csv -o spiflash_out.bin --summary
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 16777216 bytes (saved to spiflash_out.bin)
Captured data: 6988082 bytes (41.65%) (214 bytes from Write commands)

Summary:

Mfr. ID: 0xEF
Device ID: 0x4018

+------+-----------+-----------------------------------------------------------+
| Cmd  | Instances | Description                                               |
+------+-----------+-----------------------------------------------------------+
| 0x02 |         3 | Page Program                                              |
| 0x03 |      4190 | Read Data                                                 |
| 0x04 |         3 | Write Disable                                             |
| 0x05 |      4232 | Read Status Register 1                                    |
| 0x06 |         6 | Write Enable                                              |
| 0x9F |         2 | Read JEDEC ID                                             |
+------+-----------+-----------------------------------------------------------+
```
#### Winbond W25Q64FW
```
$ python sniffROM.py winbond2_spiflash_onboot.csv -o spiflash_out.bin --summary
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 8323248 bytes (saved to spiflash_out.bin)
Captured data: 7164937 bytes (86.08%) (0 bytes from Write commands)

Summary:

Device ID: 0x16

+------+-----------+-----------------------------------------------------------+
| Cmd  | Instances | Description                                               |
+------+-----------+-----------------------------------------------------------+
| 0x0B |    233844 | Fast Read                                                 |
| 0xAB |         3 | Release Power-Down / Device ID                            |
| 0xB9 |         3 | Power Down                                                |
+------+-----------+-----------------------------------------------------------+
```
#### Spansion S25FL064P
```
$ python sniffROM.py spansion2_spiflash_onboot.csv -o spiflash_out.bin --summary 
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 8388608 bytes (saved to spiflash_out.bin)
Captured data: 3697311 bytes (44.08%) (0 bytes from Write commands)

Summary:

Device ID: 0x16

+------+-----------+-----------------------------------------------------------+
| Cmd  | Instances | Description                                               |
+------+-----------+-----------------------------------------------------------+
| 0x0B |   1432193 | Fast Read                                                 |
| 0xAB |         5 | Release Power-Down / Device ID                            |
| 0xB9 |         5 | Power Down                                                |
+------+-----------+-----------------------------------------------------------+
```
### I²C
#### Fudan Microelectronics FM24C32A
```
$ python sniffROM.py i2cflash_onboot.csv -o i2cflash_out.bin --summary
Parsing I2C data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 2220 bytes (saved to i2cflash_out.bin)
Captured data: 2105 bytes (94.82%) (0 bytes from Write commands)

Summary:

+------+-----------+-----------+
| Addr | Instances | Operation |
+------+-----------+-----------+
| 0xA1 |      1023 | Read      |
| 0xA0 |         0 | Write     |
+------+-----------+-----------+
```