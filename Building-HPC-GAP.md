# WARNING: THIS DOCUMENTATION IS COMPLETELY OUT-OF-DATE!!!

# Building HPC-GAP

In the following, the term `GAPROOT` will always refer to the root directory of your clone of the gap repository.

## Downloading the source

We need to retrieve two repositories from GitHub:

    git clone https://github.com/gap-system/gap
    cd gap/hpcgap
    git clone https://github.com/gap-system/ward

## Building ward

`ward` is a tool which parses and transforms the GAP C source code for HPC-GAP. We need to build it. So, change into the `ward` directory we just cloned, and run the build script:

    cd GAPROOT/hpcgap/ward
    ./build.sh

## Building HPC-GAP

    cd GAPROOT
    ./autogen.sh
    ./configure --enable-hpcgap
    make

After you are done with this, you can change to the `GAPROOT` directory and use `bin/gap.sh` as usual to start GAP. We strongly recommend to start GAP with the `-r` option since your local customisation may not yet be compatible with HPC-GAP.

## Building the documentation

Currently HPC-GAP does not support workspaces, and for that reason, its `make doc` target does not work, as it uses workspaces.
However, regular GAP also builds the HPC-GAP manual.

 TODO: insert instructions here... e.g. suggest to use out-of-tree builds and share a manual with a plain GAP; or tweak 


## Building packages for use with HPC-GAP

GAP packages that contain C / C++ code need to be compiled in a specific way to be usable with HPC-GAP. In fact, the code usually needs to be changed, too. Some of the GAP packages may run well in the main execution thread, but can not be used from other threads. For now, only the IO and orb packages are known to be compatible with HPC-GAP in their customised versions available [here](ftp://ftp.gap-system.org/pub/gap/hpcgap-alpha/).  To compile them for use with HPC-GAP, use these steps (assuming you put the packages in the `pkg` subdir of the HPC-GAP directory):

    ./configure CFLAGS="`cat ../../build/cflags`"
    make