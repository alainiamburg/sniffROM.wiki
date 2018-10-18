These examples are taken from various devices. In most cases, the output is the result of bus captures taken during the first 30 seconds of the device boot process.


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

Mfr. ID: 0xEF (Winbond)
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


# Flash Layout Visualization (--graph)
* Blue regions represent data obtained from reads <br>
* Red regions represent data obtained from writes <br>
* Black regions represent empty areas or unknown data <br> <br>
[[images/binaryvis1.png]]
Zoomed in closer to write bytes:
[[images/binaryvis2.png]]


# Verbose (-vv)
### SPI
- Packet 8: Read 64 byte uImage header from flash @ 0x050000
- Packet 9: Read Status Register 1 (device not busy)
- Packet 10: Read LZMA'd Linux kernel from flash @ 0x050040

[[/images/verbose1.png]]<br>
<br>

- Packet 222736: Read 16 bytes from flash @ 0x00000f30
- Packet 222737: Enter 4-byte address mode
- Packet 222738: Fast Read 512 bytes from flash @ 0x01ff0000

[[/images/4byteaddrmode.png]]<br>
<br>
- Packet 7706: Check Status Register (WEL bit is not asserted)
- Packet 7707: Send Write Enable command for flash memory
- Packet 7708: Check Status Register (WEL bit is asserted)
- Packet 7709: Send Write Enable command for flash memory
- Packet 7710: Check Status Register (WEL bit is asserted)
- Packet 7711: Write 78 bytes to flash @ 0xbda3a0

[[/images/verbose2.png]]
### I²C
- Packet 656: Read 32 bytes from flash @ 0x0200
- Packet 658: Write 32 bytes to flash @ 0x0200 (byte at 0x0208 is changed)
- Packet 663: Read 32 bytes from flash @ 0x0200

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/i2c_verbose.png" width="640"><br>
<br>


Packet 0: Access data at 0x7a
- Read 11 bytes from flash @ 0x007a
- Read 36 bytes from flash @ 0x0085
- Read 14 bytes from flash @ 0x00a9
- Read 400 bytes from flash @ 0x00b7

Can you identify a binary pattern/structure in the memory from these reads?

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose_i2c.png" width="640"><br>
# Verbose (-vvv)
### SPI
- Packet 2: Read Status Register 1 (no write protection enabled)
- Packet 3: Send Write Enable command for volatile status register
- Packet 4: Write 0x84 to Status Register 1 (enable hardware-controlled write protection for flash @  0x7E0000 - 0x7FFFFF)
- Packet 5: Read Status Register 1 (prior write of 0x84 is verified)
- Packet 6: Read 12 bytes from flash @ 0x000000

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose3.png" width="800"><br>
<br>


- Packet 18: Read 4 bytes from flash @ 0x06b000
- Packet 19: Read 4 bytes from flash @ 0x06b000 (multiple reads to same address is flagged)

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose4.png" width="600"><br>
