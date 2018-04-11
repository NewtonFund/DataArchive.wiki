2018-04-11. Also a copy in our internal private wiki. Published here for the NARIT collaboration.

In May 2017 we started saving all archive search logs rather than just pruning out what we thought would be useful. From that date we can therefore look back and derive statistics on all searches performed. The following are some highlights I have pulled out. If anyone has specific questions they want to ask, it may be possible. I still have the logs on disk.

April 2018

355 days, 6593 searches, 19.68 searches per day

These statistics exclude NSO which uses a different query interface.

These do not include the automated daily search we set up for GBOT.

In contrast to previous statistics, these have been filtered down to only those queries that look like someone genuinely trying to extract something from the archive in a deliberate manner. For contrast, over that same 355 day period the search engine was invoked 15775 times. The majority are clearly not real valid query submissions but may have been included in previous statistics.

561 out of 6593 (8.5%) are instances of repeated searches suggesting a user might have a canned query they submit many times. The commonest query is 71 instances of a particular RA,dec. Second commonest is 42 instances of a particular NGC target. Third commonest is 33 instances of a particular SN. Fourth is 25 instances of search on a username. After that they mostly become some particular target with just a few cases of a particular PROPID. The main conclusion though is I see no evidence of anyone having a more complicated specific query set up in a script which they fire off automatically daily. A couple of users have requested that I have provided examples for them, but it seems they have not been used.

7.3% of searches made use of the "sort-by" formatting options.

2.2% of searches asked for the raw data as well as reduced.

----
Frequency with which users requested certain parameters in the results table. I.e., not how often they used a criterion for selection. Just how often they asked for that parameter to appear in the results. Excluded are those parameters that are always returned by default, so you could say that the tiny numbers here just indicate our defaults are good.

By far the most popular parameters are scheduling/admin;  obstype (expose,standard,flat etc), user name, reduction level (0,1,2). Among the more science-driven criteria, only seeing and binning are even marginally significant.

||border=1 width=50%
||'''Parameter''' || '''Per cent of searches'''||
||''Observational'' || ||
||seeing || 1.94||
||airmass || 0.85||
||gal l,b || 0.05||
||mjd || 0.17||
||''Instrumental'' || ||
||instmode || 1.09||
||binning || 1.62||
||Spec resolution || 0.32||
||Spec dispersion || 0.12||
||Spec. range || 0.18||
||''Scheduling'' || ||
||obstype || 3.03||
||redlevel || 4.25||
||tagid || 0.61||
||userid || 3.14||
||groupid || 1.11||
||obsid || 0.71||

----

Frequency of use of search criteria

||border=1 width=50%
||'''Parameter''' || '''Per cent of searches'''||
||''Observational'' || ||
||equ. ra,dec || 52.43||
||gal. l,b || 0.05||
||Object name'^8^' || 32.12||
||seeing || 2.44||
||airmass || 0.20||
||mjd || 0.12||
||date (non-mjd) || 10.77||
||''Instrumental'' || ||
||instrument'^6^' || 47.13||
||filter || 27.71||
||instmode || 1.40||
||binning || 0.71||
||integration || 4.16||
||Spec resolution || 0.00||
||Spec dispersion || 0.09||
||Spec. range || 0.42||
||''Scheduling'' || ||
||obstype'^3^' || 6.10||
||redlevel'^5^' || 4.29||
||tagid'^4^' || 2.14||
||propid || 10.10||
||userid'^2^' || 6.14||
||groupid || 0.49||
||obsid || 0.68||
||public'^7^' || 31.35||
||filename'^1^' || 2.84||

note1: In every single instance but one, the user was simply using filename as a surrogate for date search suggesting that the way we currently present date searches is not good. 'Proper' date searches are 10% and people trying fake date searches from the filename are nearly 3%.

note2: 65 different usernames. 50% of all name based queries were for 10 usernames. 50% of names have only been searched on once or twice.

note3: 60% expose, 32% standard, 6% arc, 2% lamp-flat

note4: 35% JMU, 24% PATT, 13% each of CAT,LTOps & NSO

note5: 69% L1, 31% L2

note 6: 65% IO:O, 13% Ringo, 8% RATCam, 6% SPRAT, 4% IO:I,Frodo,RISE, 1% LOTUS, <1% Meaburn,Supircam,Thor. Those need not add up to 100 because a single query may ask for several instruments.

note 7: This is vastly higher than previous estimates. 32% of searches are people asking for only non-propritary data.

note 8: 2125 searches for 655 different object names. 20 different names account for 27% of name searches. 14% of name searches are NGC. 22% of name searches appear to be Messier. 1% are moon.