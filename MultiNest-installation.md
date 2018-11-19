NB:

- an official MultiNest repository from @farhanferoz will be on github later this week.
- PyMultiNest has a [two issues](https://github.com/JohannesBuchner/PyMultiNest/pull/119):
   1. import conflict with pypolychord
   2. dumper issue
- Once these are resolved, one should switch to Johannes Buchner's [PyMultiNest](https://github.com/JohannesBuchner/PyMultiNest.git)
- You need to install gfortran, lapack and blas libraries. On Ubuntu:

```bash
sudo apt-get install gfortran liblapack3 libblas3 
```

You can install MultiNest with the following commands:

```bash   
git clone https://github.com/JohannesBuchner/MultiNest
cd MultiNest/build
cmake ..
make
cd ../../
export LD_LIBRARY_PATH=$PWD/MultiNest/lib:${LD_LIBRARY_PATH}
git clone https://github.com/williamjameshandley/PyMultiNest.git
cd PyMultiNest
python setup.py install --user
cd 
python -c 'import pymultinest'
```
You should also put the equivalent LD_LIBRARY_PATH adjustment into your .bashrc or equivalent
