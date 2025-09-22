# Report codes and messages

Dec|Hex|Message
---|---|-------
-01|FF|"Program finished"
+00|00|"Nonsense in BASIC"
+01|01|"Invalid stream number"
+02|02|"Invalid device expression"
+03|03|"Invalid name"
+04|04|"Invalid drive number"
+05|05|"Invalid station number"
+08|06|"Missing name"
+07|07|"Missing station number"
+08|08|"Missing drive number"
+09|09|"Missing baud rate"
+10|0A|"Header mismatch error"
+11|0B|"Stream already open"
+12|0C|"Writing to a 'read' file"
+13|0D|"Reading a 'write' file"
+14|0E|"Drive 'write' protected"
+15|0F|"Microdrive full"
+16|10|"Microdrive not present"
+17|11|"File not found"
+18|12|"Hook code error"
+19|13|"CODE error"
+20|14|"MERGE error"
+21|15|"Verification has failed"
+22|16|"Wrong file type"

The error report number 8 "End of file" (mentioned in the Basic programming manual) is in the main ROM and is enabled when the IF1 is active.