# WARNING: THIS DOCUMENTATION IS COMPLETELY OUT-OF-DATE!!!

# Building HPC-GAP

## Creating an installation point

First, create a new directory and change to it.

    mkdir hpcgap
    cd hpcgap

The directory above can be given any name and it can be anywhere on your system.

## Downloading the source

Next, retrieve the following two repositories from GitHub:

    git clone -b hpcgap-default git://github.com/gap-system/gap
    git clone git://github.com/gap-system/ward

If you have a GitHub login and have SSH setup so that you can clone via their SSH interface, you can alternatively use the ssh-based URLS, e.g.:

    git clone -b hpcgap-default git+ssh://git@github.com/gap-system/gap
    git clone git+ssh://git@github.com/gap-system/ward

If you are not interested in contributing/having access to older HPC-GAP versions you can add `--depth 1` which will speed up the download:

    git clone --depth 1 -b hpcgap-default git://github.com/gap-system/gap
    git clone --depth 1 git://github.com/gap-system/ward

## Building HPC-GAP

The next step is to build HPC-GAP. You will require a relatively recent installation of Python 2 (not 3) on your system. The command `python --version` should output a version number that is something like `Python 2.7.9`, though the last two digits are not important.

To build it, change to the gap subdirectory into which you cloned the repository and use the `make.hpc` script. Do NOT use the `configure` script in the main directory; that one exists only to make merging with the main branch of gap easier.

    cd gap
    ./make.hpc

After you are done with this, you can change to the gap directory and use `bin/gap.sh` as usual to start GAP. We strongly recommend to start GAP with the `-r` option since your local customisation may not yet be compatible with HPC-GAP.

## Building the documentation

In order to build the documentation for HPC-GAP, the GAPDoc package needs to be present in the `pkg` subdirectory - which usually is the case.
If it is not present, you can, for example, create a symlink `pkg` pointing to the `pkg` directory of the installation of the latest GAP release.

Now, from the `hpcgap/gap` directory do the following:

    cd doc/hpc
    ../../bin/gap.sh makedocrel.g

This will create both the files `chap0.html` and `manual.pdf` and enable you to use the GAP Help System from within HPC-GAP.

To make the standard GAP-manuals, you can also change back to the hpcgap root-directory and run the following:

    cd gap
    make manuals

## Building packages for use with HPC-GAP

GAP packages that contain C / C++ code need to be compiled in a specific way to be usable with HPC-GAP. In fact, the code usually needs to be changed, too. Some of the GAP packages may run well in the main execution thread, but can not be used from other threads. For now, only the IO and orb packages are known to be compatible with HPC-GAP in their customised versions available [here](ftp://ftp.gap-system.org/pub/gap/hpcgap-alpha/).  To compile them for use with HPC-GAP, use these steps (assuming you put the packages in the `pkg` subdir of the HPC-GAP directory):

    ./configure CFLAGS="`cat ../../build/cflags`"
    make
