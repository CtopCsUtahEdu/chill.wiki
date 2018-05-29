# Install IEGenLib

## Steps

This guide assumes we want to install [IEGenLib](https://github.com/ztuowen/IEGenLib) into `IEGENHOME`

* clone the repository and get into the source tree
* switch branch to `SC16_IEGenLib`
* create build directory: `mkdir build`
* `cmake .. -DCMAKE_INSTALL_PREFIX=<IEGENHOME>`
* build and install `make install`

IEGenLib have several dependencies and they are built in-tree but not distributed by the install: `isl & gmp`
. It will need to setup the build, there are two ways to do it:

1. If you've install isl from official repository there is nothing to do.
2. Move all files from `<IEGENSRC>/install` to `IEGENHOME`