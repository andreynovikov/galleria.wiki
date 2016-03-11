## Meta data

All image meta data (author, shooting time, title and tags) is extracted from image IPTC and Exif data and is backed up by database for fast filtering and sorting. IPTC data is preferred over Exif data. The following data is extracted:

* Shooting time: IPTC(2,55) plus IPTC(2,60), otherwise Exif(36867), otherwise Exif(36868) 
* Tags: IPTC(2,25)
* Author: IPTC(2,80)
* Description (title): IPTC(2,5)
