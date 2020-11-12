# IBTrACS

Best track data is downloaded from [IBTrACS](https://www.ncdc.noaa.gov/ibtracs/) with data available [here](https://www.ncei.noaa.gov/data/international-best-track-archive-for-climate-stewardship-ibtracs/) and technical documentation available [here](https://www.ncdc.noaa.gov/ibtracs/pdf/IBTrACS_version4_Technical_Details.pdf).

---

## Why IBTrACS?

Best track data is useful for determining an initial guess for the TC tracker on forecast data. It is also neccessary for error diagnostics, such as direct positional error. 

IBTrACS provides best track data which has been combined from a number of TC prediction centres. 

---

## Data used

The data used from the IBTrACS website is:
* **lat/lon:** the position of the storm averaged over the best guess from a number of contributors.
* **press/wind wmo:** winds and minimum weather are taken from the WMO agency responsible for reporting that particular storm.
* **Version:** The latest version of data is automatically downloaded. * Deletion of old data not yet implemented.*
* When times are requested between IBTrACS output time, linear interpolation is used. 