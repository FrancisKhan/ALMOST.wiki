### Dependencies for Ubuntu 20.04:

sudo apt-get install -y cmake \
sudo apt-get install -y g++ \
sudo apt-get install -y valgrind \
sudo apt-get install -y gnuplot

### Compilation (on Linux):

cmake -DCMAKE_BUILD_TYPE=Release . \
make \
cpack

### Compilation without GoogleTest:
Set the CMake GOOGLE_TEST flag to FALSE in the ALMOST/CMakeLists.txt file