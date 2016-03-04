## Metadata

All image metadata (author, shooting time, title and tags) is extracted from image IPTC and Exif data and is backed up by database for fast filtering and sorting. IPTC data is preferred over Exif data. The following data is extracted:

* Shooting time: IPTC(2,55) plus IPTC(2,60), otherwise Exif.DateTimeOriginal
* Tags: IPTC(2,25)