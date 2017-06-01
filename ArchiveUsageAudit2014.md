This is simply transcribing results from the last time we looked at archive usage from the private, internal LT wiki into this wiki so they are equally visible to ARI and NARIT.

There is an ancient script in
  `telescope:/etc/cron.weekly/audit_archive_usage.csh`
which once a week attempts to extract some sort of useful information from the query directories in `telescope:/data/archive/scratch`. It was a way of trying to preserve some of the useful information from those search logs before the weekly purge. How much use they will really be I can cannot say. You will need to read `telescope:/etc/cron.weekly/audit_archive_usage.csh` to figure out what data are being extracted and if they are useful.

The following are the sorts of things that can be extracted. These are from the logging script running just for a couple of months between 2014-05-22 and 2014-07-25. We now have three years of data waiting to be looked at.

### Search by name:
Gets more use than I had expect. 
* 518 searches for 171 different target names
* 80 were OGLE/MOA microlens events and I know Yiannis recent reprocessed a large sample of historical data.
* ~36 look like SNe
* ~6 are Messier objects, moon etc
* ~15 NGC names

### Name to RA,dec resolver:
Gets very much more use than I had expected. 
* 73 searches for 34 different target names
* ~3 were OGLE/MOA microlens events
* ~10 look like SNe
* ~6 are Messier objects, moon etc. Look possible to be non-research use
* ~10 NGC names

In those two months we have 1409 searches
* 518 (37%) searched by name
* 73 (5%) used the name resolver
* 161 (11%) searched by RA,dec
* 0 searched by gal l,b
* 1 specified an exposure time constraint
* 2 specified an seeing constraint
* 1 specified an airmass constraint
* 197 (14%) specified the instrument (123 RATCam, 32 Ringo, 3 SupIRCam, 2 Meaburn, 8 Rise, 7 Frodo, 22 IO:O, 0 IO:I, 0 Thor)
* 1 specified spectral-like search criteria
* 933 (66%) specified TAG, USERID, PROPID or PROGID

Number of FITS files retuned by searches
* 292 (21%) returned none
* 215 (15%) returned 1 - 99 files
* 45 (3%) returned < 10 files which are presumable people after specific individual files
* 170 (12%) returned 100 files which is the web form default "max files"
* 268 (19%) returned 100 or more
* 5 returned 5000 or more individual FITS files

Downloads
* Only 7 users looked at a JPG version online. (1 public, 6 proprietary data)
* 66 searches resulted in at least one FITS download (5 public, 61 proprietary data)
* Total of 304 individual FITS files downloaded between those 66 searches (22 public, 282 proprietary data)
* An error in the audit script means I do not have the correct numbers for how often people used the tarball creator but from previous tests the result was around 25% of searches resulted in a tarball of FITS being requested.

Most of these statistics are consistent with the overwhelming majority of searches being observers getting their own data.