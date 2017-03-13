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
                "isfile": false,
                "status": true
            },
            "timestamp": "2017-03-13 13:36:09.146058",
            "status": true
        },
        "msg": "push OK.",
        "localCheck": {
            "check": {
                "isfile": false,
                "isdir": true,
                "status": true
            },
            "status": true,
            "timestamp": "2017-03-13 13:36:09.143503",
            "msg": "Check on local path successful."
        },
        "compress": {
            "msg": "push OK.",
            "local": {
                "encoding": {
                    "msg": "Encode successful",
                    "fileProcessed": "a20eebf8-9788-456b-8ea9-d33b842ca60e.zip.b64",
                    "status": true
                },
                "zip": {
                    "fileProcessed": "a20eebf8-9788-456b-8ea9-d33b842ca60e.zip",
                    "filesize": "1,028,644",
                    "msg": "zip operation successful",
                    "path": "/usr/sbin",
                    "zipmode": "w",
                    "status": true
                }
            },
            "status": true,
            "remoteServer": {
                "stdout": {
                    "User-agent": "PycURL/7.43.0 libcurl/7.47.0 GnuTLS/3.4.10 zlib/1.2.8 libidn/1.32 librtmp/2.3",
                    "decode": {},
                    "unzip": {
                        "fileProcessed": "/tmp/sbin.zip",
                        "filesize": "1,028,644",
                        "msg": "unzip operation successful",
                        "path": "/tmp",
                        "zipmode": "r",
                        "status": true
                    },
                    "msg": "unzip operation successful",
                    "status": true
                },
                "msg": "push OK.",
                "status": true
            }
        },
        "status": true
    }
}

```

--30--

