### Libraries

The libraries are the building blocks used in the pipeline to handle basic needs in the software. For example, the pipeline needs to be able to handle FITS files, query for values that vary over the the lifetime of the instrument, query for ephemeris data, and update/query the database. The various libraries used in the code are:

- FITS file reading and writing will be handled by AstroPy;
- configuration reading is done by the builtin library configparser;
- querying for values that vary over the lifetime of the instrument is done by my package, epochs;
- ephemeris calculations are done by SunPy;
- logging is done by the builtin logging module;
- information that varies by line will have it's own custom module to handle requests;
- date/time and other calendar handling will be done by builtin modules, the date-util package, and a custom module;
- database handling will be done by the MySQL package; and
- all array manipulations will be done by NumPy.


### Pipeline code

The pipeline code is the core ChroMag specific code that handles the data flow through the steps of the pipeline. The pipeline would contain high-level logic on:

- performing an inventory on the available files;
- constructing flat, dark, and cal files in a form ready to apply to science images;
- performing level 1, level 2, etc. calibration;
- generating reports with the calibrated data and metadata; and
- performing quality and/or GBU checks on the data.

There would be various data structures in the pipeline code representing:

- file objects which could be queried about the various attributes of the particular file;
- a calibration object which could be queried for appropriate dark or flat images, demodulation coefficients, etc.; and
- a run object which could be queried about the attributes of the processing run.


### Entry points

Entry points are ways to call the pipeline code to perform different actions, for example:

- end-of-day processing
- near real-time processing
- reprocessing

![chromag-architecture](https://user-images.githubusercontent.com/713524/187819636-7d01285a-95cc-44a0-acc4-0ec4212dc73a.png)
s