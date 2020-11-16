# Yeti_Release.exe useful binary edits

## Load Language files unencrypted
* [download and replace with decrypted language files](https://drive.google.com/open?id=1txamRnBINJ46KQZ4kXEHAqHW25XmGxGX)
* replace `51 52 50 E8 AF 52 52 00 83 C4 0C`
* with `90 90 90 90 90 90 90 90 90 90 90`

## Remove WS_EX_TOPMOST flag from splashscreen window
* replace 2 instances of `68 08 00 08 00`
* with `68 00 00 08 00`

## Allow post-client server creation
* at 0x6AFD5E
* replace `74` with `75`

# ODSK.dll useful binary edits

## Remove ALSR to have same offsets in IDA and Debugger
* Option 1 : [Use ALSR Remover Tool](https://github.com/zeroKilo/ALSRemover)
* Option 2 : open ubi.odsk_r.dll in hexeditor and goto address 0x156 and replace the 0x40 with 0x00

## Add more output to logs
* replace `05 60 F1 69 10 60 90 47 10 C7 05 70 F1 69 10 01 00 00 00`
* with `05 60 F1 69 10 60 90 47 10 C7 05 70 F1 69 10 FF FF FF FF`

# AICLASS_PCClient_R.dll useful binary edits

* [Debug Screens](https://github.com/zeroKilo/GROBackendWV/wiki/Debug-Screens)