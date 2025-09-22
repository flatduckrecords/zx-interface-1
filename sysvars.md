# ZX Spectrum system variables

IY|Hex|Dec|Name|Description
-|-|-|-|-
-058|5C00|23552|KSTATE|Keyboard byte
-050|5C08|23560|LAST|Last keypress
-049|5C09|23561|REPDEL|Delay until repeat starts (default +35)
-048|5C0A|23562|REPPER|Key repeat delay (default 5)
-047|5C0B|23563|DEFADD|=> DEF FN params during evaluation
-045|5C0D|23565|KDATA|Second byte of colour control from keyboard
-044|5C0E|23566|TVDATA|Both bytes of colour, AT, TAB controls
-042|5C10|23568|STRMS|Address of stream array (attached channels)
-004|5C36|23606|CHARS|+256 = bit patterns of ASCII character set
-002|5C38|23608|RASP|Duration of buzz (eg if no mem for input)
-001|5C39|23609|PIP|Duration of keyboard click (default 0)
+000|5C3A|23610|ERRNR|+1 = error report code <<< IY points here
+001|5C3B|23611|FLAGS|Eg bit 5=LASTK is valid/bit 1=printer output
+002|5C3C|23612|TVFLAG|Flag bits
+003|5C3D|23613|ERRSP|=> top of stack for RET on error
+005|5C3F|23615|LISTSP|=> return from auto list
+007|5C41|23617|MODE|Keyword, Extended, Graphics or Letters/Caps
+008|5C42|23618|NEWPPC|Next line number of program
+010|5C44|23620|NSFFC|Next statement offset (in next line)
+011|5C45|23621|PPC|Current program line number
+013|5C47|23623|SUBPFC|Current statement offset (in current line)
+014|5C48|23624|BORDCR|Bits 5 4 3 = Border colour
+015|5C49|23625|EPPO|Frogram cursor line number
+017|5CAB|23627|VARS|=> first variable
+019|5C4D|23629|DEST|=> variable during assigment
+021|5C4F|23631|CHANS|=> first channel area
+023|5C51|23633|CURCHL|=> current channel entry
+025|5C53|23635|PROG|=> first line number in program
+027|5C55|23637|NXTLIN|=> next program line
+029|5C57|23639|DATADD|=> just past last DATA item read
+031|5C59|23641|ELINE|edit line
+033|5C58|23643|KCUR|=> cursor
+035|5C5D|23645|CHADD|=> next program byte
+037|5C5F|23647|XPTR|=> syntax error
+039|5C61|23649|WORKSP|=> workspace
+041|5C63|23651|STKBOT|=> calculator stack base
+043|5C25|23653|STKEND|Topmost address used by BASIC
+045|5C67|23655|BREG|Byte used by calculator
+046|5C68|23656|MEM|=> calculator memory
+048|5C6A|23658|FLAGS2|Bit flags
+049|5C6B|23659|DFSZ|Lines in lower screen (default 2)
+050|5C6C|23660|STOP|Line number of top line of auto list
+052|5C6E|23662|OLDPPC|Continuation line number
+054|5C70|23664|OSPPC|(or OSPCC) continuation statement number
+055|5C71|23665|FLAGX|0: Set when dealing with a complete simple string<br>1: Set when dealing with a new (rather than existing) variable<br>2: Unused<br>3: Unused<br>4: Unused<br>5: Reset when in editing mode, set when in INPUT mode<br>6: Unused<br>7: Set when dealing with INPUT LINE
+056|5C72|23666|STRLEN|String length during assignment
+058|5C74|23668|TADDR|=> next syntax table item
+060|5C76|23670|SFED|word used by randon number routines
+062|5C78|23672|FRAMES|Frame counter: low, medium, high bytes
+065|5C7B|73675|UDG|=> bit patterns for user defined graphics
+067|5C70|23677|COORDS|Plot x value
+068|5C7E|23678||Plot y value
+069|5C7F|23679|PPOSN|Printer position (range 33-02)
+070|5C80|23680|PRCC|Low bute of next address in printer buffer
+071|5C81|23681||Spare
+072|5C82|23682|ECHOE|Column, Line for input buffer
+174|5C84|23684|DFCC|Next screen location for PRINT
+076|5C86|23686|DFCCL|Newt screen location in lower screen
+078|5C88|23688|SPOSN|Screen column 33-02
+079|5C89|23689||Screen line 24-01
+080|5C8A|23690|SPOSNL|Lower screen column
+081|5C8B|23691||Lower screen line
+082|5C8C|23692|SCRCT|-1 = remaining scroll count (0 is maximum)
+083|5C8D|23693|ATTRP|Screen colours
+084|5C8E|23694|MASKP|Defines the transparent screen colours
+085|5C8F|23695|ATTRT|Temporary colours
+086|5C90|23696|MASKT|Defines the transparent temporary colours
+087|5C91|23697|PFLAG|Bit flags
+088|5C92|23698|MEMBOT|Scratchpad area for calculator routines
+118|5CB0|23728|SPARE2|Word referenced only by NMI @ 0066H
+120|5CB2|23730|RAMTOP|=> highest stack byte (value 3E hex)
+122|5CB4|23732|PRAMT|=> highest byte that passed RAM test
+123|5CB5|23733||…last standerd system variable byte

## Extra system variables used with Interface 1

IY|Hex|Dec|Name|Description
-|-|-|-|-
+124|5CB6|23734|FLAGS3|Bit 0 - extended command<br>bit 1 - CLEAR #<br>bit 2 - ERRSP altered<br>bit 3 - networking<br>bit 4 - LOADing<br>bit 5 - SAVEing<br>bit 6 - MERGEing<br>bit 7 - VERIFYing
+125|5CB7|23735|VECTOR|Address used to extend the Basic interpreter usuallly 0x01F0
+127|5CB9|23737|SBRT|ROM paging subroutine
+128|5CBA|23738|SERTHL|
+137|5CC3|23747|BAUD|Two byte number determining baud rate: (3500000/(26*baud rate))-2
+139|5CC5|23749|NTSTAT|Own net station number 1-64 (default 1)
+140|5CC6|23750|IOBORD|Border colour during I/O (default black)
+141|5CC7|23751|SERFL|RS232 flag (on input, 1=byte buffered)
+142|5CC8|23752|SERBYT|RS232 byte (on input, backup buffer)
+143|5CC9|23753|SECTOR|Two byte workspace used by Microdrive
+145|5CCB|23755|CHADDT|Temporary store for CHADD
+147|5CCD|23757|NTRESP|Store for net response code
+148|5CCE|23758|NTDEST|Destination station number 0-64
+149|5CCF|23759|NTSRCE|Source station number 1-64
+150|5CD0|23760|NTNUMS|Net block number 0-65535
+152|5CD2|23762|NTTYPE|Header type code
+153|5CD3|23763|NTLEN|Data block length 0-255
+154|5CD4|23764|NTDCS|Data block checksum
+155|5CD5|23765|NTHCS|Header block checksum
+156|5CD6|23766|DSTR1|Two byte drive number 1-8
+158|5CD8|23768|SSTR1|Stream number 1-15
+159|5CD9|23769|LSTR1|Device type M/N/T/B
+160|5CDA|23770|NSTR1|Two byte length of filenane
+162|5CDC|23772|FSTR1|Address of filename
+164|5CDE|23774|DSTR2|Two byte drive number 1-8
+166|5CE0|23776|SSTR2|Stream number 1-15
+147|5CE1|23777|LSTR2|Device type M/N/T/B
+168|5CE2|23778|NSTR2|Two byte length of filename
+170|5CE4|23780|FSTR2|Address of filename
+172|5CE6|23782|HD00|File type:<br>0: program<br>1: numeric array<br>2: string array<br>3: bytes
+173|5CE7|23783|HD0B|Length of data 0-65535
+175|5CE9|23783|HD0D|Start of data 0-65535
+177|5CEB|23787|HD0F|Program length 0-65535
+179|5CED|23789|HD11|Line number to start program (also used by Hook code 0x32)
+181|5CEF|23791|COPIES|Number of copies made by SAVE (default 1, resets after SAVE)
+182|5CF0|23792||Start of Microdrive map & channel space
||5D05|23813||(PROG) Start of program when IF enabled & streams closed

Notes:

FLAGS3 is normally zeroed whenever the Shadow ROM pages out. It can be usefully addressed by IY +124.

The parameters in the routine SBRT are POKEd in by the shadow ROM. The RETurn goes to location 8, but there is always a 0000 entry next on the stack to differentiate it from an error.

The variable names HD__00 to HD__11 are taken from their directly equivalent ones used by the 16K ROM cassette routines, addressed by IX+0 to IX+0x11.