# ``pfioh`` command: ``pullPath`` (``zip``)

## Abstract

This page describes the ``pullPath`` command to ``pfioh``. It is used to ``pull`` a directory tree to a remote server. In this example, the tree is zipped up at the remote server, transferred locally, and then unzipped at the specified local destination.

## Preconditions

* This page assumes that ``pfioh`` is listening on: ``172.17.0.2:5055``.
* Make sure that ``pfioh`` has been started (see [here](https://github.com/FNNDSC/pman/wiki/pfioh-startup) for more info):

```bash
pfioh --forever
```

## ``msg`` summary ##

The ``msg`` payload of the REST interaction with ``pfioh`` is:

```json
{  "action": "pullPath",
    "meta": {
        "remote": {
            "path":         "/usr/sbin"
        },
        "local": {
            "path":         "/tmp"
        },
        "transport": {
            "mechanism":    "compress",
            "compress": {
                "encoding": "base64",
                "archive":  "zip",
                "unpack":   true,
                "cleanup":  true
            }
        }
    }
}
```

## ``info``

### ``purl`` prefix

Start the ``purl`` command with

```bash
purl --verb POST --http 172.17.0.2:5055/api/v1/cmd/ --msg \
```

simple copy/paste the above line into a terminal. Do not press enter!

### ``msg`` suffix

Assuming satisfied preconditions, let's pull a directory tree from the remote machine/host to the remote local machine:

Append (copy/paste) the following to the ``purl`` prefix command above and hit enter:

```bash
'{  "action": "pullPath",
    "meta": {
        "remote": {
            "path":         "/usr/sbin"
        },
        "local": {
            "path":         "/tmp"
        },
        "transport": {
            "mechanism":    "compress",
            "compress": {
                "encoding": "base64",
                "archive":  "zip",
                "unpack":   true,
                "cleanup":  true
            }
        }
    }
}' --quiet --jsonpprintindent 4  
```
This will pull the remote ``/usr/sbin`` directory to the local machine's ``/tmp`` directory. Note that the ``zip`` compression will not preserve file mode bits (executable files need to have their execute bit explicitly set again).

## return payload

The above call returns the JSON string:

```json
{
    "stdout": {
        "remoteCheck": {
            "size": "48",
            "msg": "Check on remote path successful.",
            "response": {
                "isdir": true,
                "status": true,
                "isfile": false
            },
            "timestamp": "2017-03-13 14:42:09.973829",
            "status": true
        },
        "localCheck": {
            "msg": "Check on local path successful.",
            "check": {
                "isdir": true,
                "status": true,
                "isfile": false
            },
            "status": true,
            "timestamp": "2017-03-13 14:42:09.969986"
        },
        "status": true,
        "msg": "unzip operation successful",
        "compress": {
            "remoteServer": {
                "size": "1,372,100",
                "msg": "PULL successful",
                "response": "<truncated>",
                "timestamp": "2017-03-13 14:42:10.235504",
                "status": true
            },
            "localOp": {
                "unzip": {
                    "path": "/tmp",
                    "msg": "unzip operation successful",
                    "fileProcessed": "/tmp/sbin.zip",
                    "status": true,
                    "timestamp": "2017-03-13 14:42:10.302147",
                    "filesize": "1,028,681",
                    "zipmode": "r"
                },
                "decode": {
                    "msg": "Decode successful",
                    "fileProcessed": "/tmp/sbin.zip",
                    "status": true
                }
            },
            "status": true,
            "msg": "unzip operation successful"
        }
    }
}
```
## oneShot

If `--oneShot` is passed to `purl`, then a server control message is transmitted after the file IO event that effectively shuts down the remote server:

```bash
'{  "action": "pullPath",
    "meta": {
        "remote": {
            "path":         "/usr/sbin"
        },
        "local": {
            "path":         "/tmp"
        },
        "transport": {
            "mechanism":    "compress",
            "compress": {
                "encoding": "base64",
                "archive":  "zip",
                "unpack":   true,
                "cleanup":  true
            }
        }
    }
}' --quiet --jsonpprintindent 4  --oneShot
```


--30--

