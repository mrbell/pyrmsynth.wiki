Requirements for `pyrmsynth`:

- [Numpy](http://numpy.scipy.org/)
- [Pyfits](http://www.stsci.edu/institute/software_hardware/pyfits)
- [Cython](http://cython.org/)
- [pywcs](http://stsdas.stsci.edu/astrolib/pywcs/)
- GSL C library

## To use `rmsynthesis.py`:

- Download the `pyrmsynth` code from this repository and unpack into whichever location where you would like the application to reside.
- The `rm_tools/grid_tools.pyx` file must be compiled first before the `rmsynthesis.py` script will work.  To do this, from within the `rm_tools` subdirectory, run `python setup.py build_ext --inplace`
- You may need to change the `setup.py` script to indicate the location of your GSL libraries. If this is necessary, simply alter the `lib_gsl_dir` and `include_gsl_dir` variables at the top of the `rm_tools/setup.py` file.

## To install the `rm_tools` package for development

- Download the `pyrmsynth` code from this repository and unpack into a temporary location.
- To compile and install the `rm_tools` package, change to the the `rm_tools` subdirectory, and run `python setup.py install`.
- You will need super user privileges to do this, i.e. you must use sudo. If you do not have such rights, you can install a local copy using `python setup.py install --user` instead.
- You may need to change the `setup.py` script to indicate the location of your GSL libraries. If this is necessary, simply alter the `lib_gsl_dir` and `include_gsl_dir` variables at the top of the `rm_tools/setup.py` file.
- You should now be able to `import rm_tools` from within your python environment (leave the pyrmsynth directory before trying this).
