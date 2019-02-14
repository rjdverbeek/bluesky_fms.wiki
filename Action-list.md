* Cloned original Bluesky from Hoekstra 14-2-2019
Additions to BlueSky based on version from Remon van den Brandt/René Verbeek:
* Wind model using IRIS library for reading NetCDF files.
* Added LOAD_WIND stack command
* Replaced windsim with windiris within traffic.py
* Added FMS mode plugin
* Small change to route.py to delete wpt data with a single method. This allows for updating this method within the FMS mode plugin
* Added flight logger plugin
* Added run batch plugin
* Updated settings.cfg and test.scn
* Excluded BADA data from Version Control