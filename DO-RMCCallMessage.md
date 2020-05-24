# DO RMCCall Message
* `DWORD DOClassID //decimal`
* `BYTE DO method`
* `WORD callID`
* `WORD flags`
* `WORD unknown //in request it's 0`
* `DWORD sourceID`
* `DWORD targetObject //of DOC class`
* `WORD DOC_methodID`
* `WORD unknown //liekly a checksum`
* `00 00 00 00 00 00 //in request`