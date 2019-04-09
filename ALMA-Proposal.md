## MACS0454-03.W-C-RC.cat  

Matched with Crawford (spec only, no stars),  
**match catalog** = WtG_SpecCrawNoStar_1arc_3arc_match.fits  
**99% Match**

Histogram of spectroscopic redshift:  
mean = 0.51  
stdev = 0.28  

![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/SpecZhist_MACS0454_13match.png)

Clipped Histogram, 0.48 < z < 0.62  
mean = 0.54  
stdev = 0.029  
Cluster Redshift (by eye): 0.524 <= z <= 0.552  

![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/SpecZhist_MACS0454_13match_clippedOnCluster.png)

Color Mag Plot:  
B mag key: MAG_APER1_SUBARU-10_2-1-W-J-B (529)  
V mag key: MAG_APER1_SUBARU-10_2-1-W-J-V (557)  
I mag key: MAG_ISO-SUBARU-10_2-1-W-S-I+ (617)

Unzoomed plot:  
![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/BVvsI_MACS0454_13match.png)

Zoomed plot:  
![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/BVvsI_zoom_MACS0454_13match.png)

## MACS0454-03_typed.cat  
Used subset of this cat:  
sat_type ==0  
star_type == 0  
questionmag == 0  

Matched with Crawford (spec only, no stars),  
**match catalog** = /home/ebiermann/cat/MACS0454-3_typed/WtGMACS0454-03typed-000cut_SpecCrawNoStar_13match.fits  
**89% Match**  

Histogram of spectroscopic redshift:  
mean = 0.54  
stdev = 0.27  

![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/MACS0454-03_typed/SpecZhist_MACS0454-type-000cut_13match.png)  

Clipped Histogram, 0.48 < z < 0.62  
mean = 0.54  
stdev = 0.029  
Cluster Redshift (by eye): 0.525 <= z <= 0.553  

![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/MACS0454-03_typed/SpecZhist_MACS0454-type-000cut_13match_clippedOnCluster.png)

Color Mag Plot:  
B mag key: MAG_APER1_SUBARU-conv-W-J-B (604)  
V mag key: MAG_APER1_SUBARU-conv-W-J-V (624)  
I mag key: MAG_ISO-SUBARU-conv-W-S-I+ (676)

Unzoomed plot:  
![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/MACS0454-03_typed/BVvsI_MACS0454-type-000cut_13match.png)

Zoomed plot:  
![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/MACS0454-03_typed/BVvsI_zoom_MACS0454-type-000cut_13match.png)

## Region of Interest

**Selected Galaxies (star forming region):**  
![](https://github.com/EmilyBiermann/Cosmo-Research/blob/master/figures/ALMA/MACS0454-03_typed/BVvsI_selection.png)

**Selection Catalogs:**  

WtG = Weighing the Giants (MACS0454-03_typed.cat)  
Crawford = catalog used to obtain specZs, https://www.salt.ac.za/~crawford/wltv/catalogs/

***

WtGMACS0454cut-SpecCraw_Selection.fits  

--> All columns from WtG and Crawford. WtG column are first, Crawford starts at column 717 (ID) 

***

WtG-Craw_Selection_requestedColumns.fits  

--> Requested (RA, DEC, Magnitudes, Redshift) from both WtG and Crawford. Crawford starts at column 113 (ID)  

_Description of Columns (key name, column number, description):_  

WtG:  
SeqNr (1) to match with other WtG catalogs  
ALPHA_J200 (2) RA  
DELTA_J200 (3) DEC  
MAG/MAGERR (4-112) Magnitudes and Errors  

Crawford:  
ID (113) ID in WIYN catalog  
SURVEY (114) object name  
see catalog (117-188) Magnitudes, see [Crawford Keys](https://www.salt.ac.za/~crawford/wltv/catalogs/format.master)  
Z (189) Spectroscopic Redshift  