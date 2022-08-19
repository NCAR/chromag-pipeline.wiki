### Libraries

The libraries used in the pipeline handle basic needs in the software. For example, the pipeline needs to be able to handle FITS files, query for values that vary over the the lifetime of the instrument, query for ephemeris data, and update/query the database.


### Pipeline code

The pipeline code is the core ChroMag specific code that handles the data flow through the steps of the pipeline.


### Entry points

Entry points are ways to call the pipeline code to perform different actions, for example:

- end-of-day processing
- near real-time processing
- reprocessing

![chromag-architecture](https://user-images.githubusercontent.com/713524/185712546-f4d8c4e5-2d55-44b6-ba35-d27ecb934407.png)
s