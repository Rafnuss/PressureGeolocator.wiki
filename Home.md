# Input data
- User input (RawData.xlsx)
- Track data
- surface pressure (ERA5)
- geopotential (ERA5)
- DEM -> min/max within 0.25°
- wind data (ERA5)
(- Labels activity)
(- labels twilights)


# Processes
## Read track data
`importPAM.m`


## Activity
`classifyActivityTrainsetRaf.m`
+ Compute stationary period


## Light
`twilightEdit.m`
`twilightEditTrainset.m`
`getElevation.m`


## Pressure
Read pressure outlier from activity files


## Other
Mask water
Windspeed computation
