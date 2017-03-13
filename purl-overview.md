# ``purl`` overview

## Abstract

`purl` is a command line app that sends `http` formatted payloads to a remote service, similar conceptually to and in some respects a poor man's [curl](https://curl.haxx.se/).

`purl` has some hidden goodies that make it well suited, however, for comms with `pman` and `pfioh`; although generically `purl` can be a drop-in replacement for `curl` in many `http` type uses.

## Installation / setup

See the main page [here](https://github.com/FNNDSC/pman).

## Startup

Starting `purl` is simply a case of typing it on the command line with appropriate flags. Use

```bash
purl -h
```

for some quick help.

## Flags

* `-h, --help`            
  show this help message and exit
  
* `--msg MSG`             
  Message to send to `pman`, `pfioh` or similar listener. **Note this MUST be JSON formatted**!

*  `--verb VERB`           
   REST verb to use. Defaults to GET.

* `--http HTTP`           
   URL or HTTP string: <IP>[:<port>]</some/path/> of remote service.

*  `--auth AUTH`           
   user:passwd authorization
 
* `--jsonwrapper JSONWRAPPER`
   wrap msg in optional outer containing JSONWRAPPER layer.

*  `--quiet`
   if specified, only echo final JSON output returned from server
  
* `--raw`
  if specified, do not wrap return data from remote call in json field
  
* `--oneShot`
   if specified, transmit a shutdown ctl to the remote service after event. This basically shuts down the remote service once it has responded to this request. Only valid for `pfioh` remote services.

*  `--man MAN`             
   request help: --man commands
  
* `--content-type CONTENTTYPE`
   content type
  
* `--jsonpprintindent JSONPPRINTINDENT`
   pretty print json-formatted payloads


_--30--_