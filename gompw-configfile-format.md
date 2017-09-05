# gompw configfile

## Locations
**Precedence**
1. ./gompw.toml
1. $HOME/.gompw.toml
1. /etc/gompw.toml

## Format
All elements are optional
```
masterPasswordSeed = <string>
fullname = <string>
password = <string>
passwordType = <string>
site = <string>
counter = <uint32>
```
_where counter >=1_