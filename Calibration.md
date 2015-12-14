For discharge, the boussinesq function has been implemented so that it may be calibrated to a single parameter T/SL^2
Through calibrating against r2 and with the DischargeScaleFactor and GWByPassFlow parameters set so that the discharge is not clipped at 0 flows, the optimum T/SL^2 may be found.
The GWByPassFlow may then be calibrated to minimise the absolute mean error (ME) (note this is different to the mean absolute error)
lastly, the DischargeScaleFactor may be calibrated to maximise the Nash Sutcliffe Efficiency (NSE).