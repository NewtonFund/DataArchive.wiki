### Science

**0.  Aim to provide (produce?) "publication ready" data?**

  * The idea that every astronomer re-reduces all their data themself before publication is out of date, and probably does not really result in the best quality reductions?  It is unrealistic to expect astronomers to be expert in all fields of multi-wavelength observations?  Some data sets are too large for an individual to reduce on their desktop/laptop these days?
  * Is this our problem though?


**1. Simple search & download data (i.e. science driven search constraints independent of who made the original observation)**
  * _Desired Results_
    * User provides _science driven_ search criteria such as wavelength, seeing, coordinates (galactic? equatorial?)
    * Return all the relevant data in the LT archive as per request
    * Option to search other archives available online
  * _Why is it desirable_
    * LT and non-LT users may not be aware of past observations of the same target in the past and/or with a different telescope/instrument. The aim is the ability to data mine the observations. 
  * _Constraints_:
    * How __truly private__ are our private data?
    * There are only a limited number of search criteria (derived or raw parameters) we can provide. We are limited by what is in the FITS header.
    * A truly 'science driven' constraint would be magnitude limit at given S:N. Is that more or less use in the real world than, for example, search by integration time?

*FITS HEADER*:

Intinisic: Filter, Spectra, Resolution, Seeing, Pointing, Moon Distance, Moon Illumination, Photometricity Parallactic factor, Epoch, Instrument, Telescope, Integration Time, Sky Brightness

Derived: S/N, Magnitudes (PSF, aperture, kron), variable/transient/triggered, Moving Object, Source Density in FOV

**2. Accessing all my own observations from the past semester**
  * _Desired Results_
    * User knows their own TAC proposal ID, username or some other identifier to claim all their own data.
    * Essentially a function of daily operations as opposed to data mining.
  * _Why is it desirable_
    * The primary science goals of the LT include rapid reaction to transient events and monitor variable objects etc. Observations of this nature contain multi-epoch data of the sources and every snapshot would be useful for their scientific investigations. This "one-click search" can very much enhance the user experience.
    * For public users, they can follow one's research work easily to, for example, reproduce results.
  * _Constraints_
    * Could potentially yield huge data quantities?
    * Would a heavy user of LT cause disk-space issue when querying all his/her data?
    * Is there need to fine tune the search. E.g., 'all my data from this date range' rather than 'all my data'?

*FITS HEADER*:

Different IDs, Username


**3a. Accessing my own observations as soon as they available (~1 day)**
  * _Desired Results_
    * User will typically be looking for a specific observation and know proposal ID, target name, observation ID etc. I.e., administrative search criteria rather than science driven.
    * Small data samples, repetitively and promptly running the same query
    * A human-optimised that makes it easy for the observer to quickly understand their programme's progress over a morning cup of coffee.
  * _Why is it desirable_
    * In automated/queue operations users need to keep track of their data to update the observing strategy
  * _Constraints_
    *

**3b. Accessing my own observations as soon as they available (~1 minute)**
  * _Desired Results_
    * User will typically be looking for a specific observation and know proposal ID, target name, observation ID etc. I.e., administrative search criteria rather than science driven.
    * Small data samples, repetitively and promptly running the same query
    * An condensed data exchange format that can efficiently be run rapidly, many times and is parse-able by human or software process.
  * _Why is it desirable_
    * For time domain science users might need to update observations intra-night, in real time.
  * _Constraints_
    *

*FITS HEADER*:

Different IDs

**4. Can you give me all the photometry for the objects in this field of view?**
  * _Desired Results_
    * Minimum search criteria are coordinates and cone radius. Probably also offer constraints such as filter bands, magnitude limits etc.
    * A catalogue with average and stacked magnitude in different magnitude systems (psf, kron, aperature)
  * _Why is it desirable_
    * For a single epoch data, it can be compared against other catalogues to understand the instrumental errors without accurate standards (related to 6.)
    * For multi-epoch data, more precise calibration based on environmental effects (e.g. temperature, rotation angle) can be factored in. It can also be used to generate light curves for the entire field easily (related to 5.)
  * _Constraints_
    * Computationally expensive
    * Disk space for extra catalogues
    * Extend definition from "photometry" to "objects with any form of derived data product". E.g., reduced spectra?
    * Rapidly becomes complicated (technically and in presentation design) the more heterogeneous the data.
    * Need not just the actual results but some sort of data integrity/quality assessment too
    * Is this use case better served by exposing a VO interface to third part tools rather than reinventing the wheel?

*FITS HEADER*:

Position, Magnitude (PSF, aperture, Kron), Epoch, Filter

**5. Can I have a light curve please?**
  * _Desired Results_
    * Returning light curve(s) of the queried source(s) including error bars
    * option of basic straight line, sine function, low order polynomial fits available
  * _Why is it desirable_
    * LT observes a lot of varibility objects, this function can aid users in planning their observations. Especially if the plots can be provided immediately after the observation, and photometry in the entire field of view are provided, false signals due to the instrumental effects can be identified much more quickly and easily.
    * Rapid publication/dissemination is becoming more important - e.g ATEL etc - in transient astronomy, both to claim discovery and to trigger other observations. 
  * _Constraints_
    * Resources for deriving photometry for every object in the field of view
    * Disk space for extra sets of images
    * Computationally expensive (related to 4.)
    * As written, this use case is specifically about plotting flux vs. time.  Is it a general example of plotting two quantities against each other derived from the data archive (e.g. mag vs MJD, airmass vs seeing, redshift vs colour"?) 
    * Is this use case better served by exposing a VO interface to third part tools rather than reinventing the wheel?

*FITS HEADER*:

IDs, Positions, Magnitude (PSF, Aperture, Kron, Epoch), Magnitude Uncertainties, Filter, Polynomial Fit, Period, Other flags


**6. Find matching standard observations to science data**
  * _Desired Results_
    * Returning standard observations. Having the option to select the matching criteria:
      a. being taken as part of same 'set' of observations, for some definition of 'set'
      b. being taken as close in time
      c. being taken in similar conditions
    * 'Standard' may mean arcs, flats, etc or on-sky targets such as spectrophtometric standard stars. 
  * _Why is it desirable_
    * More precise flux calibration requires more/better calibration data
  * _Constraints_
    * A lot of environmental conditions have to be logged for c
    * Is there any way for the archive know what constitutes a useful 'standard' as opposed to any random observation?

*FITS HEADER*:

Different IDs, Username


**7. Can I have the associated calibration files used to reduce data?**
  * _Desired Results_
    * Return all the related calibration files that went into the reduction
  * _Why is it desirable_
    * Most of the time users reduce their data with more computationally expensive data reduction pipeline to produce higher quality science products
  * _Constraints_
    * Disk space
    * Archive, and presumably thus FITS headers, needs to hold detailed processing history, not just result.

*FITS HEADER*:

Different IDs

**8. Can you re-reduce this data for me using these calibration files?**
  * _Desired Results_
    * Return re-processed data
  * _Why is it desirable_
    * Users can quickly check the results by using different combinations of calibration files
  * _Constraints_
    * Blurs the line between repository and data handling. Creates a more integrated infrastructure.
    * Computationally expensive
    * Disk space
    * Memory usage

*FITS HEADER*:

Different IDs

**9. Can I refine my search on the returned subset without having to do the whole search again?**
  * _Desired Results_
    * Return a subset based on the previous search
  * _Why is it desirable_
    * It can perform search in a table much reduced in size so the operation would be much faster
  * _Constraints_
    * How long are we going to store these temporary tables? just for the browsing session? 1 day?
    * Careful! The above statement about storing temporary tables assumes an implementation method. For example, 'refining' a search may purely be a client side display operation, restricting which results are rendered. It could be completely independent of the archive itself.

**10. Can you provide an interactive image preview?**
  * _Desired Results_
    * A web-based platform to perform basic image processing to aid the preview process, including adjustments to the brightness, contrast, binning, producing false colour image if available.
  * _Why is it desirable_
    * Some features cannot be seen simultaneously because of the limited dynamic range in a typical contrast setting.
  * _Constraints_
    * "Re-inventing" exisiting technology (e.g. Aladin Lite)


**11. Who has also observed the same parts of the sky/objects as me? Can I have their data?**
  * _Desired Results_
    * A huge tarball of public data. If the PIs authorise, also the private data.
  * _Why is it desirable_
    * Multi epoch data can be very useful to the study of variability objects
  * _Constraints_
    * How __truly private__ the private data are?
    * Can PIs authorise other users to use their data without contacting LT staff?

**12. Relate scheduling & archiving**
  > Merge Phase 2 with the science archive? For example, when you enter an object, would it be useful if the system shows when the object (or the nearest source) was observed in the past. (0-5, 0: No, it’s confusing, 5: Yes, it will help me plan the observation, Comment:)
  * _Desired Results_
    * When scheduling for observation, a tab will list all the related previous observations with critical information: time, magnitude/flux, spectral information etc. (related to 10.)
  * _Why is it desirable_
    * It can aid scheduling, especially for scheduling fixed group variability objects.
  * _Constraints_
    * Housing everything in a giant database
    * Or links between different databases
    * Does the search need to be asynchronous?

*FITS HEADER*:

Positions, Magnitues (PSF, Aperture, Kron), Epoch, Phase, Filter, Proper Motions, External Database IDs (e.g. SDSS)


**13. Can you automatically provide the ID and separation to the nearest galaxy and a redshift if available?**
>  related to 12.
  * _Desired Results_
    * On completion of an observation or search the ID and distance of the target from the nearest galaxy within an arbitrary separation is also returned together with a redshift (if available).
  * _Why is it desirable_
    * Provide a warning of potential host galaxy contamination of a target object and is useful in SN classification to establish potential host galaxy and hence target redshift. 
  * _Constraints_
    * Requires automated query and access to online astronomy databases such as NED/SIMBAD.


*FITS HEADER*:

External Database IDs (e.g. SDSS)


**14. Can I submit an automated search by e-mail or other mechanisms?**
  * _Desired Results_
    * Notified of the search results by e-mail when it is ready for download (if anything is found).
  * _Why is it desirable_
    * To allow easy scheduled automated search of the database 
  * _Constraints_
    * How to prevent spam queries?
    * Email query sounds very old fashioned!
    * A better method may be by direct query of the database.

**15. Query database by phase**
  * _Desired Results_
    * As well as specifying my object coordinates, I also supply a target ephemeris (T0, period)
    * The search returns a list of the observations ordered by phase
    * A plot of phase coverage is also very useful
  * _Why is it desirable_
    * I am engaged in a long/medium term monitoring programme of a periodically varying object. I aim to obtain complete phase coverage. I am looking for gaps in the existing coverage which I will then seek to fill with future observations
    * I am only interested in data taken over a certain phase range. For example, eclipsing object. I am only interested in observations of the actual eclipse
  * _Constraints_
    * Timestamps will need to be converted to Heliocentric or Barycentric Julian Dates.


**16. I want all the spectra of FGK stars that has a resolution R > 5000 in the range of 390-400 nm, S/N > 50**
  * _Desired Results_
    * Instead of coordinate/name search, I am only supplying intrinsic parameters of the object and the observation quality/conditions
    * If there is no match, prompt users the highest S/N and resolution spectra available in the database
  * _Why is it desirable_
    * Calcium H/K lines are good indicator of stellar age, but spectral monitoring programmes are rare
    * Stellar age of isolated stars are difficult to measure, any new data will be valuable, especially those can be associated with moving groups/clusters
  * _Constraints_
    * Need to have the spectra classified
    * Need to have S/N measured

*FITS HEADER*:

Spectral Classification, Confidence Level, Resolution, Wavelength range


### Management/Operational

**1. I've forgotten my password**
  * _Desired Results_
    * Users can reset their passwords by entering valid e-mail addresses
  * _Why is it desirable_
    * It is very common for users to forget their passwords
  * _Constraints_
    * If users forget which e-mail addresses they used it will require manual reset by LT support Astronomer

**2. Can I get my data in a VO format?**
  * _Desired Results_
    * LT data can be accessed with a VO interface (e.g. Aladin)
  * _Why is it desirable_
    * It is one of the most popular tools to unify Astronomical archive standard
  * _Constraints_
    * VO compliant

**3. Can I automatically download new data when it arrives?**
> automatically?
  * _Desired Results_
    * Automated email sent to PIs when new data is available
    * As an option to opt in
  * _Why is it desirable_
    * Efficient
  * _Constraints_
    * Can users opt-in and -out themselves without SA intervention?

**4. Raw data available immediately on completion of an observation?**
  * _Desired Results_
    * Automated email sent to PIs when new data is available
  * _Why is it desirable_
    * Time sensitive data can be analysed immediately
  * _Constraints_
    * 

**5. Will the URL of my data stay the same forever so I can download forever without doing a new query?**
  * _Desired Results_
    * URL will stay semi-permanently (e.g. 30 days/disk is 80% full)
    * If the temporary storage already has the desired compressed files, return the URL directly without querying the database
  * _Why is it desirable_
    * Recurring users will not be producing a lot of identical temporary data
  * _Constraints_
    * Users have to keep a record of the URL (not if the second desired result is achievable)

**6. How can I be notified when new data is available?**
  * _Desired Results_
    * Users can be notified by (a) e-mail (b) a computer-readable format (?) (c) a means of instant messaging
    * As an option to opt-in/out
  * _Why is it desirable_
    * For notification of large groups. For example schools and outreach where the completion of an observation could be notified via social media platform(s) (e.g. Twitter).
  * _Constraints_
    * How many ways of communication do we provide?
    * Personal data stored.

**7. When will this proprietary data become public? Can you alert me when it does? Conversely, can I keep the data private for longer than 1 year? **
  * _Desired Results_
    * Users can be notified by (a) e-mail (b) a computer-readable format (?) (c) a means of instant messaging
    * As an option to opt-in (1 month, 1 week, 1 day, now etc.)
  * _Why is it desirable_
    * It may generate more science output when more data are shared.
  * _Constraints_
    * Will the management become chaotic?
    * Can people change their mind?

**8. How can I share my proprietary data with my collaborators?**
  * _Desired Results_
    * A long life URL for large collaborations
  * _Why is it desirable_
    * reduce total volume of temporary file creation on site
  * _Constraints_
    * increased load of medium/long term file storage

**9. How much time has each time allocation committee used in the past 6 months?**
  > Don't forget that some instruments can generate multiple sets of data in parallel. e.g. instruments with dichroic can collect multiple sets of data at the same time.  
  * _Desired Results_
    * Simple way to tally the hours allocated as functions of many different variables
  * _Why is it desirable_
    * Easier to audit telescope/data usage
  * _Constraints_
    * How __truly private__ are our private data?

**10. Can I make my data "truly private" so people can't find out what I have been observing?**
  * _Desired Results_
    * PIs name and proposals ID will not appear on the Quicklook/Recent data page (assuming a similar webpage to the current LT webpage)
  * _Why is it desirable_
    * For campaigns under embargo, the working groups may not wish to have any information shown publicly (e.g. gravitational wave optical counter-part searching)
  * _Constraints_
    * More managerial decision?

**11. Can you make me a histogram of the seeing in all the data taken in May when the temperature was 10 deg C**
  > More generally this can be interpreted as producing histograms of 1d datasets extracted from the archive?
  > Is this data from FITS headers?  Or object catalogues?  Or derived "in real time achieve query" from the data?
  * _Desired Results_
    * Providing web tools for data visualisation
    * Access to both science and engineering database
  * _Why is it desirable_
    * For engineering
  * _Constraints_
    * How much do we want to overlap engineering and science data?

**12. What information can I have about other users' proprietary data?**
  * _Desired Results_
    * Nothing will be disclosed by default (?)
  * _Why is it desirable_
    * Users may not want to disclose any data information until they have the results published
  * _Constraints_
    * Is this an option?
    * Does it make the data product retrieval more difficult and/or less user friendly?

**13. Can I create a single tarball/zip with all/some the results from different proposals?**
  * _Desired Results_
    * The search allows me to search for data for all proposals for which I am PI and COI.
  * _Why is it desirable_
    * Avoids multiple similar/identical searches from different users. 
  * _Constraints_
    * Slow down search speed(?)
    * Storing extra information (not sensitive or personal info)

**14. How is the data structured after unpacking a tarball/zip?**
  > Can I limit the maximum number of matches/data size of tarball?
  > What is the directory structure?
  > Can I specify data format? (FITS files, text, CSV)
  * _Desired Results_
    * The unpacked data is automatically placed into a destination directory structure which reflects the functional differences. For example, to separate observations from calibrations and standards.
    * The format of the data can be specified as the FITS observation or just the numerical data.  
  * _Why is it desirable_
    * Avoids manually re-organising files that are the results of a search.
  * _Constraints_
    * Requires a predefined output structure which may not match users preference.

**15. Can I receive an e-mail notification when a query finishes?**
  * _Desired Results_
    * Users can submit a query and then close the browser
    * Users can have a record of the ULR(s) in their mail box
  * _Why is it desirable_
    * Users do not need to sit and wait
    * Users can see the progress of query
    * Users can keep a record of the link
  * _Constraints_
    * Need to collect personal information (e-mail)

**16. Can I find the pointing/tracking accuracy as functions of time, moon distance, source density on autoguider, seeing, temperature, rotation angle ......?**
  * _Desired Results_
    * Simple queries interface such that users do not need to know which N tables they need to query from
  * _Why is it desirable_
    * Diagnosis of correlations/sources of errors on the pointing/tracking
  * _Constraints_
    * Are there separate science and engineering databases?

**17. Require users to register to use the archive. Provide a limited service (e.g. max 10 files, tarball removed in 1 hour, 1-minute search timeout) to unregistered users?**
  * _Desired Results_
    * Users need to register before using the database
    * Human verification in registration
  * _Why is it desirable_
    * Reduce spam
    * More efficient use of temporary storage space
    * Both users and administrators can keep track of the searches easily
  * _Constraints_
    * Personal data storage

**18. How scalable is the archive system?**
  * _Desired Results_
    * Ideally the system does not suffer any performance loss
    * Realistically the system performance drops linearly or sub-linearly
    * An efficient architecture, rather than compensating with more hardware with higher specifications
  * _Why is it desirable_
    * New generation of telescopes will produce larger data files (and in some cases at higher rates)
    * A scalable system is essential to both management and carrying out science with the archive
    * Expect O(10^6) science and calibration (including different reduction levels) files per year from one telescope
    * Expect O(10)TB of files per year from one telescope
  * _Constraints_
    * Will it lead to significant overhead during data ingestion?

**19. How flexible is the archive system?**
  * _Desired Results_
    * The system can accept any data format (with simple modifications)
    * Efficient relational or non-relational search
    * Easy to deploy
  * _Why is it desirable_
    * Require few person-hours to manage the system
    * Adaptable to instrument/file format changes on supporting telescopes
    * Adaptable to adding new telescope data 
  * _Constraints_
    * Will other telescope facilities use our design, are we considering to become a data centre?

**20. Is it VO compatible?**
  * _Desired Results_
    * Yes, both methods and formats should be VO compatible
  * _Why is it desirable_
    * Allows joint queries of databases distributed around the world
  * _Constraints_
    * Do people really use VO to check our data?
    * Does it significantly increase the development time for little gain?

**21. Can users search the database via command line/ULR directly?**
  * _Desired Results_
    * e.g. https://github.com/astropy/astroquery/blob/master/docs/eso/eso.rst
  * _Why is it desirable_
    * Users can embed searches in their scripts
  * _Constraints_
    * Security issue?
    * User account registration required?

**22. Is the database/entire system readily mirror-able/cloud-able?**
  * _Desired Results_
    * They are optional
  * _Why is it desirable_
    * More reliable system, closer to a fail-safe system
    * Lower cost in staffing (depends on which part of the world the database is maintained) and infrastructure
  * _Constraints_
    * Higher cost in subscriptions
    * Does it raise a data ownership/privacy problem?

**23. Virtualise the database or even the system**
  * _Desired Results_
    * Database runs in a container
    * The archive system is designed alongside a VM with all dependencies
  * _Why is it desirable_
    * System soft+hardware changes have no impact on the running system
    * Easy to test system changes
  * _Constraints_
    * Stability problem?
    * Recovery problem?
    * Performance hit?
