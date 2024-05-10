# PeeWee Script
A proprietary scripting language used in RDV data validation across RMC services:
- [achievements](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Achievements-Service)
- [ads](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Advertisement-Service)
- [missions](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Mission-Service)
- [ops](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Ops-Service)
- [stats](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Statistics-Service)

## Tokens
### Delimiters
Tokens are produced with:
```c
tokens = strtok(script, PeeWee::Delimiters)
```
where `PeeWee::Delimiters` contains:
- ` ` (space)
- `\n`
- `\t`

### Token IDs

| ID | Token |
|:-:|:-:|
|  |  |