# ``pfioh`` command: ``pushPath`` (``zip``)

## Abstract

This page describes the ``pushPath`` command to ``pfioh``. It is used to ``push`` a directory tree to a remote server. In this example, the tree is zipped up at the source, and then unzipped on the remote server.

## Preconditions

* This page assumes that ``pfioh`` is listening on: ``172.17.0.2:5055``.
* Make sure that ``pfioh`` has been started (see [here](https://github.com/FNNDSC/pman/wiki/pfioh-startup) for more info):

```bash
pfioh --forever
```

## ``msg`` summary ##

The ``msg`` payload of the REST interaction with ``pfioh`` is:

```json
{  "action": "pushPath",
    "meta": {
        "remote": {
            "path":         "/tmp"
        },
        "local": {
            "path":         "/usr/sbin"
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

Assuming satisfied preconditions, let's push a directory tree from the machine/host running ``purl`` to the remote machine:

Append (copy/paste) the following to the ``purl`` prefix command above and hit enter:

```bash
'{  "action": "pushPath",
    "meta": {
        "remote": {
            "path":         "/tmp"
        },
        "local": {
            "path":         "/usr/sbin"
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
This will push the local ``/usr/sbin`` directory out to the remote machine and unpack to that machine's ``/tmp`` directory.

## return payload

The above call returns the JSON string:

```json

```

--30--

