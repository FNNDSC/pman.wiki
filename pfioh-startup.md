# ``pfioh`` startup

## Abstract

This page provides the ``startup`` instructions for ``pfioh``, as well as what to expect/see once ``pfioh`` has started.

## Startup

The ``pfioh`` service can be started either "on the metal" (i.e. assuming a local installation) or via a dockerized container. 

### Local installation "on the metal"

To start the ``pfioh`` service assuming a local installation, run

```bash
pfioh --forever
```

### From a docker container

First, make sure that the latest version of the container is accessible;

```bash
docker pull fnndsc/pman
```

Then, if you are using a source repo, run the shadow helper script (with the same args) from the `docker-bin` dir -- note that this directory is in the repository source code. **To use this command you must have cloned the repository and be in the base directory**:

```bash
git clone https://github.com/FNNDSC/pman.git
```

and then

```bash
cd pman
```

followed by

```bash
docker-bin/pfioh --forever
```

If you don't have the source repository, you can simply run this:

```bash
docker run --name pman -v /home:/Users --rm -ti fnndsc/pman pfioh --forever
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