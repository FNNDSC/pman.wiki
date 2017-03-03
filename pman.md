# `pman`

## Abstract

`pman` manages processes, i.e. programs or applications that are run by an underlying system. For the most part, these processes are command line applications (i.e. have no GUI) and usually do not interact really with a user at all. The purpose of `pman` is to provide other software agents the ability to execute processes via `http` and then be able to respond to these agents when queried about the process. In the simplest case, `pman` is given some string text that is the command line of the program to run on an underlying system shell. This program is executed, and `pman` can then be asked for information about this process. 

## Installation / setup

See the main page [here](https://github.com/FNNDSC/pman).

## Running

### Quick start

`pman` is a service, or daemon, that starts up and then simply listens for things to do. To start up the service, run

```bash
pman --raw 1 --http  --port 5010 --listeners 12
```

see the in-line help for information on each of the passed flags, but importantly here is the 

* `--port 5010` that specifies the port on which `pman` will listen;
* `--listeners 12` that specifies how many threads to spawn. Each thread will hold/run a single application -- so `--listeners 12` means this instance of `pman` can service 12 requests *simultaneously*. This is important to understand. Once a job has been started or a request serviced, `pman` is ready to manage another request. -- the `listeners` denotes the number of effectively simultaneous requests to handle, and a request handler persists only as long as it takes to service the request. If `pman` is started with `--listeners 1`` this means that if a service request is being processed `pman` will not respond to other requests until the current request is complete.

### What to expect

When started as above, the terminal should display something like:

```
2017-03-03 21:07:29.214989 | <_MainThread(MainThread, started 140488191162112)> |                       __init__ | 
2017-03-03 21:07:29.215204 | <_MainThread(MainThread, started 140488191162112)> |                       __init__ | 
                +-----------------------------------------------+
                | Welcome to the pman process management system |
                +-----------------------------------------------+
        
2017-03-03 21:07:29.215493 | <_MainThread(MainThread, started 140488191162112)> |                       __init__ | 
        'pman' is a client/server system that allows users to monitor                                                                                                                                                                                        
        and control processes on (typically) Linux systems. Actual                                                                                                                                                                                           
        processes are spawned using the 'crunner' module and as such                                                                                                                                                                                         
        are ssh and HPC aware.                                                                                                                                                                                                                               

        The 'pman' server can be queried for running processes, lost/dead                                                                                                                                                                                    
        processes, exit status, etc.                                                                                                                                                                                                                         

        Communication from the 'pman' server is via JSON constructs. See the                                                                                                                                                                                 
        github page for more information.                                                                                                                                                                                                                    

        Typical calling syntax is:                                                                                                                                                                                                                           

                ./pman.py   --raw 1                 \                                                                                                                                                                                                        
                            --http                  \                                                                                                                                                                                                        
                            --ip <someIP>           \                                                                                                                                                                                                        
                            --port 5010             \                                                                                                                                                                                                        
                            --listeners <listeners>                                                                                                                                                                                                          

        
2017-03-03 21:07:29.215749 | <_MainThread(MainThread, started 140488191162112)> |                     col2_print |         Server is listening on
2017-03-03 21:07:29.216020 | <_MainThread(MainThread, started 140488191162112)> |                     col2_print |                              tcp://172.17.0.2:5010
2017-03-03 21:07:29.216291 | <_MainThread(MainThread, started 140488191162112)> |                     col2_print |                Router raw mode
2017-03-03 21:07:29.216554 | <_MainThread(MainThread, started 140488191162112)> |                     col2_print |                                                  1
2017-03-03 21:07:29.216823 | <_MainThread(MainThread, started 140488191162112)> |                     col2_print |        HTTP response back mode
2017-03-03 21:07:29.217085 | <_MainThread(MainThread, started 140488191162112)> |                     col2_print |                                                  1
```

It is often useful to keep an eye on this terminal while using `pman` since this captures all logging that `pman` will typically perform. To direct logs to a file, start `pman` with

```bash
pman --raw 1 --http --port 5010 --listeners 12 --debugToFile --debugFile ~/pman.log
```

Note that it is a good idea to specify the log target with a directory prefix/specifier.

## Interacting

### Saying hello...

Interacting with `pman` is best effected using the provided `purl` tool. First, `pman` can be asked for some basic info:

```bash
purl --content-type application/vnd.collection+json \                                                
 --content-type application/vnd.collection+json \
 --verb POST \
 --raw \
 --http 172.17.0.2:5010/api/v1/cmd \
 --jsonwrapper 'payload' \
 --msg \
 '{  "action": "hello",
         "meta": {
                 "askAbout":     "sysinfo",
                 "echoBack":     "Hi there!"
         }
 }' 
```

and in the terminal running `purl` you'll see a considerable amount of traffic. To only show a final JSON string output, append a `--quiet` to the command to turn off all logging noise and only show the final payload and to pretty print the JSON string add `--jsonpprintindent 4`.

In such a case the command becomes

```bash
purl --content-type application/vnd.collection+json \                                                
 --content-type application/vnd.collection+json \
 --verb POST \
 --raw \
 --http 172.17.0.2:5010/api/v1/cmd \
 --jsonwrapper 'payload' \
 --msg \
 '{  "action": "hello",
         "meta": {
                 "askAbout":     "sysinfo",
                 "echoBack":     "Hi there!"
         }
 }' --quite --jsonpprintindent 4
```

and results in 

```json
{
    "payloadsize": 90,
    "RESTverb": "POST",
    "action": "hello",
    "meta": {
        "askAbout": "sysinfo",
        "echoBack": "Hi there!"
    },
    "RESTheader": "POST /api/v1/cmd HTTP/1.1\r",
    "path": "/api/v1/cmd",
    "status": true,
    "receivedByServer": [
        "POST /api/v1/cmd HTTP/1.1\r",
        "Host: 172.17.0.2:5010\r",
        "User-Agent: PycURL/7.43.0 libcurl/7.47.0 GnuTLS/3.4.10 zlib/1.2.8 libidn/1.32 librtmp/2.3\r",
        "Accept: */*\r",
        "Content-type: application/vnd.collection+json\r",
        "Content-Length: 90\r",
        "\r",
        "{\"payload\": {\"action\": \"hello\", \"meta\": {\"askAbout\": \"sysinfo\", \"echoBack\": \"Hi there!\"}}}"
    ],
    "d_ret": {
        "sysinfo": {
            "memory": [
                67422126080,
                55895048192,
                17.1,
                10516230144,
                48169099264,
                14141243392,
                3601956864,
                808980480,
                7927816192,
                461950976
            ],
            "platform": "Linux-4.4.0-64-generic-x86_64-with-Ubuntu-16.04-xenial",
            "hostname": "ab570dec6043",
            "cpu_percent": 5.6,
            "loadavg": [
                1.37,
                1.11,
                0.99
            ],
            "uname": [
                "Linux",
                "ab570dec6043",
                "4.4.0-64-generic",
                "#85-Ubuntu SMP Mon Feb 20 11:50:30 UTC 2017",
                "x86_64",
                "x86_64"
            ],
            "version": "#85-Ubuntu SMP Mon Feb 20 11:50:30 UTC 2017",
            "system": "Linux",
            "cpucount": 24,
            "machine": "x86_64"
        }
    }
}
```

### Running/managing a job

Of course, the real purpose of `pman` is to manage jobs. Let's send it a simple job, the UNIX calendar command to simply print a month in a given year. In this case, the command we wish to run is `cal 7 1970`. Using `purl` this can be specified with:

```bash
purl --content-type application/vnd.collection+json \                                                
 --content-type application/vnd.collection+json \
 --verb POST \
 --raw \
 --http 172.17.0.2:5010/api/v1/cmd \
 --jsonwrapper 'payload' \
 --msg \
'{  "action": "run",
        "meta": {
                "cmd":      "cal 7 1970",
                "auid":     "rudolphpienaar",
                "jid":      "cal-job-1234",
                "threaded": true
        }
}' 
```
 
