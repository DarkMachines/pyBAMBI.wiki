- You need to install gfortran. On ubuntu
```bash
sudo apt-get install gfortran
```
- PolyChord can be installed thus:

```bash
git clone https://github.com/PolyChord/PolyChordLite PolyChord
cd PolyChord
make MPI=
python setup.py install --user
cd
python -c 'import pypolychord'
```

You may need to adjust the compilers in `Makefile_gnu`. If in doubt, run `make veryclean` to restart. Remove `MPI=` to compile with MPI, but be warned, the MPI you link to must be the same as the one that you compiled `mpi4py` with, which is typically mpich (e.g. on ubuntu).
