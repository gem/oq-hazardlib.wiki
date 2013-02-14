### Pre-requisites
We Assume that you have already:
*  cloned the hazardlib git repository
*  installed a C compiler and linker


### Building the extension
cd into the top-level directory of the hazardlib git repository
<pre>
python setup.py build_ext
</pre>

### Install symlinks (Unix-like systems only...)
<pre>
cd openquake/hazardlib/geo
ln -s ../../../build/lib.*/openquake/hazardlib/geo/*.so .
</pre>

### Run tests
<pre>
nosetests --with-doctest
</pre>
If you do not see a warning message of the form "RuntimeWarning: geodetic speedups are not available", then the you have installed the C extensions correctly.