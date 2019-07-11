SMAM uses [Conan](https://conan.io/) to manage its [dependencies](https://github.com/Phil25/SMAM/blob/master/conanfile.py#L8-L15) and build the project. Recommended Conan installation is through pip: `pip install conan`. More info on installing Conan [on its wiki](https://docs.conan.io/en/latest/installation.html).

# Table of contents
* [Building](#building-)
* [Running and testing](#running-and-testing-)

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