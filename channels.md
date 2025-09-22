# ZX Interface 1 channel data

## Microdrive channel

When a microdrive file is opened, an area of length 595 bytes called a "channel" is created. It is inserted into the space between the address indicated by the system variable CHANS and the address indicated by the system variable PROG. Thus the program is moved up in memory towards the address held in the system variable STKEND.

The IX register is generally used in machine code to address a channel,

IX|Name|Length|Value|Description
-|-|-|-|-
+00||DEFW|0x08|RST 08 intercept address output
+02||DEFW|0x08|RST 08 intercept address input
+04||DEFB|0x4D|'M' for microdrive
+05||DEFW|0x11D8|output routine in IF1 ROM
+07||DEFW|0x1122|input routine in IF1 ROM
+09||DEFW|595|length of buffer
+11|CHBYTE|DEFW|0|next data byte to be accessed, range 0-512
+13|CHREC|DEFB|0|current channel record number in file; range 0-255
+14|CHNAME|DEFB||ten character filename, trailing spaces
+24|CHFLAG|DEFB|0|bit 0 set if writing, else reading; other bits unused
+25|CHDRIV|DEFB|0| drive number 0-7
+26|CHMAP|DEFW||address of the map for this drive
+28||DEFB||12 bytes of 'preamble' for header workspace
+40|HDFLAG|DEFB||flag byte bit 0 set (in use), 1-7 unused
+41|HDNUMB|DEFB||sector numder range 0-255
+42||DEFW||unused
+44|HDNAME|DEFB||ten character cartridge name, trailing spaces
+54|HDCHK|DEFB||header checksum
+55||DEFB||12 bytes of 'preamble' for data workspace
+67|RECFLG|DEFB|0|record flag byte bit 0=0,1=last rec in file; bit 2=not a PRINT file (ie secure, not readable); bits 3-7 unused
+68|RECNUM|DEFB||record number range 0-255
+69|RECLEN|DEFW||record length in bytes 0-512
+71|RECNAM|DEFB||10 byte filename, trailing spaces
+81|DESCHK|DEFB||checksum of preceding 14 bytes since RECNUM
+82|CHDATA|DEFB||512 bytes of channel data
+594|DCHKE|DEFB||checksum of preceding 512 bytes

## Network channel

When a stream is opened to the net, a channel is created in the CHANS area, as described previously for a Microdrive channel A network channel is 276 bytes long and contains a 255 byte buffer. The IX register is generally used to address the channel in machine code.

Temporary net channels are also created for the duration of a SAVE, LOAD, VERIFY or MERGE command.

IX|Name|Length|Value|Description
-|-|-|-|-
+00||DEFW|0x08|RST 08 intercept address output
+02||DEFW|0x08|RST 08 intercept address input
+04||DEFB|0x4E|'N' for network
+05||DEFW||output routine in IF1 ROM
+07||DEFW||input routine in IF1 ROM
+09||DEFW|276|length of buffer
+11|NCIRIS|DEFB||destination station number
+12|NCSELF|DEFB||station number of this Spectrum (source)
+13|NCNUMB|DEFW||block number
+15|NCTYPE|DEFB||type of packet O=data, 1=EOF
+16|NCOBL|DEFB||number of bytes in data block 0-255
+17|NCDCS|DEFB||data checksum
†18|NCHCS|DEFB||header checksum
†19|NCCUR|DEFB||position of the last data byte taken
+20|NCIBL|DEFB||number of valid data bytes
+21|NCB  |DEFB||255 byte data buffer
+275||||last data byte