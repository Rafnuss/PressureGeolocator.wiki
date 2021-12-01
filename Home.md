# Input data
- User input: all stored in `RawData.xlsx` (row per tracks, column for variable)
- Track data: Folder per tracks, resolution differs, type of data available (light, act, pressure, etc...)
- surface pressure: a single file for all tracks (ERA5)
- geopotential (ERA5)
- DEM -> min/max within 0.25°
- wind data: one file for each flight, but very long to download (ERA5)
- Labels activity: automatically generated in activity, but need refinement in trainset
- labels twilights: automatically generated, but needs refinement in trainset


# Processing the Data
## 1. Read track data
`importPAM.m`


## 2. Activity
`classifyActivityTrainsetRaf.m`
+ Compute stationary period


## 3. Light
`twilightEdit.m`
`twilightEditTrainset.m`
`getElevation.m`

## 4. Pressure
Read pressure outlier from activity files
read era5 data for a single track (full time period)
Loop through the stationary period

## Other
Mask water
Windspeed computation

# Check/Manual editing 
- need to check almost all the steps in "Processing the Data". 
- A key step the iterative process of modifying activity label (both migration activity and pressure cleaning)
- I usually compute the pressure timeserie of the best match of pressure for each stationary period to check that.
- we could do something similar for light, that based on best match of pressure, we can see with twilight seems to be off. The twilight calibration would also need to adaption
- Also plot the combined map of light, pressure and movement. It would be so cool to have an app wher you can plot manually the position of the bird and see the resulting trajectory... 

# Analyse
- Graph building
- graph analyses etc...
