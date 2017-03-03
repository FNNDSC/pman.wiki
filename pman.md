# `pman`

## Abstract

`pman` manages processes, i.e. programs or applications that are run by an underlying system. For the most part, these processes are command line applications (i.e. have no GUI) and usually do not interact really with a user at all. The purpose of `pman` is to provide other software agents the ability to execute processes via `http` and then be able to respond to these agents when queried about the process. In the simplest case, `pman` is given some string text that is the command line of the program to run on an underlying system shell. This program is executed, and `pman` can then be asked for information about this process. 

## Installation / setup

See the main page [here](https://github.com/FNNDSC/pman).

## Running

`pman` is a service, or daemon, that starts up and then simply listens for things to do. To start up the service, run

```bash
pman --raw 1 --http  --port 5010 --listeners 12
```

see the in-line help for information on each of the passed flags, but importantly here is the 

* `--port 5010` that specifies the port on which `pman` will listen;
* `--listeners 12` that specifies how many threads to spawn. Each thread will hold/run a single application -- so 12 listeners means this instance of `pman` can service 12 jobs *simultaneously*. This is important to understand -- the `listeners` denotes the number of effectively simultaneous requests to handle, and a request handler persists only as long as it takes to spawn the app on the underlying shell. Once started, `pman` is ready to service another request. 




 
