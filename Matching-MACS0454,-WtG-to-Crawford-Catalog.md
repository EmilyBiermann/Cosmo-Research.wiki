1. ) I created a subset in the Crawford catalog that only contains objects with a spectroscopic redshift (z==1) and are not stars (star==0). 

2.) I then matched the WtG catalog to this subset with a one arcsecond match and again with a 3 arcsecond match. 

3.) I matched the one arcsecond and 3 arcsecond match catalogs to each other (using sequence number). I made a new catalog of objects that appeared in the 3 arcsecond match but not in the 1 arcsecond match. 

4.) I concatenated the one arcsecond match with the "unmatched" 3 arcsecond match objects. Results in 99% match.

5.) This final catalog is /home/ebiermann/cat/WtG_SpecCrawNoStar_1arc_3arc_match.fits

