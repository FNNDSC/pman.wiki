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
            "path":         "/neuro/users/rudolphpienaar/src/pman"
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
purl --verb POST --raw --http 172.17.0.2:5010/api/v1/cmd --jsonwrapper 'payload' --msg \
```

simple copy/paste the above line into a terminal. Do not press enter!

### ``msg`` suffix

Assuming satisfied preconditions, let's search for the ``info`` information about a process. For example, let's ask for the ``info`` of the app with ``jid`` of ``cal-job-1234``:

Append (copy/paste) the following to the ``purl`` prefix command above and hit enter:

```bash
'{  "action": "info",
        "meta": {
                "key":          "jid",
                "value":        "cal-job-1234",
                "path":         "/"
        }
}' --quiet --jsonpprintindent 4  
```

## return payload

The above call returns the JSON string:

```json
{
    "action": "info",
    "d_ret": {
        "0.1": {
            "20170303164938.122651_6e09943c-6fc0-45c8-b088-2394e5886b69": {
                "endInfo": {
                    "allJobsDone": true
                }
            }
        },
        "0.0": {
            "20170303164938.122651_6e09943c-6fc0-45c8-b088-2394e5886b69": {
                "startInfo": {
                    "allJobsStarted": true
                }
            }
        }
    },
    "path": "/api/v1/cmd",
    "RESTverb": "POST",
    "receivedByServer": [
        "POST /api/v1/cmd HTTP/1.1\r",
        "Host: 172.17.0.2:5010\r",
        "User-Agent: PycURL/7.43.0 libcurl/7.47.0 GnuTLS/3.4.10 zlib/1.2.8 libidn/1.32 librtmp/2.3\r",
        "Accept: */*\r",
        "Content-type: application/vnd.collection+json\r",
        "Content-Length: 93\r",
        "\r",
        "{\"payload\": {\"action\": \"info\", \"meta\": {\"key\": \"jid\", \"value\": \"cal-job-1234\", \"path\": \"/\"}}}"
    ],
    "status": true,
    "RESTheader": "POST /api/v1/cmd HTTP/1.1\r",
    "meta": {
        "key": "jid",
        "value": "cal-job-1234",
        "path": "/"
    },
    "payloadsize": 93
}
```

with the ``endInfo`` and ``startInfo`` values as shown.

--30--

