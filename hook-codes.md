# ZX Interface 1 Hook Codes

Dec|Hex|Name|Description
-|-|-|-
27|1B|PAUSE|Console input
28|1C|PRINT|Console output
29|1D|232IN|RS232 input
30|1E|232OUT|RS232 output
31|1F|LPRINT|ZX Printer output
32|20|SCAN_K|Keyboard test
33|21|MOTOR|Select drive
34|22|OPEN_M|Open temporary Microdrive channel
35|23|CLOSE_M|Close Microdrive channel
36|24|ERASE|Delete file
37|25|READ_NP|Read data record (sequential)
38|26|WRITE_S|Write data record
39|27|READ_P|Read data record (random)
40|28|READ_R|Read sector
41|29|READ_S|Read next sector
42|2A|WRITE_R|Write sector
43|2B|OPEN_M|Create Microdrive channel <sup>*</sup>
44|2C|RECLAIM|Delete Microdrive channel
45|2D|OPEN_N|Open network channel
46|2E|CLOSE_N|Close network channel
47|2F|READ_N|Get packet <sup>*</sup>
48|30|WRITE_N|Send packet
49|31|NEWVARS|Create system variables
50|32|SHADOW|Call Shadow ROM routine HD_11
\* faulty 

### Get packet 0x2F
Operation: This hook code was supposed to read a packet of bytes from the Network, but is unusable due to an error at the end of it. The carry flag was intended to indicate whether a packet was read or not, but it gets corrupted as the exit is via the border restore routine, which destroys its previous value.

The best way to read characters from the Network is via the 16K ROM routine INPUT, at 0x15E6, as mentioned previously. Remember to preserve CURCHL if you use any other channels between calls to it.

### Shadow 0x32
Operation: The shadow ROM routine pointed to by HD_11 is called.
Officialy designated *Reserved for future expansion by SRL* it is the most powerful hook code in the ROM. Only the value of the A register can be passed to the routine, though all the values are returned from it. It can even be used to actualy page the BASIC ROM out, with the following code:

```asm
        LD HL,PAGOUT
        LD (HD_11),HL
        RST 8
        DEFB 32H
PAGOUT: POP HL ;remove 0700H from stack
        POP HL ;remove PAGOUT from stack
        ;rest of program
```