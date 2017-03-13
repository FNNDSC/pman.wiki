# ``purl`` overview

## Abstract

`purl` is a command line app that sends `http` formatted payloads to a remote service, similar conceptually to and in some respects a poor man's [curl](https://curl.haxx.se/).

`purl` has some hidden goodies that make it well suited, however, for comms with `pman` and `pfioh`; although generically `purl` can be a drop-in replacement for `curl` in many `http` type uses.

## Installation / setup

See the main page [here](https://github.com/FNNDSC/pman).

## Startup

Starting `purl` is simply a case of typing it on the command line with appropriate flags:

```bash
purl
```

## Flags

* `--ip=X.X.X.X`
   
   The IP of this service (i.e. the host on which the service is running). `pfioh` will self-discover this if not specified. To limit communication only from `localhost` set this to `localhost`.

* `--port=5055`

   The port on which to run. Defaults to `5055`.

* `--quiet`

   A boolean flag. If specified, run quietly, i.e. no debug/logging info to host terminal.

* `--man <command>`

   Not yet implemented.

* `--forever`

   A boolean flag. Default is `true`. If `true` the service runs effectively forever, or until explicitly told to shut down. In `false` mode, service will service one request and then self-shutdown.


## Transfer modes

`pfioh` is typically used to transfer files (and directories) from one host to another. This payload is zipped and unzipped as necessary. Other than zip type transfer, `pman` also allows for `copy` and `symlink` type transfers (only useful in a NFS type filesystem).

_--30--_