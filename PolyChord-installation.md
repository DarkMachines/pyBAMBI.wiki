- You need to install gfortran. On ubuntu
```bash
sudo apt-get install gfortran
```
- PolyChord can be installed thus:

```bash
git clone https://github.com/PolyChord/PolyChordLite PolyChord
cd PolyChord
make MPI= pypolychord
python setup.py install --user


cd
python -c 'import pypolychord'
```

You may need to adjust the compilers in `Makefile_gnu`. If in doubt, run `make veryclean` to restart. 

To compile with MPI on linux:
```bash
make veryclean
make pypolychord
CC=mpicc CXX=mpicxx setup.py install --user
```
