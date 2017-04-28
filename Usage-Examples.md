These examples are taken from various devices. In each case, the output is the result of bus captures taken during the first 30 seconds of the device boot process.

## Verbose
### SPI
#### -vv
[[/images/verbose1.png]]
[[/images/verbose2.png]]
#### -vvv
[[/images/verbose3.png]]
[[/images/verbose4.png]]

## Flash Layout Visualization (--graph)
* Blue regions represent data obtained from reads <br>
* Red regions represent data obtained from writes <br>
* Black regions represent empty areas or unknown data <br> <br>
[[images/binaryvis1.png]]
Zoomed in closer to write bytes:
[[images/binaryvis2.png]]


## Summary (--summary)
### SPI
#### Spansion S25FL116K
```
$ python sniffROM.py -o spiflash_out.bin --summary spansion_spiflash_onboot.csv
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 664784 bytes (saved to spiflash_out.bin)
Captured data: 228847 bytes (34.42%) (46 bytes from WRITE commands)

Summary:

+---------+-----------+-----------------------------------------------------------+
| Command | Instances | Description                                               |
+---------+-----------+-----------------------------------------------------------+
| 0x01    |         4 | Write Status Register 1                                   |
| 0x02    |        46 | Page Program                                              |
| 0x03    |     59216 | Read Data                                                 |
| 0x05    |        50 | Read Status Register 1                                    |
| 0x06    |        46 | Write Enable                                              |
| 0x50    |         4 | Write Enable for Volatile Status Register                 |
+---------+-----------+-----------------------------------------------------------+

$ wc -c spiflash_out.bin 
 664784 spiflash_out.bin
```

#### Winbond W25Q128FV
```
$ python sniffROM.py -o spiflash_out.bin --summary winbond_spiflash_onboot.csv 
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 16777216 bytes (saved to spiflash_out.bin)
Captured data: 6988082 bytes (41.65%) (214 bytes from WRITE commands)

Summary:

Manufacturer ID: 0xef
Device ID: 0x40 0x18

+---------+-----------+-----------------------------------------------------------+
| Command | Instances | Description                                               |
+---------+-----------+-----------------------------------------------------------+
| 0x02    |         3 | Page Program                                              |
| 0x03    |      4190 | Read Data                                                 |
| 0x04    |         3 | Write Disable                                             |
| 0x05    |      4232 | Read Status Register 1                                    |
| 0x06    |         6 | Write Enable                                              |
| 0x9f    |         2 | Read JEDEC ID                                             |
+---------+-----------+-----------------------------------------------------------+

$ wc -c spiflash_out.bin 
 16777216 spiflash_out.bin
```
#### Winbond W25Q64FW
```
$ python sniffROM.py -o spiflash_out.bin --summary winbond2_spiflash_onboot.csv
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 8323248 bytes (saved to spiflash_out.bin)
Captured data: 7164937 bytes (86.08%) (0 bytes from WRITE commands)

Summary:

Device ID: 0x16

+---------+-----------+-----------------------------------------------------------+
| Command | Instances | Description                                               |
+---------+-----------+-----------------------------------------------------------+
| 0x0b    |    233844 | Fast Read                                                 |
| 0xab    |         3 | Release Power-Down / Device ID                            |
| 0xb9    |         3 | Power Down                                                |
+---------+-----------+-----------------------------------------------------------+

$ wc -c spiflash_out.bin 
 8323248 spiflash_out.bin
```
#### Spansion S25FL064P
```
$ python sniffROM.py -o spiflash_out.bin spansion2_spiflash_onboot.csv --summary 
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 8388608 bytes (saved to spiflash_out.bin)
Captured data: 3697311 bytes (44.08%) (0 bytes from WRITE commands)

Summary:

Device ID: 0x16

+---------+-----------+-----------------------------------------------------------+
| Command | Instances | Description                                               |
+---------+-----------+-----------------------------------------------------------+
| 0x0b    |   1432193 | Fast Read                                                 |
| 0xab    |         5 | Release Power-Down / Device ID                            |
| 0xb9    |         5 | Power Down                                                |
+---------+-----------+-----------------------------------------------------------+

$ wc -c spiflash_out.bin
 8388608 spiflash_out.bin
```
### I²C
#### Fudan Microelectronics FM24C32A
```
$ python sniffROM.py -o i2cflash_out.bin --summary 3600hgv_i2c_onboot.csv 
Parsing I2C data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 2220 bytes (saved to i2cflash_out.bin)
Captured data: 2105 bytes (94.82%) (0 bytes from WRITE commands)

Summary:

I2C Read Address: 0xa1
I2C Write Address: 0xa0

$ wc -c i2cflash_out.bin 
 2220 i2cflash_out.bin
```