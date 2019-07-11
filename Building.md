SMAM uses [Conan](https://conan.io/) to manage its [dependencies](https://github.com/Phil25/SMAM/blob/master/conanfile.py#L8-L15) and build the project. Recommended installation is through [pip](https://pypi.org/project/pip/): `pip install conan`. More info on installing Conan [on its wiki](https://docs.conan.io/en/latest/installation.html).

> Building SMAM is supported only on Linux. Windows and OSX builds are planned.

# Building
1. Clone the repo and cd to it: `git clone https://github.com/Phil25/SMAM && cd SMAM`
1. Designate a directory for building: `mkdir build && cd build`
1. Install build dependencies and set up CMake using Conan.
    * `conan install .. --build missing`
    * For development and testing, append `-s build_type=Debug`
1. Build the project: `conan build ..`

# Running and testing
From the previously created `build` directory:
* `./bin/smam` to run SMAM.
* `./bin/tests` to run unit tests (only in `Debug` build).
* `../test/alltest.sh . ./bin/smam` to run integration tests (should be in `Debug` build)