# ``pfioh`` overview

## Abstract

`pfioh` is a file transfer service that understands `pman`-like `http` formatted URLs containing `pman`-type JSON `msg` payloads.

## Installation / setup

See the main page [here](https://github.com/FNNDSC/pman).

## Startup

See the startup docs [here](https://github.com/FNNDSC/pman/wiki/pfio-startup).

## Transfer modes

`pfioh` is typically used to transfer files (and directories) from one host to another. This payload is zipped and unzipped as necessary. Other than zip type transfer, `pman` also allows for `copy` and `symlink` type transfers (only useful in a NFS type filesystem).

_--30--_