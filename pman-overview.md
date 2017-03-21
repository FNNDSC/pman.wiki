# ``pman`` overview

## Abstract

`pman` manages processes, i.e. programs or applications that are run by an underlying system. For the most part, these processes are command line applications (i.e. have no GUI) and usually do not interact really with a user at all. The purpose of `pman` is to act as a control system for other software agents. These agents can send ``pman`` instructions via ``http`` and ``pman`` will service these instructions. For example, an external agent can ask ``pman`` to start a process, and then after some time the same (or other) agent can ask ``pman`` for information about that process. In the simplest case, `pman` is given some string text that is the command line of the program to run on an underlying system shell. 

## Installation / setup

See the main page [here](https://github.com/FNNDSC/pman).

## Startup

See the startup docs [here](https://github.com/FNNDSC/pman/wiki/pman-startup).

## Flags

    * ``--ip``
    IP of service. If not specified, will self-discover host IP. To limit communication only to and from ``localhost``, set this to ``localhost``.
)
parser.add_argument(
    '--port',
    action  = 'store',
    dest    = 'port',
    default = '5010',
    help    = 'Port to use.'
)
parser.add_argument(
    '--protocol',
    action  = 'store',
    dest    = 'protocol',
    default = 'tcp',
    help    = 'Protocol to use.'
)
parser.add_argument(
    '--rawmode',
    action  = 'store',
    dest    = 'raw',
    default = '1',
    help    = 'Router raw mode.'
)
parser.add_argument(
    '--listeners',
    action  = 'store',
    dest    = 'listeners',
    default = '1',
    help    = 'Number of listeners.'
)
parser.add_argument(
    '--http',
    action  = 'store_true',
    dest    = 'http',
    default = False,
    help    = 'Send HTTP formatted replies.'
)
parser.add_argument(
    '--debugToFile',
    action  = 'store_true',
    dest    = 'debugToFile',
    default = False,
    help    = 'If true, stream debugging info to file.'
)
parser.add_argument(
    '--debugFile',
    action  = 'store',
    dest    = 'debugFile',
    default = '%s/tmp/debug-pman.log' % os.environ['HOME'],
    help    = 'In conjunction with --debugToFile, stream debugging info to specified file.'
)
parser.add_argument(
    '--listenerSleep',
    action  = 'store',
    dest    = 'listenerSleep',
    default = '0.1',
    help    = 'A delay in each listener loop to prevent busy-wait.'
)


## Running

To run a process, see [here](https://github.com/FNNDSC/pman/wiki/pman-command:-run).

## Searching for a process

To search for a process, see [here](https://github.com/FNNDSC/pman/wiki/pman-command:-search).

## DataBase

``pman`` maintains a human-friendly/readable database of jobs and history, typically in the ``/tmp/pman`` directory of the machine on which it is run.

## REST-_like_!

REST purists will note that communicating with ``pman`` is not _pure_ REST, but rather REST-_like_. For example, querying ``pman`` is almost always done with ``POST`` requests as opposed to using ``GET`` verbs. The reason for this is partially historical and partially expedience. Information between the server and client is communicated in a JSON message payload and not really the ``http`` URL. 

Since translating the current packet/payload scheme into URL type format should be straightforward, future versions of ``pman`` are projected to be more fully REST compliant.

Having said that, ``pman`` does service ``GET`` requests, and the URL defines a location in the database space. In this model, there is a one-to-one correspondence between the URL data location and the data base as represented in the filesystem.

_--30--_