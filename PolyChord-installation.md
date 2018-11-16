PolyChord installation
======================


```bash
git clone https://github.com/PolyChord/PolyChordLite
cd PolyChordLite
make MPI=
python setup.py install --user
cd
python -c 'import pypolychord'
```

You may need to adjust the compilers in `Makefile_gnu`. If in doubt, run `make veryclean` to restart. Remove `MPI=` to compile with MPI, but be warned, the MPI you link to must be the same as the one that you compiled `mpi4py` with.
