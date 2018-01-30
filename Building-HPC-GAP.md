# Building HPC-GAP

## Downloading the source

We need to retrieve repositories `gap-system/gap` and `gap-system/ward` from GitHub:

    git clone https://github.com/gap-system/gap
    cd gap/hpcgap
    git clone https://github.com/gap-system/ward

## Building ward

`ward` is a tool which parses and transforms the GAP C source code for HPC-GAP. We need to build it. So, change into the `ward` directory we just cloned, and run the build script:

    cd ward
    ./build.sh

## Building HPC-GAP

    cd ../..
    ./autogen.sh
    ./configure --enable-hpcgap
    make

After you are done with this, you can change to the `GAPROOT` directory and use `bin/gap.sh` as usual to start GAP. We strongly recommend to start GAP with the `-r` option since your local customisation may not yet be compatible with HPC-GAP.

## Building the documentation

Currently HPC-GAP does not support workspaces, and for that reason its `make doc` target does not work.
However, regular GAP also builds the HPC-GAP manual.

TODO:
- does GAP build the HPC-GAP manual? Check this.
- insert instructions here on how to get the manual (out-of-tree builds and share a manual with a plain GAP?)


## Building packages for use with HPC-GAP

Some of the GAP packages may run well in the main execution thread, but can not be used from other threads. For now, only the IO and orb packages are known to be somewhat compatible with HPC-GAP.

# Troubleshooting
If any of the above instructions do not work or are in any way unclear, please contact [ssiccha](https://github.com/ssiccha) via [email](mailto:sergio.siccha@gmail.com).