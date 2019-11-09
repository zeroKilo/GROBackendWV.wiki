# ODSK.dll Useful binary edits

## Remove ALSR to have same offsets in IDA and Debugger
* Option 1 : [Use ALSR Remover Tool](https://github.com/zeroKilo/ALSRemover)
* Option 2 : open ubi.odsk_r.dll in hexeditor and goto address 0x156, make the 0x40 to 0x00

## Add more output to logs

* open ubi.odsk_r.dll in hexeditor
* find the byte pattern "05 60 F1 69 10 60 90 47 10 C7 05 70 F1 69 10 01 00 00 00"
* replace it with "05 60 F1 69 10 60 90 47 10 C7 05 70 F1 69 10 FF FF FF FF"
* now logs in Log folder should output ALOT more information

