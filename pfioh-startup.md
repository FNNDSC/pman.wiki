# ``pfioh`` startup

## Abstract

This page provides the ``startup`` instructions for ``pfioh``, as well as what to expect/see once ``pfioh`` has started.

## Startup

To start the ``pfioh`` service, run

```bash
pfioh --forever
```

see the in-line help or the [overview](https://github.com/FNNDSC/pman/wiki/pfioh-overview) for information on each of the passed flags

### What to expect

When started as above, the terminal should display something like:

```
          __ _       _
       / _(_)     | |
 _ __ | |_ _  ___ | |__
| '_ \|  _| |/ _ \| '_ \
| |_) | | | | (_) | | | |
| .__/|_| |_|\___/|_| |_|
| |
|_|



                         A simple http file IO handler

    `pfioh' is a simple http-based file I/O handler/server allowing software
    agents to perform useful file transfers over http.

    `pfioh' handles HTTP REST-like requests on a given port -- it can accept
    incoming file data from a client, and can also return server-side file trees
    to a client.

    `pfioh' can also zip up/unzip file trees so that entire paths can be easily
    transferred.


                   Listening on address:                              172.17.0.2
                      Listening on port:                                    5055
                  Server listen forever:                                    True


	Waiting for incoming data...

                                              1
```

Note in the above example the service is listening on host `172.17.0.2:5055` which will be used in all subsequent examples.



_--30--_