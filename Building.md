# Table of contents
* [Build dependencies](#build-dependencies-)
* [Building](#building-)
* [Running and testing](#running-and-testing-)

# Build dependencies [^](#table-of-contents)
SMAM doesn't pull its dependencies automatically, you need the following installed to compile SMAM:
* `g++-8` and `gcc-8` (C++17 Filesystem library)
* [libcurl](https://curl.haxx.se/libcurl/)
* [libxml++](http://libxmlplusplus.sourceforge.net/) (preferably version 3.0+)
* [jsoncpp](https://github.com/open-source-parsers/jsoncpp)
* [Boost.Program\_options](https://www.boost.org/doc/libs/release/doc/html/program_options.html)
* [libzip](https://libzip.org/)
* Package names for Ubuntu are available in `.travis.yml` file.

# Building [^](#table-of-contents)
1. Clone the repo and cd to it: `git clone https://github.com/Phil25/SMAM && cd SMAM`
1. Designate a directory for building: `mkdir build && cd build`
1. Setup CMake providing `Debug` or `Release` as `CMAKE_BUILD_TYPE`:
    * `cmake -DCMAKE_BUILD_TYPE=Debug ..` (required for automated tests)
    * `cmake -DCMAKE_BUILD_TYPE=Release ..`
1. Build the project: `cmake --build .

# Running and testing [^](#table-of-contents)
From the previously created `build` directory:
* Execute `./bin/smam` to run SMAM.
* Execute `./bin/tests` to run tests (only in `Debug` build).
* Call `../test/alltest.sh . ./bin/smam` to run execution tests (should be in `Debug` build)