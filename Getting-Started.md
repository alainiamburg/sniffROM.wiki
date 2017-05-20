# Capture SPI or I²C bus traffic w/ Saleae Logic Analyzer
See here: https://www.optiv.com/blog/demystifying-hardware-security-part-ii <br>

### SPI
<img src="https://github.com/alainiamburg/sniffROM/wiki/images/spi1.jpeg" width="600">
<img src="https://github.com/alainiamburg/sniffROM/wiki/images/spi3.png" width="300">

# Export SPI or I²C data file in .csv format
### SPI
[[images/saleae1.png]]
```
Time [s],Packet ID,MOSI,MISO
0.21347662,0,0x05,0xFF
```
### I²C
[[images/saleae2.png]]
```
Time [s],Packet ID,Address,Data,Read/Write,ACK/NAK
46.089097500000001,0,0xA0,0x00,Write,ACK
```

# Process data with sniffROM
Go to [Usage Examples](https://github.com/alainiamburg/sniffROM/wiki/Usage-Examples)