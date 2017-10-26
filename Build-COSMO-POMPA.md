# COSMO compilation and installation

The process has been simplified through the usage of only one script. The script is available in the `buildenv` repository at the `PallasKat` organization. Hence the project can  be cloned like:

```
git clone git@github.com:PallasKat/buildenv.git
git fetch
git checkout crclim
```

and the script is located in:

```
buildenv/package_builder/build_cosmo.sh
```

## Building COSMO-POMPA

First we show how to compile the whole chain: STELLA, then the CPP Dycore (part of COSMO-POMPA) and finally COSMO. This is done in a pretty straightforward manner like:

```
path/to/buildenv/package_builder/build_cosmo.sh -c cray -t cpu -o MeteoSwiss-APN -q C2SM-RCM -g -d -p
```

and is the simplest way to build the whole model. This instruct the script to:

1. clone STELLA `master` branch from the `MeteoSwiss-APN` organization and then COSMO-POMPA `master` from the `C2SM-RCM`

2. compile unsing the `cray` compiler (`-c`, for compiler) and to target the `CPU` architecture (`-t` for target). Then it should compile STELLA (`-g`, for GNU STELLA), the CPP Dycore (`-d`, for Dycore) and finally COSMO (`-p`, for POMPA)

3. the installation directory is the current working directory as a prefix and append the following:
    - `stella/gnu` for the STELLA install directory,
    - `dycore/{target}/gnu` for the Dycore install directory,
    - `cosmo/{target}/{compiler}` for the COSMO install directory

The user should note that: 
- when compiling STELLA the CPU and GPU version of the library is compiled (the target is ignored) 
- with STELLA and the CPP Dycore the compiler is ignored as only the GNU compiler (for CPU) or the NVCC compiler (for GPU) is used to compile them. 

In other words the compiler only applies for COSMO and the target only applies for the CPP Dycore and COSMO and the COSMO.

The user should also note that: 
- the script **deletes** the `stella` and `cosmo-pompa` directories in the current working directory before doing any clone operation,
- the script **deletes** the install directories to ensure a clean installation.

These actions are triggered only if the build one of the three components (i.e. STELLA, the Dycore and COSMO) is requested.

## Configuring the builds

It's possible to build only a part of the whole chain, using a more specific STELLA configuration or other branches. To do so one can use the following options:

- set the STELLA branch, e.g. `-b crclim`
- set the STELLA levels: e.g. k-flat `-f 8` and k-levels `-k 40` where non default values change the STELLA install path to:

```
install/prefix/stella_kflat8_klevels40/gnu/
```

- set the Dycore and COSMO-POMPA branch, e.g. `-a crclim`
- set the install prefix, e.g. `-i crclim/install`. Considering the previous examples the installation paths will be:

```
crclim/install/stella_kflat8_klevels40/gnu/
crclim/install/dycore/cpu/gnu/
crclim/install/cosmo/cpu/cray/
```

- request single precision with `-4`
- request a bit-reproducible build with `-x`

All this together generates the following command:

```
path/to/buildenv/package_builder/build_cosmo.sh -c cray -t cpu -o MeteoSwiss-APN -q C2SM-RCM -g -d -p -f 8 -k 40 -b crclim -a crclim -i crclim/install -4 -x
```

Once you execute the script, please ensure that the configuration is correct by checking the script output:

```
===============================================================
BUILD CONFIGURATION
===============================================================
TASKS
  DO STELLA COMPILATION:    ON
  DO DYCORE COMPILATION:    ON
  DO POMPA COMPILATION:     OFF
COMPILATION
  COMPILER:                 gnu
  TARGET:                   cpu
  SINGLE PRECISION:         OFF
  BIT-REPRODUCIBLE:         OFF
  VERBOSE:                  OFF
  CLEAN:                    ON
REPOSITORIES
  STELLA ORGANIZATION:      MeteoSwiss-APN
  STELLA BRANCH:            crclim
  K-FLAT:                   DEFAULT
  K-LEVEL:                  DEFAULT
  COSMO ORGANIZATION:       C2SM-RCM
  COSMO BRANCH:             crclim
INSTALL PATHS
  SLAVE:                    N/A
  PROJECT NAME:             N/A
  INSTALL PREFIX:           /users/chopin/install
  STELLA INSTALL:           /users/chopin/install///stella/cpu/gnu
  DYCORE INSTALL:           /users/chopin/install///dycore/cpu/gnu
  COSMO INSTALL:            /users/chopin/install///cosmo/cpu/cray
===============================================================
```

Don't mind `SLAVE` and `PROJECT NAME` options as those are dedicated to build more specific install path for Jenkins plans (those generate the `///` instead of one `/`).

This is a limitation: for now it **can't** use different install prefixes for the different installed COSMO-POMPA's parts. 

Alors for each part double check to correct propagation of your options. With STELLA:

```
--------------------------------------------------
STELLA Configuration
--------------------------------------------------

Version:                      crclim
Single Precision:             OFF
KSize:                        60
KFlat:                        11
...
Bit-reproducible:             OFF
```

and with the Dycore:

```
=============================================================================
build dycore
=============================================================================
date              :  Tue Oct 24 19:21:15 CEST 2017
...
local mode        :  OFF
Install prefix    :  /users/chopin/install/dycore/cpu/gnu
STELLA directory  :  /users/chopin/install/stella/gnu
```

## Help!

The script's help option (`-h`) provides all the details needed to configure the build:
```
Clone, compile and install COSMO-POMPA. 

WARNING:
- the script clones the repositories in the working directory
- the script clones only what is built (see -g, -d or -p)
- the script deletes the stella and cosmo-pompa in the working directory before doing a clone (if needed)

USAGE: 
build_cosmo.sh -c compiler -t target -o stella_org -q cosmo_org [-g] [-d] [-p] [-h] [-n name] [-s slave] [-b branch] [-f flat] [-l level] [-a branch] [-4] [-v] [-z] [-i prefix] [-x]

-h        Show help

Mandatory arguments:
-c        Compiler (e.g. gnu, cray or pgi)
-t        Target (e.g. cpu or gpu)
-o        The STELLA github repository organization (e.g. MeteoSwiss-APN), if build requested (with -g)
-q        The COSMO-POMPA github repository organization (e.g. C2SM-RCM), if build requested (with -d or -p)

Optional arguments, see default:
-n        The name of the project, default EMPTY
-s        Slave (the machine), default EMPTY
-b        The STELLA branch to checkout (e.g. crclim), default: master
-f        STELLA K-Flat, default 19
-l        STELLA K-Level, default 60
-a        The COSMO-POMPA branch to checkout (e.g. crclim), default: master
-4        Single precision, default: OFF
-v        Verbose mode, default: OFF
-z        Clean builds, default: OFF
-g        Do Stella GNU build, default: OFF
-d        Do CPP Dycore GNU build, default: OFF
-p        Do Cosmo-Pompa build, default: OFF
-i        Install prefix, default: current working directory
-x        Do bit-reproducible build, default: OFF
```
where you should also not mind the `-n` and `-s` options as they're related to Jenkins builds.