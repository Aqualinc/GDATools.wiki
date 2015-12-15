By way of example, the GDATools will be applied step by step to an example data set.
The raw data are a csv file of catchment-wide rainfall, PET and stream discharge.
For use by the vadose.recharge() function these data need to be reformatted into a recharge file, a discharge file and a groundwater pumping file.
The recharge file needs daily data for each "zone" in the catchment, where a "zone" has been defined a priori based on likely difference in vadose transport as assessed by soil/geological properties. For simplicity the catchment is set to be a single zone and the recharge is taken as the rain less the PET.
The pumping data are all set to 0.
The discharge data are taken from the 
Catchment characteristics need to be determined: 
The zone length, and the storativity. In reality, this may be estimated, as these values are combined with the transmisivity for the calibration in that T/SL^2 is determined, and any combination of values that leads to that may be used.