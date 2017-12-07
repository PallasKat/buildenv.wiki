# COSMO compilation and installation

The process has been simplified through the usage of only one script. The script is available in the `buildenv` repository at the `PallasKat` organization. 

## Quick start

This guide lists the commands to build COSMO-POMPA in the most straightforward manner. First change to your desired working directory and export its location:

```
export WORK_DIR=$(pwd)
```

Then clone `buildenv` by executing the following commands:

```
git clone git@github.com:PallasKat/buildenv.git
cd buildenv
git checkout crclim
cd $WORK_DIR
```

and the script `build_cosmo.sh` is available. If you get an error while cloning, please have a look at the [cloning errors section](###Cloning-errors) below.

**WARNING:** you can use the script to build the **crclim** whole chain but before running it, please note that
- :warning:  the script **deletes** the `stella` and `cosmo-pompa` directories in the current working directory (i.e. `$WORK_DIR`) before doing any clone operation
- :warning:  the script **deletes** the install directories to ensure a clean installation.

```
$WORK_DIR/buildenv/package_builder/build_cosmo.sh -c cray -t cpu -o MeteoSwiss-APN -b crclim -q C2SM-RCM -a crclim -g -d -p
```

and the executable and modules file are available at:

```
$WORK_DIR/cosmo/cpu/cray/
$WORK_DIR/cosmo/cpu/cray/cosmo_cpu_double
$WORK_DIR/cosmo/cpu/cray/modules_fortran_cpu_double.env
```

as it's a double precision CPU build of COSMO.

### Cloning errors
It's possible you get the following error when cloning `buildenv`:
```
Cloning into 'buildenv'...
Warning: Permanently added the RSA host key for IP address '192.xx.xxx.xxx' to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights and the repository exists.
```
which means that you don't have a configured key. There are two solutions to this problem:
1. clone using `https` instead of `ssh`:
```
git clone https://github.com/PallasKat/buildenv.git
```
2. add your key to your github account, this can be done by first [generating a key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) and then by following these [instructions](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

## Explanation on COSMO-POMPA build process

Ths script compiles the whole chain: STELLA, then the CPP Dycore (part of COSMO-POMPA) and finally COSMO. The operations executed by the previous script invocation are:

1. clone STELLA `master` branch from the `MeteoSwiss-APN` organization and then COSMO-POMPA `master` from `C2SM-RCM`

2. compile unsing the `cray` compiler (`-c`, for compiler) and to target the `CPU` architecture (`-t` for target). Then it should compile STELLA (`-g`, for GNU STELLA), the CPP Dycore (`-d`, for Dycore) and finally COSMO (`-p`, for POMPA)

3. the installation directory is the current working directory as a prefix and append the following:
    - `stella/gnu` for the STELLA install directory,
    - `dycore/{target}/gnu` for the Dycore install directory,
    - `cosmo/{target}/{compiler}` for the COSMO install directory

Please note that: 
- when compiling STELLA, the CPU and GPU version of the library is compiled (the target is ignored) 
- the compiler is ignored when compiling STELLA and the CPP Dycore, as only the GNU compiler (for CPU) or the NVCC compiler (for GPU) can be used. 

In other words the compiler choice only applies for COSMO, and the compile target (CPU or GPU) only applies for the CPP Dycore and COSMO.

**Warning:** as stated in the quick start, the user should also note that
- :warning:  the script **deletes** the `stella` and `cosmo-pompa` directories in the current working directory before doing any clone operation,
- :warning:  the script **deletes** the install directories to ensure a clean installation.

These actions are triggered only when building one of the three components (i.e. STELLA, the Dycore and COSMO).

## Configuring the build

It's possible to build only a part of the chain, using a more specific STELLA configuration or other branches. To do so, one can use the following options:

- change the STELLA branch from the default `-b crclim`
- change the STELLA levels from the default k-flat `-f 8` and k-levels `-k 40`. When doing so, remember that this change the STELLA install path to the following (instead of only `stella`):

```
install/prefix/stella_kflat8_klevels40/gnu/
```

- change the Dycore and COSMO-POMPA branch, from the default `-a crclim`
- set an alternative install prefix, e.g. `-i crclim/install` for cosmo.

By default the installation paths are:

```
crclim/install/stella_kflat8_klevels40/gnu/
crclim/install/dycore/cpu/gnu/
crclim/install/cosmo/cpu/cray/
```

- request single precision with `-4`
- request a bit-reproducible build with `-x`

Example:

```
$WORK_DIR/buildenv/package_builder/build_cosmo.sh -c cray -t cpu -o MeteoSwiss-APN -q C2SM-RCM -g -d -p -f 8 -k 40 -b crclim -a crclim -i crclim/install -4 -x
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
  CONFIG FILE (JSON):       N/A
  VERBOSE:                  OFF
  CLEAN:                    ON
  DEBUG:                    OFF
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

Don't mind the `SLAVE` and `PROJECT NAME` options. They are needed for Continuous Integration (Jenkins).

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
build_cosmo.sh -c compiler -t target -o stella_org -q cosmo_org [-g] [-d] [-p] [-h] [-n name] [-s slave] [-b branch] [-f flat] [-l level] [-a branch] [-4] [-v] [-z] [-i prefix] [-x config]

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
-x        Do bit-reproducible build and provide config file, default: OFF
-j        Use the default install path instead of the constructed installation path
-e        Debug build, default: OFF
```
where you should also not mind the `-n` and `-s` options as they're related to Jenkins builds.