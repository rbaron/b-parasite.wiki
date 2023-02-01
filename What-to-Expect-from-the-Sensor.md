# Precision
Capacitive soil moisture sensors must be in 

## Initial Drift
Some users experience an initial drift in soil moisture readings when b-parasite is first deployed (see [#2](https://github.com/rbaron/b-parasite/issues/2), [#19](https://github.com/rbaron/b-parasite/issues/19#issuecomment-1261122074), [#50](https://github.com/rbaron/b-parasite/issues/50), [#104](https://github.com/rbaron/b-parasite/issues/104)).

It make take a couple of watering cycles for the sensor to fully accommodate itself in the soil and for the readings to stabilize. While it happens, it is not unusual to see upward drifts in the sensor readings.

## Calibration
The calibration has been done by taking readings while the sensor is submerged in water and while completely dry. This was done while varying the input voltage, in order to account for the natural discharge of the battery. For each scenario, a second-degree polynomial was fit over the collected data.

This simple model does not account for other factors that can impact the readings - for example the air humidity, temperature, different types of soil. You may experience drifts due these unaccounted variables.