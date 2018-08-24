Cloning and using the source repo

# Abstract

This page describes how to clone the source repo.

# Methods

The steps are quite simple: basically clone the repo and then `cd` into it.

## Preconditions

These instructions assume some un*x type environment (i.e. Linux or macOS).

## Location for the repo

Change directory to some location to contain the source repo. We'd suggest a directory called `src` off your home directory

```bash
cd ~/
mkdir src      # assuming that this doesn't exist yet
```

## clone with ``http``

Now, simply clone (or pull/checkout) the repository from github:

```bash
git clone https://www.github.com/FNNDSC/pman.git
```

## enter the base/root directory

Finally, "enter" the base directory of the checked out/cloned source:

```bash
cd pman
```

or, more fully:

```bash
cd ~/src/pman
```

_--30--_