These examples are taken from various devices. In most cases, the output is the result of bus captures taken during the first 30 seconds of the device boot process.


# Summary (--summary)
### SPI
#### Spansion S25FL116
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
#### Winbond W25Q64
```
$  python sniffROM.py winbond.csv --summary 
Parsing SPI data...
Finished parsing input file
Trimming pad bytes...

Rebuilt image: 8324096 bytes (saved to output.bin)
Captured data: 4173191 bytes (50.13%) (17420 bytes from Write commands)

Summary:

Mfr. ID: 0xEF (Winbond)
Device ID: 0x4017

+------+-----------+-----------------------------------------------------------+
| Cmd  | Instances | Description                                               |
+------+-----------+-----------------------------------------------------------+
| 0x01 |        69 | Write Status Register 1                                   |
| 0x02 |        69 | Page Program                                              |
| 0x03 |     27322 | Read Data                                                 |
| 0x05 |     41641 | Read Status Register 1                                    |
| 0x06 |       140 | Write Enable                                              |
| 0x9F |         2 | Read JEDEC ID                                             |
| 0xD8 |         1 | Block Erase (64/256KB)                                    |
+------+-----------+-----------------------------------------------------------+
```

#### Winbond W25Q128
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


# Visual Data Map (--data-map)
* Blue areas: data reads <br>
* Red areas: data writes <br>
* Purple areas: data reads & data writes <br>

[[images/data_map.png]]


# Timing Analysis (--timing-plot)
* Blue dots: data reads <br>
* Red dots: data writes <br>

[[images/timing_plot.png]]


# Verbose (-vv)
### SPI
- Packet 8: Read 64 byte uImage header from flash @ 0x050000
- Packet 9: Read Status Register 1
- Packet 10: Read LZMA'd Linux kernel from flash @ 0x050040

[[/images/verbose1.png]]<br>
<br>

- Packet 222736: Read 16 bytes from flash @ 0x00000f30
- Packet 222737: Enter 4-byte address mode
- Packet 222738: Fast Read 512 bytes from flash @ 0x01ff0000

[[/images/4byteaddrmode.png]]<br>
<br>
- Packet 7706: Read Status Register 1
  - WEL bit is not asserted
- Packet 7707: Write Enable
- Packet 7708: Read Status Register 1
  - WEL bit is asserted
- Packet 7709: Write Enable
- Packet 7710: Read Status Register 1
  - WEL bit is (still) asserted
- Packet 7711: Write 78 bytes to flash @ 0xbda3a0

[[/images/verbose2.png]]
### I²C
- Packet 656: Read 32 bytes from flash @ 0x0200
- Packet 658: Write 32 bytes to flash @ 0x0200
  - Byte at 0x0208 is modified
- Packet 663: Read 32 bytes from flash @ 0x0200

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/i2c_verbose.png" width="640"><br>
<br>


Packet 0: Access data at 0x7a
- Read 11 bytes from flash @ 0x007a
- Read 36 bytes from flash @ 0x0085
- Read 14 bytes from flash @ 0x00a9
- Read 400 bytes from flash @ 0x00b7

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose_i2c.png" width="640"><br>
See a pattern/structure in memory from these reads?
# Verbose (-vvv)
### SPI
- Packet 2: Read Status Register 1
  - No write protection enabled
- Packet 3: Write Enable for Volatile Status Register
- Packet 4: Write 0x84 to Status Register 1
  - Enable hardware-controlled (WP pin) write protection for flash @  0x7E0000 - 0x7FFFFF)
- Packet 5: Read Status Register 1
- Packet 6: Read 12 bytes from flash @ 0x000000

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose3.png" width="800"><br>
<br>


- Packet 18: Read 4 bytes from flash @ 0x06b000
- Packet 19: Read 4 bytes from flash @ 0x06b000
  - Multiple reads to the same addresses are flagged (may expose TOCTOU bugs)

<img src="https://github.com/alainiamburg/sniffROM/wiki/images/verbose4.png" width="600"><br>