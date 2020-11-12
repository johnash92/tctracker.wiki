# Welcome to the TC Tracker wiki!

Note that this is currently a work in progress. The aim is to provide a program which can track TC(s) in given .pp or .nc files. There will be a number of options of tracking methods available with customisable parameters. 

---

## Current priorities

Currently, the aim is to use the pressure centroid method to get a program running for a single TC. The following will be implemented:
* Scraper to get best track data from IBTrACS
* Pressure centroid given the sea level pressure file, storm name and storm year. Only one TC will be tracked.
* Functions to return max wind speed and min SLP
* Further methods (PV centroid, max tangential wind, max circulation, min SLP, max vort and others).
* Error diagnostics
* Ability to locate TCs when not given a starting position retrieved from best track (i.e. real time).
* Ability to track multiple TCs
* Examples of TC Tracker implementation.
* Automatic analysis of some IBTrACS data.

---

This wiki page will be sporadically updated as program is developed. Hopefully, in a few months, everything will be tidied up and shared with people who will use it.