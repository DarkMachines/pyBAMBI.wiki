NB:

- You need to install gcc, lapack and openblas libraries. On Ubuntu:

```bash
sudo apt-get install gfortran liblapack3 libblas3 
```

You can install MultiNest with the following commands:

```bash   
git clone https://github.com/williamjameshandley/MultiNest MultiNest_repo
cp -r MultiNest_repo/MultiNest_v3.11_CMake/multinest MultiNest
mkdir MultiNest/build
cd MultiNest/build
cmake ..
make
cd ../../
export LD_LIBRARY_PATH=$PWD/MultiNest/lib:${LD_LIBRARY_PATH}
git clone https://github.com/JohannesBuchner/PyMultiNest.git
cd PyMultiNest
python setup.py install --user


cd 
python -c 'import pymultinest'
```
You should also put the equivalent LD_LIBRARY_PATH adjustment into your .bashrc or equivalent
