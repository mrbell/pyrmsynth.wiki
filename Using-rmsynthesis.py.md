The `rmsynthesis.py` software, for the moment, works on sets of FITS files.  Each FITS file contains images from a single sub-band (or some other subset of the observed frequencies). Simply put all FITS files in a single directory and the software will read them all in, stack them into a single data cube, and perform RM synthesis along each line of sight. If frequency weights should be included, you have to provide a text file that gives a weight to be applied to each frequency. The name of this file MUST be "weight.txt".

The software reads in a parameter file.  An example can be found in the file `rmsynth.par`.  Copy this file elsewhere and edit to your heart's content.  All of the parameters listed in the sample file must be included.  A description of the various options is included in the comments in the .par file. 

In addition to the parameter file, there are a couple of options that you can set when running the code.  Type `rmsynthesis.py -h` if you need help.  Right now, the options are

Code:

    >rmsynthesis.py -h
    Usage: python rmsynthesis.py <input parameter file>
    
    Options:
      --version        show program's version number and exit
      -h, --help       show this help message and exit
      -p, --plot_rmsf  Plot the RMSF as soon as it is computed.
      -V, --stokes_v   Produce a Stokes V cube after reading the fits files.
      -s, --separate_stokes
                       Indicate that the Stokes Q and U input images are stored in separate FITS files.
      -f, --freq_last  Indicate that NAXIS4 is the frequency axis.
      -r, --rest_freq  Indicate that the frequency for an image is given in the RESTFREQ header keyword.
  
Individual Stokes Q and U files can be processed using the -s option.  Create two subdirectories in the input_dir directory listed in the parameter set file.  These will contain the stokes q and u fits files.  The subdirectories MUST be named 'stokes_q' and 'stokes_u'.  Move the individual stokes image files into their respective subdirectories. Then run the software with the -s option to indicate that the stokes images are provided separately.

The -f option indicates that AXIS4 is the frequency axis (check the FITS header).  Sometimes it is given in AXIS3, depending on how the FITS file was written. 

The -r option indicates that the reference frequency for the file is stored in the 'RESTFREQ' header keyword rather than in the CRVAL4 (or 3) keyword (and CRVAL3 or 4 contain velocities).  This is probably not useful for many people.  Only use this if each FITS file contains a single frequency, and the reference frequency is listed in the 'RESTFREQ' keyword.  Note that even if each FITS file contains only one frequency, the file must always have 4 axes (the FREQ and STOKES axes can be of length 1).