# What is the project?
Open System API Plus is an Open Source project that provides a C++ API to access system services.

# What is it for?
The API is intended to give C++ developers the ability to create multi-platform programs easily by supplying them with an abstraction layer on top of each OS system functions. A Wrapper pattern is implemented in a two step approach where the front-end for C++ client programs is the OSAPI Plus and the invoked OS API (in the pattern) is replaced by the OSAPI C API.

# Difference from the OSAPI and OSAPI Plus projects
The difference between this project and the OSAPI C version is that the C++ version provides easier/natural interfaces to the available services for C++ client programs. The project also provides a multi-configuration support that can be used for (among other things) the parametrization of the system services interfaces.

# Current status
The project moved from the concept to the implementation phase.

# Supported platforms
Despite the fact that the target is multi-platform support, the first (and only for the moment) supported platform is Linux. Other platforms are to be added latter.

# What OSAPI Plus provides?
The project deliverable is a library to support client applications.

This library is dependent on the OSAPI C library for OS interface wrapping.

# How to build it?

After cloning the GIT repository to a local directory (let's use `$HOME/repository/osapi_plus` for the example bellow):
1. Add OSAPI_PLUS_DIR variable to your environment
* Linux

  `OSAPI_PLUS_DIR=$HOME/repository/osapi_plus; export OSAPI_PLUS_DIR`

2. Go to the Release directory
* Linux

  `cd $OSAPI_PLUS_DIR/Release`

3. Execute make command

The resulting library (`libosapi++.so`) is placed in the Release directory. 

# API documentation
The API documentation is still under development and will be placed under the project **docs** folder.

The detailed description for the project is [here](https://jmpcosta.github.io/osapi_plus).

# Supported baselines
The support of different OS types and versions by the library is only limited by what is provided by the OS Wrapper API of the OSAPI (C) library. Check this last one for this information.

The library itself only imposes the requirement of the usage of the C++ Standard which is C++11.

# Build tools

* Linux
1. GCC/Clang supporting C++11 is required (advise is to use the latest available)
2. GNU Make version 4.2.1 or above (older versions may be supported but were not tested)

# License
The project license is the MIT license which means that the project can be used as you wish.
However, your contribution is welcome in order to develop it so that others (and yourself) reap the benefits.



