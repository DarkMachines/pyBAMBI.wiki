MultiNest installation
======================

NB:

- MultiNest will be on github later this week.
- PyMultiNest has a [two issues](https://github.com/JohannesBuchner/PyMultiNest/pull/119):
   1. import conflict with pypolychord
   2. dumper issue
- Once these are resolved, one should switch to Johannes Buchner's [PyMultiNest](https://github.com/JohannesBuchner/PyMultiNest.git)

You can install MultiNest with the following commands:

```bash   
git clone https://github.com/farhanferoz/MultiNest
cd MultiNest/build
cmake ..
make
cd ../../
git clone https://github.com/williamjameshandley/PyMultiNest.git
cd PyMultiNest
python setup.py install --user
cd 
python -c 'import pymultinest'
```
