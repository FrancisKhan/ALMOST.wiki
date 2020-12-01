### Continuous integration philosophy

ALMOST makes use of the C++ Google test library in order to follow a **Continuous Integration** approach.
Every time changes are pushed to the master branch, two GitHub Workflows (Linux and Windows), are triggered. For the Linux workflow, the repository gets downloaded, the code is compiled in release mode and the integration tests are run. For Windows, all but the last step are followed. Because ALMOST Windows version is cross-compiled, it is then not possible to run Windows tests on Linux machine.

### Integration tests

Every integration test is created in order to test a specific feature of the code. After the ALMOST has completed the calculation, its output is compared to results coming from analytical benchmarks or reference codes.

The *CPM neutron transport code* has been verified against the analytical benchmarks provided by LANL: [link](https://fas.org/sgp/othergov/doe/lanl/docs1/00460062.pdf) \
The *diffusion code* has been verified against the Monte Carlo code Serpent: [link](http://montecarlo.vtt.fi/) \
The *heat transfer code* has been verified against simple analytical solutions \
The *point kinetic code* has been verified using benchmarks from the following peer-reviewed article: [link](https://www.sciencedirect.com/science/article/pii/S0306454908001886)

The comparisons can be seen in the spreadsheets in the inputs folder of the repository.

### To run all the integration tests on your machine:

ctest -VV (Linux) \
.\test_almost.exe (Windows)
