### Dependencies for Ubuntu 18.04 and 20.04:

sudo apt-get install -y cmake \
sudo apt-get install -y g++ \
sudo apt-get install -y valgrind \
sudo apt-get install -y mingw-w64 \
sudo update-alternatives --set i686-w64-mingw32-gcc /usr/bin/i686-w64-mingw32-gcc-posix \
sudo update-alternatives --set i686-w64-mingw32-g++ /usr/bin/i686-w64-mingw32-g++-posix \
sudo update-alternatives --set x86_64-w64-mingw32-gcc /usr/bin/x86_64-w64-mingw32-gcc-posix \
sudo update-alternatives --set x86_64-w64-mingw32-g++ /usr/bin/x86_64-w64-mingw32-g++-posix 

### Compilation on Linux:

cmake -DCMAKE_BUILD_TYPE=Release . \
make \
cpack

### Cross-compilation for Windows:

cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=mingw-w64_toolchain.cmake . \
make

### Compilation without GoogleTest:
Set the CMake GOOGLE_TEST flag to FALSE in the ALMOST/CMakeLists.txt file